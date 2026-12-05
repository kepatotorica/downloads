# downloads

Public binaries for [kepatotorica.vip/downloads](https://kepatotorica.vip/downloads).

This repo holds **releases only** — no source. The site reads the GitHub Releases API at runtime,
so a published release shows up there without any redeploy.

## Convention

- Tag: `<app>-v<version>` — e.g. `unscope-v0.14.0`
- Assets: `<app>-<version>-<platform>.<ext>` — e.g. `unscope-0.14.0-android.apk`, `steamexe-1.0.0-windows.exe`
- Platforms: `android`, `android-bundle`, `windows`, `macos`, `linux`, `ios`, `zip`, `bin`
- Always attach `<app>-<version>-SHA256SUMS.txt`
- Never delete a release that the site links; publish a new version instead

## Publish from anywhere

```bash
gh release create unscope-v0.14.0 ./unscope-0.14.0-android.apk \
  --title "unscope 0.14.0" --notes "what changed"
```

Or from the site repo: `npm run publish:download -- --app unscope --version 0.14.0 ./app-release.apk`
