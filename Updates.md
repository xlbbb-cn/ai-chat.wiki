**English** · [简体中文](简体中文) · [中文版：更新](更新)

AI Chat checks GitHub Releases for this repository. It does not replace files automatically; it points you at the matching installer and lets you download and run it.

## In-app check

### On startup

**Settings → About & Updates → Check for updates on startup** is on by default. Each launch requests:

```text
https://api.github.com/repos/xlbbb-cn/ai-chat/releases
```

Behavior:

- only **published** releases; drafts are invisible to the public API;
- pre-releases are skipped unless **Include pre-release versions** is on;
- the highest semver wins;
- installers are ranked for the current OS/architecture, and the preferred one is marked **Recommended**;
- when a newer version exists, a banner appears at the top: `Version x.y.z available — current a.b.c`.

### Manual check

**Settings → About & Updates → Check Now…** opens the update panel:

| Element | Description |
| --- | --- |
| Current version / platform | e.g. `v2.9.5 · windows-x64` |
| Check again | Query the GitHub API again |
| Latest version | Shows the version and publish date when up to date |
| New version | Version, pre-release badge, recommended asset |
| Download | Download the matching bundle; shows progress |
| Run installer | Open the downloaded installer |
| Show in folder | Reveal the downloaded file |
| Release notes | Markdown release notes |
| Open release page | Open the GitHub Release in a browser |

### Download behavior

- downloads to the OS Downloads folder;
- progress is delivered through `update-download-progress`;
- when done, run the installer or reveal the file;
- no silent install and no system permission changes.

## Manual update

### Windows

- download `AI-Chat-Windows-x64-setup.exe` and install over the old version;
- or `winget upgrade Leonard.AIChat` when the manifest is available.

### macOS

- download the `.dmg` for your architecture and drag it into **Applications**;
- builds are ad-hoc signed, so the first launch after an update may still require right-click → **Open**.

### Linux

- AppImage: replace the old file and `chmod +x`;
- `.deb` / `.rpm`: upgrade with the package manager.

## Why an update may not appear

| Reason | Explanation |
| --- | --- |
| Already latest | The panel says "You are on the latest published version" |
| Release is a draft | `GET /releases` never returns drafts; publish it first |
| Only pre-releases | Turn on **Include pre-release versions** |
| No asset for your platform | The panel says so; download from the Release page manually |
| Network/proxy blocks the GitHub API | Check the connection; the app shows the error |
| winget not synced yet | The winget manifest is submitted by a separate workflow and usually lags |

## Release and versioning (maintainers)

- The app version comes from the **newest git tag**; `sync-version:git-tag` inside `npm run build` updates `package.json`, `Cargo.toml` and `tauri.conf.json`.
- Pushing a `v*` tag triggers `.github/workflows/release.yml` and builds Windows/macOS/Linux in parallel.
- Releases are published with `releaseDraft: false`: visible as soon as the first platform finishes; remaining installers upload afterwards.
- macOS builds are ad-hoc signed and not notarized.
- Each published release submits its NSIS installer to `microsoft/winget-pkgs` via `.github/workflows/winget.yml`.

See [Installation and Build](Installation-and-Build).

## FAQ

| Symptom | Check |
| --- | --- |
| Update offered but download fails | Network/proxy; assets may still be uploading; download manually |
| Downloaded but cannot run | macOS right-click Open; Windows SmartScreen; Linux execute permission |
| Config lost after update | Config lives in app data and should survive; check user/install method |
| winget version is behind | Manifest review/sync delay; use the Release installer |
| Do not want automatic checks | Turn off startup checking; manual checks still work |
| Pre-release not visible | Enable **Include pre-release versions**; drafts stay invisible |
