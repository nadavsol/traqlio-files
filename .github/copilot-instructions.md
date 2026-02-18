# Traqlio Release Update Instructions

This repo (`traqlio-files`) is the **public** release distribution repo for the Traqlio desktop app.
The main source code lives in the private `nadavsol/myPortfolio` repo.

When asked to build a new release and update the download file, follow the steps below for the relevant OS.

---

## Prerequisites (both platforms)

- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated (`gh auth login`)
- Node.js and npm installed
- The main source repo cloned locally

---

## macOS — Build & Update Release

### 1. Build the app

```bash
cd /path/to/myPortfolio
npm run make
```

Output zip will be at:
```
out/make/zip/darwin/arm64/Traqlio-darwin-arm64-1.0.0.zip
```

### 2. Replace the release asset on GitHub

```bash
# Delete the old asset
gh release delete-asset v1.0.0 Traqlio-darwin-arm64-1.0.0.zip --yes --repo nadavsol/traqlio-files

# Upload the new one
gh release upload v1.0.0 \
  "out/make/zip/darwin/arm64/Traqlio-darwin-arm64-1.0.0.zip#Traqlio-darwin-arm64-1.0.0.zip" \
  --repo nadavsol/traqlio-files
```

---

## Windows — Build & Update Release

### 1. Build the app

```powershell
cd C:\path\to\myPortfolio
npm run make
```

Output zip will be at:
```
out\make\zip\win32\x64\Traqlio-win32-x64-1.0.0.zip
```
(or `.exe` / Squirrel installer depending on maker config)

### 2. Replace the release asset on GitHub

```powershell
# Delete the old asset
gh release delete-asset v1.0.0 Traqlio-win32-x64-1.0.0.zip --yes --repo nadavsol/traqlio-files

# Upload the new one
gh release upload v1.0.0 `
  "out\make\zip\win32\x64\Traqlio-win32-x64-1.0.0.zip#Traqlio-win32-x64-1.0.0.zip" `
  --repo nadavsol/traqlio-files
```

---

## Bumping the version

If you are releasing a new version (e.g. `v1.1.0`):

1. Update `version` in `myPortfolio/package.json`
2. Run `npm run make` — the output filename will reflect the new version
3. Create a new release instead of replacing the existing one:

```bash
gh release create v1.1.0 \
  "out/make/zip/darwin/arm64/Traqlio-darwin-arm64-1.1.0.zip#Traqlio-darwin-arm64-1.1.0.zip" \
  --title "Traqlio v1.1.0" \
  --notes "Describe what changed in this release." \
  --repo nadavsol/traqlio-files
```

4. Update the download URL in `myPortfolio/website/src/components/DownloadButtons.tsx` to point to the new version tag, then push.

---

## Notes

- The `osxSign: false` setting in `forge.config.ts` disables developer certificate signing on macOS builds. The app will still carry an ad-hoc signature (required for Apple Silicon). Users will need to run `xattr -cr /path/to/Traqlio.app` or use **System Settings → Privacy & Security → Open Anyway** to open it.
- Windows builds do not require signing to run, but may trigger SmartScreen warnings on first launch.
