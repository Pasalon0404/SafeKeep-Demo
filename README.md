# SafeKeepVault online demo

This repository only hosts the online demo of [SafeKeepVault](https://github.com/Pasalon0404/SafeKeepVault) at **https://demo.safekeepbitcoin.com**. The source code lives in the SafeKeepVault repository; the files here are build output.

**Do not use this demo with real bitcoin.** It's the full app and works with your own seeds, but it runs in your web browser on a computer that may be online, and this page is fetched fresh on every visit, so it can't be checked. To try it more safely, download the signed demo file instead and open it with the computer offline. To protect real bitcoin, use the real vault, which runs offline from a USB flash drive. Both are at https://safekeepbitcoin.com/download.html

## What's here

| File | What it is |
|---|---|
| `index.html` | The demo, built with `npm run build:demo` |
| `favicon.svg` | The site icon |
| `CNAME` | The demo's domain, for GitHub Pages |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## This build

- Version stamp: `v1.74 · build 681 · e72c661 · 2026-12-13 · demo`
- Built from SafeKeepVault release [`v1.74`](https://github.com/Pasalon0404/SafeKeepVault/releases/tag/v1.74) (commit [`e72c661`](https://github.com/Pasalon0404/SafeKeepVault/commit/e72c661)), the first fully working demo
- SHA-256 of `index.html`: `d24860491d8ffa8d200d3b6fe045675f7ad8b994870b3a9a8840c3e75c32ebbd`

To rebuild it yourself:

```sh
git clone https://github.com/Pasalon0404/SafeKeepVault.git
cd SafeKeepVault
git checkout v1.74
cd app
npm ci
npm run build:demo
```

The result is in `app/dist-demo/`.

## What the demo does instead of the vault's offline protections

Since v1.74 the demo is fully working: your own seeds work, and new seeds are real random seeds. It's implemented in `app/shared/demo-mode.js`:

- A warning screen on every visit, before anything else: the demo isn't for real funds, and you continue only after checking a box. It's never remembered.
- A network banner that can't be closed: red while the computer is online, green when it's offline. The page keeps working offline once it's loaded.
- Nothing is kept. Browser storage is replaced with memory, and closing the tab erases everything. To continue later, make an Encrypted Backup (it's downloaded) and restore it next time.
- The Transfer Drive lives in the browser tab. Files you add come from this computer, and every file the app saves there is also downloaded to your Downloads folder.
- The page can't make network connections (Content-Security-Policy `connect-src 'none'`) and loads no third-party scripts.
- "Printed from the online demo" on every printout.
