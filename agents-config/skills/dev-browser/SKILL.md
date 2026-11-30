---
name: dev-browser
description: Browser automation with persistent page state using the dev-browser CLI. Use when the user mentions browse, open website, click, fill form, screenshot, scrape, automate browser, test website, log into, navigate, web page, or any browser interaction.
allowed-tools:
  - Bash(dev-browser *)
  - Bash(/Applications/Helium.app/Contents/MacOS/Helium *)
---

Drive every browser task with the `dev-browser` CLI. Never use Cursor IDE Browser MCP (`cursor-ide-browser`, `browser_navigate`, `browser_snapshot`, `browser_lock`, `browser_click`, `browser_cdp`, or any `browser_*` tool).

If `dev-browser` is missing: obey the repo's package-manager rules (no `npm install -g` when npm is forbidden). In Codex, prefer the bundled Node/Playwright/Chromium runtime for page-load, screenshot, console, and interaction checks. Install the CLI only when npm is allowed and the task needs persistence or CDP the bundled runtime cannot provide: `npm install -g dev-browser && dev-browser install`. When falling back to Playwright, keep the same proof (URL, title, errors, screenshots, exact steps) and state that the CLI was unavailable.

Since dev-browser 1.0.0 (November 2026) scripts drive Puppeteer pages, not Playwright: no `getByRole`, `getByText`, `locator.press`, `waitForTimeout`, `snapshotForAI`, `saveScreenshot` or `writeFile`. Check `dev-browser --version`; on 0.2.x, upgrade with `npm install -g dev-browser@latest` when npm is allowed.

Write one-thing scripts. Reuse named pages (`browser.getPage("main")`) across runs. End each script by logging JSON state, and end every line with a semicolon. Read the page with `await page.snapshot({ interactive: true })`, then act on its refs: `page.click("ref/e12")`, `page.fill("ref/e7", "text")`, `page.keyboard.press("Enter")`. Refs reset on navigation: snapshot again. `page.click` never waits: `await page.waitForLoad()` after it, `page.waitForSelector(sel, { visible: true, timeout: 5000 })` before an element that may not be there yet. Commands, flags, Page methods, screenshots, forms, and CDP connect: [api-reference.md](references/api-reference.md). Open that file before inventing a Page method; `dev-browser --help` is the guide of the installed version.

File I/O is only `~/.dev-browser/v1/tmp/`: `(await page.shot()).path` for a screenshot, `saveFile(name, data)` and `readFile(name)` with a bare file name. Copy out from the returned path.

Helium is not auto-discovered. Launch it with `--remote-debugging-port` and connect with `dev-browser --browser helium --connect http://127.0.0.1:<port>`. An already-running Helium without CDP cannot be attached; if it must not restart, use AppleScript or Computer Use.

On script failure, the page stays put. Reconnect, screenshot, log URL/title, then continue.
