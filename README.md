# LayerFlow downloads

LayerFlow is a music sketchpad for Windows 11: you build a track in layers, write a part once and stack other sounds on it.

**[Download the newest version](../../releases/latest)**: take the file that ends in `_x64-setup.exe`.

This repository holds only the finished installers. LayerFlow's source code is not here, and the "Source code" files that GitHub adds to every release contain only this page.

## Installing

1. Run the installer. It installs for your Windows account only and does not ask for an administrator.
2. Windows may say **"Windows protected your PC"**, because the installer has no paid code-signing certificate. Choose **More info**, then **Run anyway**.

If you want to be sure that the file is complete and the one published here, compare its SHA-256 with the `.sha256` file beside it. In PowerShell:

```powershell
Get-FileHash .\LayerFlow_<version>_x64-setup.exe -Algorithm SHA256
```

## Updating

LayerFlow looks here for a newer version when it starts, and shows a small **Update** button when there is one. Nothing is downloaded until you choose to install it. You can turn the check off under Help, "About and updates".

You can also run a newer installer over the installed version. Either way your projects, settings and saved sounds are kept.

## The files of a release

| File | For |
| --- | --- |
| `LayerFlow_<version>_x64-setup.exe` | You: the installer |
| `LayerFlow_<version>_x64-setup.exe.sha256` | You: its SHA-256 |
| `LayerFlow_<version>_x64-setup.exe.sig` | LayerFlow: the signature it checks before it installs an update |
| `latest.json` | LayerFlow: which version is the newest, and what is new in it |
