# Game Macro — update channel

This repository holds **releases only**. There is no source code here.

The Android app checks `latest.json` from the newest release and offers an
in-place update when its `versionCode` is higher than the installed one.

## latest.json

```json
{
  "versionName": "1.0.0",
  "versionCode": 1,
  "apkUrl": "…/releases/latest/download/GameMacro-Android-arm64.apk",
  "sha256": "…",
  "downloads": {
    "arm64":     { "apkUrl": "…", "sha256": "…" },
    "arm32":     { "apkUrl": "…", "sha256": "…" },
    "universal": { "apkUrl": "…", "sha256": "…" }
  },
  "required": false,
  "notes": "…"
}
```

`downloads` is keyed by ABI: `arm64` for `arm64-v8a`, `arm32` for
`armeabi-v7a`. The app picks the first key matching `Build.SUPPORTED_ABIS`,
falls back to `universal`, then to the top-level `apkUrl`.

`sha256` is uppercase hex of the APK bytes.

## Which APK

| File | For |
|---|---|
| `GameMacro-Android-arm64.apk` | Every modern phone. Use this one. |
| `GameMacro-Android-arm32.apk` | Older 32-bit devices. |
| `GameMacro-Android-universal.apk` | Only if the two above refuse to install. |

## What the app verifies before installing

1. `sha256` of the downloaded file matches the manifest.
2. The APK's package name matches the installed app.
3. The APK's `versionCode` matches what the manifest claimed.
4. The APK's signing certificate matches the installed app's.

Downloads are refused over plain HTTP. Android still shows its own install
confirmation — nothing installs silently.

## Publishing a release

```bash
gh release create vX.Y.Z --repo inki1821/GameMacro-updates \
  --title "Game Macro vX.Y.Z" --notes-file notes.md \
  latest.json \
  GameMacro-Android-arm64.apk \
  GameMacro-Android-arm32.apk \
  GameMacro-Android-universal.apk
```

`versionCode` must increase every release, or installed apps will not see it.

## Signing

Current builds are signed with Android's **debug key** — sideload only. A
release signed with a different key cannot update an already-installed app:
verification step 4 rejects it, and Android would refuse it too. Switching keys
means uninstalling first, which loses saved macros.
