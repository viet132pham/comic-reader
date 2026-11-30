# Comic Reader

A Chrome extension (Manifest V3) that opens a small floating comic reader on top of the page you are on, like a picture-in-picture video. Paste a chapter link, drag and resize the panel, read without ads, and let the comic scroll itself based on where your mouse is.

![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-f7df1e?logo=javascript&logoColor=black)
![Chrome](https://img.shields.io/badge/Chrome-Manifest_V3-4285f4?logo=googlechrome&logoColor=white)
![Playwright](https://img.shields.io/badge/tested_with-Playwright-2ead33?logo=playwright&logoColor=white)

## Features

- **Floating panel** over any page: drag it by the title bar, resize it from the corner. Position, size and the current chapter are remembered.
- **Embeds sites that refuse to be embedded**: removes `X-Frame-Options` and `Content-Security-Policy` for the reader's sub-frame, only in the tab where the reader is open.
- **Frame-busting protection**: the comic iframe is sandboxed without `allow-top-navigation` and `allow-popups`, so the site cannot redirect the tab or open pop-unders.
- **Ad blocking in layers**: network rules for ad domains, a stub `adsbygoogle.js` so "adblock detected" checks pass, CSS to hide common ad slots, and an element picker to hide anything left.
- **Mouse-driven auto-scroll**: cursor near the bottom scrolls down, near the top scrolls up, in the middle it stops. The closer to the edge, the faster it scrolls.
- **Picture-in-Picture window**: on pages where the panel cannot be injected (`chrome://`, new tab, Web Store), the reader opens in its own tab with a button to pop it out into an always-on-top window.

## How it works

| Part | File | Role |
|---|---|---|
| Panel | `overlay.js` | Injected on icon click. Builds the panel inside a Shadow DOM so the page's CSS cannot break it, and loads `reader.html` in it. |
| Reader | `reader.html`, `reader.js` | URL box, toolbar, the sandboxed comic iframe, ad-block and auto-scroll toggles. |
| Header rules | `background.js` | Adds `declarativeNetRequest` session rules scoped to the reader's tab and removes them when the panel or tab closes. |
| Ad rules | `rules/ads.json`, `surrogates/` | Blocked ad domains and the stub `adsbygoogle.js`. |
| Auto-scroll | `content.js`, `lib/scroll.js` | Runs inside the comic iframe, and only when it is embedded by this extension's reader. |
| Affiliate redirect guard | `hook.js`, `bounce.html` | Some sites push the frame to Shopee/Lazada and open the real chapter in a new tab. The hook catches the real link and the reader goes there instead. |

**Security:** `reader.html` only runs when it is embedded with a one-time token created by `overlay.js`. A third-party page that frames the reader on its own gets no header rules.

## Install

1. Clone this repo.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the repo folder.
4. Pin the extension icon to the toolbar.

After editing the code, click the extension's reload button in `chrome://extensions`, then reload the page you are reading on.

## Usage

The UI is in Vietnamese; English meanings are given in brackets.

| Action | How |
|---|---|
| Open / close the panel | Click the extension icon, or the × button |
| Move | Drag the title bar **Đọc truyện** (Read comic) |
| Resize | Drag the bottom-right corner |
| Auto-scroll | Turn on the **Tự cuộn** (Auto-scroll) rail, then move the mouse up or down over the comic |
| Ad blocking | On by default. Untick **Chặn quảng cáo** (Block ads) if a site breaks (the frame reloads). |
| Hide a leftover banner | **Ẩn phần tử** (Hide element), then click the banner. Hidden elements are listed below and can be restored. |

## Testing

```bash
npm install
npm test                         # unit tests: scroll speed logic
npm run e2e                      # real Chromium + the extension against a deliberately hostile fake site
npm run e2e -- --headed          # adds the Picture-in-Picture tests (needs a display)
npm run e2e -- --real <url>      # adds a smoke test on a real comic site
```

The end-to-end suite checks, among others: a page with `X-Frame-Options: DENY` renders in the frame, frame-busting cannot hijack the tab, pop-unders are blocked, ad requests are blocked and `adsbygoogle.js` is swapped, rules never leak to other tabs, drag/resize/reopen keep their state, and the PiP window can move to the next chapter.

![End-to-end test run](test/ket-qua-2-e2e.png)

## Known limitations

- The panel lives in the current page: navigating that tab closes it (reopening resumes the same chapter).
- While the panel is open, ad blocking applies to the whole tab, including the page underneath.
- Links with `target=_blank` inside the frame are blocked by the sandbox.
- Sites that hide their content when framed (`if (top !== self)`) cannot be fixed.
- The ad domain list is small. Add domains to `requestDomains` in `rules/ads.json`.
- Sites that need a login: cookies inside the frame are not verified yet.
