---
name: cdp-human-handoff-browser
description: Drive a real, already-running Chrome (inside Selkies) over CDP so a human can clear Cloudflare / CAPTCHA / login checks and the agent continues in the SAME browser session. Use for any site that blocks headless Playwright or invalidates cookies copied between browsers.
---

# CDP Human-Handoff Browser

## Why this exists

Cloudflare's `cf_clearance` (and most anti-bot sessions) are bound to the browser that
solved the challenge: User-Agent, IP, TLS/HTTP2 fingerprint, and JS environment.
Copying cookies or sharing a profile into a *different* browser (headless Playwright,
bundled Chromium) gets re-challenged.

**The fix: there is only ONE browser.** A human solves challenges in it via Selkies;
the agent drives the same instance over the Chrome DevTools Protocol (CDP).

```
 ┌──────────── Selkies container / desktop ─────────────┐
 │  Google Chrome (headed, real display or Xvfb)        │
 │    --remote-debugging-port=9222 (127.0.0.1 only)     │
 │        ▲                         ▲                    │
 │        │ human (via Selkies UI)  │ agent (Playwright  │
 │        │ solves CF / logs in     │ connectOverCDP)    │
 └────────┴─────────────────────────┴────────────────────┘
```

## Hard rules for the agent

1. **NEVER** call `chromium.launch()`, `launchPersistentContext()`, or start a new browser.
   Always `connectOverCDP` to the existing one.
2. **NEVER** call `context.close()` or close pages you did not open.
   When done, only disconnect (`browser.close()` on a CDP connection just disconnects
   Playwright; do not kill the Chrome process).
3. **Use the existing default context**: `browser.contexts()[0]`. A new context has no
   cookies and will be challenged.
4. **Do not** override User-Agent, viewport, locale, timezone, or inject stealth scripts.
   Any change breaks the match with what the human solved.
5. **Do not** try to solve CAPTCHAs / Turnstile yourself. Detect → hand off → wait.
6. Act at human speed on sensitive steps (login, seat selection, payment): small waits,
   no request bursts. Rapid-fire actions re-trigger challenges.
7. **Never** complete payment without explicit user confirmation of the final summary
   (movie, cinema, showtime, seats, total price).

## Setup (one-time, human/operator)

Launch Chrome inside the Selkies session:

```bash
google-chrome \
  --remote-debugging-port=9222 \
  --remote-debugging-address=127.0.0.1 \
  --user-data-dir=/data/chrome-agent-profile \
  --no-first-run --no-default-browser-check \
  --start-maximized
```

Notes:
- Chrome 136+ refuses remote debugging on the default profile dir; a custom
  `--user-data-dir` is required (and keeps the session persistent across restarts).
- Use **Google Chrome**, not Playwright's bundled Chromium.
- Run it **headed** (Selkies display or Xvfb), never `--headless`.
- **Security:** port 9222 = full control of a logged-in browser. Bind to 127.0.0.1 only.
  If the agent runs in another container, use an SSH tunnel or private network, never
  expose it publicly.
- Verify: `curl -s http://127.0.0.1:9222/json/version` returns a `webSocketDebuggerUrl`.

## Connect (Node / TypeScript)

```ts
import { chromium, Browser, Page } from 'playwright';

const CDP_URL = process.env.CDP_URL ?? 'http://127.0.0.1:9222';

export async function attach(): Promise<{ browser: Browser; page: Page }> {
  const browser = await chromium.connectOverCDP(CDP_URL);
  const context = browser.contexts()[0];            // existing session, with cookies
  if (!context) throw new Error('No default context: is Chrome running with CDP?');
  const page = context.pages().find(p => !p.url().startsWith('chrome://'))
            ?? await context.newPage();
  await page.bringToFront();
  return { browser, page };
}
```

## Connect (Python)

```python
import os
from playwright.sync_api import sync_playwright

CDP_URL = os.getenv("CDP_URL", "http://127.0.0.1:9222")

with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(CDP_URL)
    context = browser.contexts[0]
    page = next((pg for pg in context.pages if not pg.url.startswith("chrome://")), None) \
           or context.new_page()
    page.bring_to_front()
    # ... work ...
    browser.close()  # disconnect only; Chrome keeps running
```

## Detect a block → hand off → resume

```ts
export async function isChallenged(page: Page): Promise<boolean> {
  const title = (await page.title()).toLowerCase();
  if (title.includes('just a moment') || title.includes('attention required')) return true;
  const hit = await page.locator([
    'iframe[src*="challenges.cloudflare.com"]',
    '#challenge-form', '#cf-challenge-running', '.cf-turnstile',
    'iframe[src*="recaptcha"]', 'iframe[src*="hcaptcha"]',
  ].join(',')).count();
  return hit > 0;
}

export async function waitForHuman(page: Page, notify: (msg: string) => Promise<void>,
                                   timeoutMs = 10 * 60_000) {
  await notify(`🔒 Blocked at ${page.url()}. Please open Selkies and clear the check.`);
  const start = Date.now();
  while (Date.now() - start < timeoutMs) {
    await page.waitForTimeout(3000);
    if (!(await isChallenged(page))) {
      await page.waitForLoadState('domcontentloaded');
      await notify('✅ Cleared. Agent continuing.');
      return;
    }
  }
  throw new Error('Human handoff timed out');
}

// Wrap every navigation / critical step:
export async function guarded<T>(page: Page, notify: (m: string) => Promise<void>,
                                 step: () => Promise<T>): Promise<T> {
  const result = await step();
  if (await isChallenged(page)) await waitForHuman(page, notify);
  return result;
}
```

Usage:

```ts
const { browser, page } = await attach();
await guarded(page, notify, () => page.goto('https://want-to-bypass-site.com/'));
// ... select city, movie, showtime, seats, each step via guarded(...)
// STOP before payment → send summary to user → wait for "yes"
await browser.close(); // disconnect only
```

`notify` = however the agent reaches the human (Telegram, Slack, push, console). Include
the Selkies URL in the message so the human can jump straight in.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ECONNREFUSED 127.0.0.1:9222` | Chrome not started with CDP, or in another network namespace | Relaunch with flags; tunnel the port |
| `contexts()[0]` undefined / no cookies | Connected to a different Chrome, or default profile dir | Use the custom `--user-data-dir`; check `/json/version` |
| Challenged again right after human clears | Agent opened a new context/browser, changed UA, or IP changed | Follow hard rules 1–4; keep same outbound IP/proxy |
| Challenge on every checkout step | Site always runs Turnstile on that action | Expected: hand off each time; slow down |
| Chrome got closed after agent run | Agent called `context.close()` or killed process | Disconnect only |

## Checklist before running

- [ ] Chrome (not Chromium), headed, running in Selkies with `--remote-debugging-port`
- [ ] CDP bound to 127.0.0.1 / private tunnel only
- [ ] Agent uses `connectOverCDP` + `contexts()[0]`, no launch, no UA overrides
- [ ] `notify()` wired to reach the human with the Selkies link
- [ ] Payment requires explicit human confirmation
