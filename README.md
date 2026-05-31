# ghe-dist

Public **distribution mirror** for [Dubhlan-Ghe](https://github.com/shaundolan/ghe) — a
deterministic-first AI agent runtime. The source code lives in a private repository; this repo
holds **only the compiled release binaries** so package managers (Scoop, winget, Chocolatey,
apt/dnf) can download them anonymously.

Releases here are produced automatically by the source repo's `release.yml` workflow
(the `mirror-to-dist` job) and mirror the same version tags (`v1.x.y`).

## Assets per release

| Asset | What it is |
| --- | --- |
| `ghe-x86_64-pc-windows-msvc.zip` | `ghe` CLI for Windows |
| `ghe-x86_64-unknown-linux-gnu.tar.{bz2,gz}` | `ghe` CLI for Linux |
| `Dubhlan-Ghe-Setup.exe` | Windows desktop installer (Squirrel) |
| `Dubhlan-Ghe-win32-x64.zip` | Windows desktop portable |
| `dubhlan-ghe_<ver>_amd64.deb` | Linux desktop (Debian/Ubuntu) |
| `dubhlan-ghe-<ver>-1.x86_64.rpm` | Linux desktop (Fedora/RHEL) |
| `*.flatpak` | Linux desktop (Flatpak bundle) |

## Install

See the source project's README, or use a package manager:

```powershell
# Windows (Scoop)
scoop bucket add ghe https://github.com/shaundolan/scoop-ghe
scoop install ghe
```

```bash
# Linux (Debian/Ubuntu)
curl -LO https://github.com/shaundolan/ghe-dist/releases/download/v1.36.0/dubhlan-ghe_1.36.0_amd64.deb
sudo apt install ./dubhlan-ghe_1.36.0_amd64.deb
```
