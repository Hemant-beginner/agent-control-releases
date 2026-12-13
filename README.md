# Agent Control — Releases

Public download page for **Agent Control** installer builds (Windows 10/11, 64-bit).
Source code lives in the private `agent-control` repository (branch `product`);
this repository carries only the installers, release notes, and license.

- **Current version:** 3.0.6 (see Releases)
- **License:** Proprietary Trial License — see [LICENSE](LICENSE). Free to install and evaluate during the trial; no redistribution beyond this page's downloads, no reverse engineering, no production use.

## Downloads

| Version | Installer | Notes |
|---|---|---|
| 3.0.6 | [Agent Control_3.0.6_x64-setup.exe](https://github.com/Hemant-beginner/agent-control-releases/releases/download/v3.0.6/Agent.Control_3.0.6_x64-setup.exe) | Current. Security hardening release — see release notes. |
| 3.0.3 | [Agent Control_3.0.3_x64-setup.exe](https://github.com/Hemant-beginner/agent-control-releases/releases/download/v3.0.3/Agent.Control_3.0.3_x64-setup.exe) | GUI Workflows + Memory panels, approval-wait metric. |
| 1.0.0 | [Agent Control_1.0.0_x64-setup.exe](https://github.com/Hemant-beginner/agent-control-releases/releases/download/v1.0.0/Agent.Control_1.0.0_x64-setup.exe) | First complete local-first release. |
| 0.3.0 | [Agent Control_0.3.0_x64-setup.exe](https://github.com/Hemant-beginner/agent-control-releases/releases/download/v0.3.0/Agent.Control_0.3.0_x64-setup.exe) · [portable](https://github.com/Hemant-beginner/agent-control-releases/releases/download/v0.3.0/agent-control-portable.exe) | Legacy trial build (0.3-era), kept for reference. |

Verify a download before running: check the file's **Digital Signatures**
tab (Signer should read *Agent Control Dev*) — see the signing note below.

All installers on this page are signed with the project dev certificate
("Agent Control Dev"). Because it is a self-signed developer certificate,
Windows may show a SmartScreen warning on machines that don't trust it yet —
check the publisher name matches, then choose **More info → Run anyway** only
if you obtained the file from this page. A CA-issued certificate is planned
for a future release.

## Install / first run

- **Requirements:** Windows 10 or 11 (64-bit), WebView2 runtime (included with modern Windows; the installer checks).
- **Install:** double-click the setup `.exe`. Per-user install, no administrator rights needed. Uninstall via *Settings → Apps → Agent Control*.
- **First launch:** choose your own private admin PIN (4–64 digits) — there is **no shared/default PIN** in current builds. You can then add user accounts (Viewer / Operator / Admin) in Settings → Profile.
- **Forgotten PIN?** An admin with access to the PC can reset it from a terminal:
  `agent-cli agent-control.db auth reset-pin <new-pin>` (see the "Forgot the console PIN?" flow on the lock screen).

## Versions

Versioning is `MAJOR.MINOR.PATCH`:

- **Major** — architecture/platform breaks (e.g. 2.0 control-plane separation, 3.0 plugin ecosystem)
- **Minor** — themed feature set (workflows, memory governance, tenancy, fleet scale…)
- **Patch** — fixes and hardening only

Full change history: [CHANGELOG in the source repo](https://github.com/Hemant-beginner/agent-control/blob/product/CHANGELOG.md)
(product branch). The committed `agent-control-portable.exe` in this repo is the
legacy 0.3.0 portable build; current versions ship as installers only.

## Security

Report vulnerabilities privately to the maintainer — do not open public issues
with credentials, tokens, or private data. See `SECURITY.md` in the source repo.
