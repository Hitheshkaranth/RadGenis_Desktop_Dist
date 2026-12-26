<div align="center">

<img src="docs/icon.png" alt="RadGenis" width="96">

# RadGenis Desktop

### Grounded radiology. Visible evidence. On your own computer.

The RadGenis workstation for scanning centres: read X-ray, CT and MRI with Skanda's AI findings, receive studies from the
scanners, dictate and sign reports, all on one computer that keeps working when the internet doesn't.

<a href="https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-mac-arm64.dmg"><img alt="Download for macOS" src="https://img.shields.io/badge/Download-macOS%20(Apple%20Silicon)-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
<a href="https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-win-x64.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-111111?style=for-the-badge&logo=windows&logoColor=white"></a>
<a href="https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest"><img alt="Download for Linux" src="https://img.shields.io/badge/Download-Linux-111111?style=for-the-badge&logo=linux&logoColor=white"></a>
<a href="https://radgenis.com"><img alt="radgenis.com" src="https://img.shields.io/badge/radgenis.com-workspace-e9a23b?style=for-the-badge"></a>

<sub>v0.0.1 preview · macOS (Apple Silicon), Windows and Linux (untested previews) · Research and review-support software, not a medical device</sub>

<br><br>

<img src="docs/screenshots/home.png" alt="RadGenis Desktop sign-in screen beside a sagittal spine MRI; the footer shows the workstation, PACS and radgenis.com link status" width="900">

</div>

## Contents

