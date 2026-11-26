# Helper Duties

Daily checklist for our helper, built from the duty list in Excel.

- **Today**: what to do today, room by room. Tick each duty when it is done.
- **Week**: report of the week, done, missed and still open, plus messages from the helper.
- **All duties**: the full list with products, tools and notes.

The days come from the boxes in the duty list: a duty is done once in each box (every day, Mon or Tue, Mon to Wed, any day this week, once a month).

Ticks and messages are kept on each phone and carried between phones by `sync.js`, through `data.json` in the private repo **Gluminou/helper-duties-data**. Each phone connects once in **Settings** with its own fine-grained GitHub key (Contents: Read and write on that repo). The helper's key opens only this app. A phone not yet connected keeps its ticks and sends them once the key is added.

The `log` branch of this repo was the earlier storage (public, never used for real ticks). It is kept for now and no longer read.

This app follows the common system of all Gluminou apps: `sync.js`, `updates.js`, `.github/verify.mjs`, `.github/check-common.mjs` and `tools/release.mjs` are exact copies of the masters in [Gluminou/app-common](https://github.com/Gluminou/app-common).

## Versions

Every change is released with a version number, shown at the bottom of the app with a **Check for update** button and a **What's new** list.

```
node tools/release.mjs minor "What changed, in plain words"
```

Use `patch` for a fix or a duty edit, `minor` for something new on screen, `major` for a rework. The script updates `index.html`, `version.json` and `changelog.json` together (settings in `tools/release.json`). Installed apps pick up the new version the next time they open, or show an **Update now** bar if they are already open.
