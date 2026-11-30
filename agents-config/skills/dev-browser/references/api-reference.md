# dev-browser API reference (dev-browser 1.x, Puppeteer)

Since dev-browser 1.0.0 (November 2026) scripts drive real Puppeteer pages, no longer Playwright. Pages from `browser.getPage()` are Puppeteer Page objects (https://pptr.dev/api/puppeteer.page) with a few dev-browser helpers added: `snapshot`, `ref`, `fill`, `shot`, `waitForLoad`. `dev-browser --help` prints the full guide of the installed version.

Script rules:

```text
Top-level await and `return x` work; the last expression is printed (wrap objects in parens: ({ url, title })).
End every line with a semicolon: a line starting with ( or [ continues the previous one.
Inside page.evaluate(fn, arg) write plain browser JS and pass values as arguments.
Unhandled promises are not reported: await everything.
```

Globals:

```text
browser                      pre-connected browser handle
console.log/info/warn/error  output to the terminal (warn/error go to stderr)
saveFile(name, data)         write ~/.dev-browser/v1/tmp/<name>, returns the full path (bare name only: [A-Za-z0-9._-])
readFile(name)               read ~/.dev-browser/v1/tmp/<name> as a string
fetch, URL, Buffer, atob/btoa, crypto, setTimeout/setInterval, AbortController
```

Not available: `require()`, `import`, `process`, `fs`, `page.waitForTimeout` (use `await new Promise(r => setTimeout(r, ms))`, sparingly). Gone since 1.0: `saveScreenshot`, `writeFile`, `snapshotForAI`.

Browser handle:

```text
browser.getPage(nameOrId)    named page, created if new (kept across runs); or an open tab by its id from listPages()
browser.newPage()            anonymous page, NOT closed for you: prefer getPage(name)
browser.listPages()          every tab: [{ id, name, url, title }]
browser.closePage(name)      close and forget a named page
```

Read the page, then act by ref:

```javascript
const snap = await page.snapshot({ interactive: true, track: "checkout" }); // ARIA tree, refs like [ref=e12]
console.log(snap.full);                       // first call: the whole tree
await page.click("ref/e12");                  // act on a ref ("ref/eN" works as any selector)
await page.waitForLoad();                     // wait for network and DOM to settle (never throws)
const after = await page.snapshot({ interactive: true, track: "checkout" }); // same track + same options
console.log(after.incremental);               // only what changed
```

```text
page.snapshot()                              full ARIA tree as a string (no track)
page.snapshot({ interactive: true })         only links, buttons, inputs, headings: use it first on big pages
page.snapshot({ scope: "e12" })              one part of the page (a ref or CSS selector)
page.ref("e12")                              the ElementHandle behind a ref
```

Refs come from the latest snapshot and reset on navigation or reload: snapshot again, then use the new refs. On a page with stable selectors, CSS works directly: `page.click("#submit")`, and the prefixes `text/`, `aria/`, `xpath/` too (`page.click("text/Continue")`).

Page methods used most:

```text
Navigation   page.goto(url) (waits for domcontentloaded), page.goBack(), page.reload(), page.url(), page.title()
Actions      page.click(sel), page.click(sel, { count: 2 }), page.fill(sel, value) (clears then types, React-safe),
             page.type(sel, text) (appends), page.select(sel, value), page.hover(sel), page.focus(sel),
             (await page.ref("e7")).uploadFile("/abs/path")
Keyboard     page.keyboard.press("Enter"), page.keyboard.type(text); no chords: keyboard.down("Meta"),
             keyboard.press("a"), keyboard.up("Meta")
Mouse        page.mouse.click(x, y) with coordinates read off a viewport shot (divide by `scale` when it is below 1)
Reading      page.$eval(sel, el => el.textContent), page.$$eval(sel, els => els.map(e => e.textContent)),
             page.evaluate(() => document.body.innerText.slice(0, 2000))
Waiting      page.waitForLoad(), page.waitForSelector(sel, { visible: true, timeout: 5000 }),
             Promise.all([page.waitForNavigation({ timeout: 10000 }), page.click(sel)]),
             page.waitForFunction(fn, { timeout }), page.waitForResponse(fn), page.waitForRequest(fn)
Screenshots  page.shot() -> { path, width, height, scale }, page.shot({ name: "x.png", fullPage: true, clip: {...} })
```

`page.click`, `fill`, `type` and `select` never wait for the element: they throw at once when it is missing. Wait first, or use `page.locator(sel).setTimeout(3000).click()`. Calls inside a script time out after 5 s (navigation 15 s); the whole run after 30 s unless you pass `--timeout`.

Dialogs (alert, confirm) are dismissed automatically; to answer one, register `page.on("dialog", d => d.accept())` before the click.

CLI:

```text
dev-browser <<'JS' ... JS                                   run a script from stdin (default named browser)
dev-browser run script.js                                   run a script file
dev-browser -e '...'                                        run one line
dev-browser --browser NAME ...                              separate persistent profile
dev-browser --connect http://127.0.0.1:9222 ...             attach to a running Chrome (bare --connect = auto-discover)
dev-browser --headless ...                                  headless Chromium
dev-browser --timeout 60 ...                                longer deadline for the whole run (default 30 s)
dev-browser pages | status | stop                           list tabs, inspect or stop the background daemon
dev-browser help <topic>                                    snapshot, refs, forms, waiting, screenshots, errors...
dev-browser install | install-skill | browsers               install Chrome for Testing, the skill, list browsers
```
