# soxu-releases

[![Latest release](https://img.shields.io/github/v/release/TanCan1998/soxu-releases?style=flat-square&logo=github)](https://github.com/TanCan1998/soxu-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/TanCan1998/soxu-releases/total?style=flat-square&logo=github&label=downloads&cacheSeconds=600)](https://github.com/TanCan1998/soxu-releases/releases)
[![License](https://img.shields.io/github/license/TanCan1998/soxu-releases?style=flat-square&logo=gnu)](https://github.com/TanCan1998/soxu-releases/blob/main/LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/TanCan1998/soxu-releases?style=flat-square&logo=git&label=last%20commit)](https://github.com/TanCan1998/soxu-releases/commits/main)

[![Self Check](https://github.com/TanCan1998/soxu-releases/actions/workflows/self-check.yml/badge.svg?branch=main)](https://github.com/TanCan1998/soxu-releases/actions/workflows/self-check.yml)
[![Release build](https://github.com/TanCan1998/soxu-releases/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/TanCan1998/soxu-releases/actions/workflows/release.yml)

Verified cross-platform release builds, Scoop bucket, Homebrew tap and Winget manifests for **Soxu**.

## Verification & Provenance

Every release includes:
- Live binary smoke checks (`soxu --version`, `soxu-daemon` live `/api/health` + `soxu status --json`) on its target OS before publishing
- `SHA256SUMS` checksum manifest
- GitHub SLSA Build Provenance attestations (`gh attestation verify <archive> -R TanCan1998/soxu-releases`)

## Installation

### Scoop (Windows)

```powershell
scoop bucket add soxu https://github.com/TanCan1998/soxu-releases
scoop install soxu/soxu
```

### Homebrew (macOS / Linux)

```sh
brew tap TanCan1998/soxu-releases https://github.com/TanCan1998/soxu-releases
brew install soxu
```

### Winget (Windows)

Manifests are maintained under `winget/TanCan1998.Soxu/` on every tagged release.
