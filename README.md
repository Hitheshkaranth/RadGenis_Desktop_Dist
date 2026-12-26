# RadGenis Desktop: downloads

Installers for **RadGenis Desktop**, the offline radiology workstation from [radgenis.com](https://radgenis.com). This repository holds only installers and release notes.

| macOS (Apple Silicon) | Windows 10/11 (x64) | Linux (x64) |
|---|---|---|
| [**RadGenis-Desktop-mac-arm64.dmg**](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-mac-arm64.dmg) | [**RadGenis-Desktop-win-x64.exe**](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-win-x64.exe) | [**AppImage**](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-linux-x86_64.AppImage) · [**.deb**](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-linux-amd64.deb) |

[All releases, notes and SHA-256 checksums](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases). Windows and Linux are untested previews.

## Install on a Mac

1. Open the downloaded `.dmg` and drag **RadGenis Desktop** into Applications.
2. The preview is not yet code-signed: the first time, right-click RadGenis Desktop in Applications and choose **Open**.
3. Sign in with your radgenis.com account, or with Google.

Check a download against the SHA-256 in its release notes: `shasum -a 256 <file>`

## Install on Windows

Run `RadGenis-Desktop-win-x64.exe` and follow the installer. It is not yet code-signed, so SmartScreen may warn: choose **More info → Run anyway**.

## Install on Linux

- **AppImage:** `chmod +x RadGenis-Desktop-linux-x86_64.AppImage`, then run it.
- **Debian / Ubuntu:** `sudo apt install ./RadGenis-Desktop-linux-amd64.deb`, then open RadGenis from the applications menu.

---

Research and review-support software. Not a medical device. Findings are drafts for clinician review.
