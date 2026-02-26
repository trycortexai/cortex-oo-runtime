# cortex-oo-runtime

Pre-built ONLYOFFICE x2t converter binaries for [Cortex Workspace](https://github.com/trycortexai/cortex-workspace) CI builds.

## What this repo hosts

GitHub Release assets containing platform-specific `converter/` directories extracted from [ONLYOFFICE DesktopEditors](https://github.com/ONLYOFFICE/DesktopEditors) releases. These are used by Cortex Workspace's office-viewer extension to convert Office documents.

Each release is tagged to match the upstream ONLYOFFICE version (e.g. `v9.1.0`) and contains:

| Asset | Source | Size |
|-------|--------|------|
| `oo-converter-darwin-arm64.tar.zst` | `ONLYOFFICE-arm.dmg` | ~50-100 MB |
| `oo-converter-darwin-x64.tar.zst` | `ONLYOFFICE-x86_64.dmg` | ~50-100 MB |
| `oo-converter-win32-x64.tar.zst` | `DesktopEditors_x64.zip` | ~50-100 MB |

## Why

Downloading the full ONLYOFFICE DesktopEditors package (~500 MB) on every CI cache miss is slow and fragile. Hosting just the extracted converter binaries here makes CI builds faster and more reliable.

## Updating

When bumping the ONLYOFFICE version in cortex-workspace, run:

```bash
cd cortex-workspace
./scripts/upload-oo-converter.sh
```

This downloads the new ONLYOFFICE releases, extracts the converter directories, and uploads them as release assets here.
