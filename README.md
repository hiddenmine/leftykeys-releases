# LeftyKeys releases

Update feeds for [LeftyKeys](https://hiddenmine.com/apps/lefty-keys). One folder per
platform, so the two can be released independently.

```
windows/appcast.xml    read by LeftyKeys for Windows (NetSparkleUpdater)
macos/appcast.xml      to be added - read by LeftyKeys for macOS (Sparkle)
```

**This repository must stay public.** The apps read the feed over
`raw.githubusercontent.com` with no credentials; making it private turns every customer's
update check into a 404.

Installer binaries are **not committed** — they are attached to GitHub Releases. A 47 MB
file per version would live in git history forever, and GitHub refuses pushes over 100 MB.

## Tag convention

Both platforms release from this one repository, so tags are prefixed by platform and a
bare `v1.0.0` is never used — otherwise Windows 1.0.0 and macOS 1.0.0 collide.

```
windows-v1.0.0     LeftyKeys for Windows 1.0.0
macos-v1.0.0       LeftyKeys for macOS 1.0.0
```

Give releases a title that names the platform too (`LeftyKeys for Windows 1.0.0`), since the
release list shows both side by side.

## Publishing a Windows release

1. Build: `.\scripts\build.ps1 -CertificateThumbprint <thumbprint>` in the app repo.
2. Create a GitHub Release here tagged `windows-v<version>`, titled
   `LeftyKeys for Windows <version>`, and attach `LeftyKeys-Setup-<version>.exe`.
3. Sign it and read the exact size:

   ```powershell
   netsparkle-generate-appcast --generate-signature LeftyKeys-Setup-1.1.0.exe
   (Get-Item LeftyKeys-Setup-1.1.0.exe).Length
   ```

4. Add an `<item>` to `windows/appcast.xml` — newest first — and push.

The `enclosure url` must be the release asset download URL, which follows
`https://github.com/hiddenmine/leftykeys-releases/releases/download/<tag>/<file>`.

Full detail, including the three silent failure modes, is in `RELEASING.md` in the app repo.

## Note on the old repository

`hiddenmine/leftkeys-releases` (missing the "y") still serves every macOS copy already in
the wild — its URL is baked into their `Info.plist`. **Do not delete or rename it.** Ship a
macOS update pointing at `macos/appcast.xml` here, wait for adoption, and only then retire
the old feed.