- [Download](#download)
- [See it read](#see-it-read)
- [What it does](#what-it-does)
- [Screens](#screens)
- [Where the AI runs](#where-the-ai-runs)
- [Install](#install)

## Download

| | macOS | Windows | Linux |
|---|---|---|---|
| **Installer** | [**RadGenis Desktop.dmg**](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-mac-arm64.dmg) | [**RadGenis Desktop.exe**](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-win-x64.exe) | [**AppImage**](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-linux-x86_64.AppImage) · [**.deb**](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases/latest/download/RadGenis-Desktop-linux-amd64.deb) |
| **Runs on** | Apple Silicon (M1 and later) | Windows 10/11, x64 | x64 |
| **Size** | 318 MB | 221 MB | 218 MB · 182 MB |
| **Status** | Preview | Untested preview | Untested preview |

Every version, with release notes and SHA-256 checksums: [Releases](https://github.com/Hitheshkaranth/RadGenis_Desktop_Dist/releases). Also on [radgenis.com](https://radgenis.com/#desktop).

## See it read

<div align="center">
<img src="docs/screenshots/xray-read.gif" alt="A chest X-ray in RadGenis Desktop: Analyze, 'Reading with skanda-v1', then Skanda's yellow outline around the enlarged heart and a Cardiomegaly finding with Accept and Dismiss" width="900">
<br><sub>A public chest X-ray read by Skanda V1 from the desktop app: about 15 seconds from Analyze to an outlined, reviewable finding.</sub>
</div>

<br>

<table>
<tr>
<td width="33%"><img src="docs/screenshots/xray.png" alt="Chest X-ray with a pacemaker; Skanda outlines the cardiac silhouette; Impression: Cardiomegaly"></td>
<td width="33%"><img src="docs/screenshots/ct.png" alt="Chest CT, LIDC-IDRI 0003, axial slice 26 of 35: Skanda outlines a small left-sided lesion"></td>
<td width="33%"><img src="docs/screenshots/mri.png" alt="Brain MRI, MRBrainTumor2, axial slice 95 of 130: Skanda flags an extra-axial lesion"></td>
</tr>
<tr>
<td><b>X-ray.</b> Cardiomegaly with a pacemaker: the enlarged heart outlined, impression drafted, waiting for the radiologist to accept or dismiss.</td>
<td><b>CT.</b> LIDC-IDRI 0003 chest CT. 20 sampled slices read in about 2 minutes; each candidate links to its source slice in every view.</td>
<td><b>MRI.</b> MRBrainTumor2. An extra-axial lesion flagged on axial 95 of 130, with the sampled coverage stated plainly.</td>
</tr>
</table>

<sub>Real app, public de-identified scans ([Cardiomegally.PNG](https://commons.wikimedia.org/wiki/File:Cardiomegally.PNG) from Wikimedia Commons, LIDC-IDRI 0003, 3D Slicer MRBrainTumor2), reads by Skanda V1. Findings are model drafts for clinician review, shown as they came back.</sub>

## What it does

| | |
| --- | --- |
| 🩻 **The RadGenis workspace, offline** | X-ray, CT and MRI viewing, Skanda's grounded findings, review, templates, guideline helpers and signed reports: the same workspace as [radgenis.com](https://radgenis.com), served from this computer. |
| 🧠 **Runs on the machine it finds** | Checks the GPU, memory and any model runtime already installed or running (LM Studio, Ollama, mlx_lm, llama.cpp, a Skanda server on the clinic network), then picks an engine: one it found, its own bundled Skanda runtime, or, with no usable GPU, the hosted Skanda model. |
| 🗄️ **A PACS in the box** | RadGenis's own PACS receives studies from the centre's registered scanners over DICOM, and can find and pull earlier studies from a hospital PACS. |
| 🔁 **Sync with radgenis.com** | Optional, off until an administrator switches it on: scans, findings and reports are kept on radgenis.com for the organisation as well as on the workstation, and studies made on radgenis.com appear here. Works offline and catches up. |
| 🔑 **One sign-in** | radgenis.com is built in. The first administrator's sign-in links the workstation to the organisation; after that everyone signs in with their radgenis.com account or Google. |
| 🎙️ **Hands-free dictation** | Speak and pause; each phrase lands in the section you are writing into, named in the bar and marked on the report, with Undo and voice commands. |
| 🔗 **Share links that open anywhere** | With sync on, a shared report is a radgenis.com link with expiry and an optional passcode. |
| 🧾 **Reports filed automatically** | Every signed report and addendum is saved once as a PDF in a dated folder and filed into the study in the PACS, with the centre's logo, letterhead, watermark and signatory. |
| 🛰️ **Teleradiology** | Optionally publishes de-identified studies to the centre's organisation on radgenis.com. Reports signed there come back to this workstation on their own. |
| 📈 **Archive and patient flow** | Every study on the workstation, with retention and legal hold, export to CD/USB, and on-device analytics: arrivals, peak hours, turnaround per stage, backlog, radiologists and referrers. |
| 🔒 **Private by default** | Every service listens on this computer only, except the DICOM port. Secrets are encrypted with the operating system's key store, logs carry no patient data, and analytics never leave the machine. |

## Screens

<table>
<tr>
<td width="50%"><img src="docs/screenshots/dictation.png" alt="Dictation bar: 'Writing into Findings', the latest phrase with Undo and earlier phrases including voice commands; beside it the Findings section marked 'Dictating here'"><br><b>Hands-free dictation.</b> Where the words go, the latest phrase in full with Undo, earlier phrases and voice commands; the section itself says "Dictating here".</td>
<td width="50%"><img src="docs/screenshots/setup.png" alt="First-run setup"><br><b>First run.</b> What this machine can run, the engine it will use, and the first administrator.</td>
</tr>
<tr>
<td><img src="docs/screenshots/archive.png" alt="Archive"><br><b>Archive.</b> Studies on this workstation, storage and retention; export to CD/USB and legal hold.</td>
<td><img src="docs/screenshots/analytics.png" alt="Patient-flow analytics"><br><b>Patient flow.</b> Arrivals, turnaround, backlog and workload, computed on the workstation.</td>
</tr>
</table>

<sub>Screens from the real app on public or synthetic test studies. No patient data.</sub>

## Where the AI runs

The workstation reads with whichever engine it chose at first run, shown under **Workstation status → Model engine**:

<img src="docs/screenshots/engine.png" alt="Workstation status, model engine: reads go to the hosted RadGenis model; an Ollama runtime found on the machine" width="760">

| Engine | When | Where the scan goes |
|---|---|---|
| **A runtime on this machine** | LM Studio, Ollama, mlx_lm or llama.cpp with a Skanda model loaded | Nowhere: read on this computer |
| **Bundled Skanda runtime** | A capable GPU and no runtime installed | Nowhere: read on this computer |
| **A model server on the clinic network** | Added in Settings → Model servers | The server on your network |
| **Hosted Skanda** | No usable GPU | radgenis.com, which runs Skanda V1 on its [Hugging Face Space](https://huggingface.co/spaces/hitheshkaranth/voxelrad), with the organisation's key |

The reads above took the hosted path: workstation → radgenis.com → Skanda V1 on the Hugging Face Space → back to the
workstation, where the outlines and findings are stored with the study.

## Install

<table>
<tr>
<td width="50%"><img src="docs/screenshots/installer-mac.png" alt="RadGenis Desktop installer for macOS: drag RadGenis Desktop into Applications"></td>
<td>

**macOS:** open the `.dmg` and drag RadGenis Desktop into Applications. The preview is not yet code-signed: the first
time, **right-click** RadGenis Desktop in Applications and choose **Open**.

**Windows:** run `RadGenis-Desktop-win-x64.exe` and follow the installer. If SmartScreen warns, choose **More info → Run anyway**.

**Linux:** `chmod +x RadGenis-Desktop-linux-x86_64.AppImage` and run it, or
`sudo apt install ./RadGenis-Desktop-linux-amd64.deb`.

First run checks the machine, picks the model engine and creates the first administrator. After that, people sign in
with their radgenis.com account, Google, or an account made on the workstation.

</td>
</tr>
</table>

Check a download against the SHA-256 in its release notes: `shasum -a 256 <file>` (macOS, Linux) or
`certutil -hashfile <file> SHA256` (Windows).

> [!IMPORTANT]
> Research and review-support software. Not a medical device. Findings are drafts for clinician review. Preview
> builds are for trying the app, not for a centre; Windows and Linux have not yet been tested on those systems.

This repository holds only installers, release notes and this page.

<div align="center"><sub>© RadGenis · Bengaluru · <a href="https://radgenis.com">radgenis.com</a></sub></div>
