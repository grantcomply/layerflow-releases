# LayerFlow downloads

LayerFlow is a music sketchpad for Windows 11: you build a track in layers, write a part once and stack other sounds on it. [LayerFlow Ideas](#layerflow-ideas-for-android) is its small companion for Android phones.

## LayerFlow for Windows

**[Download the newest version](../../releases/latest)**: take the file that ends in `_x64-setup.exe`.

This repository holds only the finished apps. LayerFlow's source code is not here, and the "Source code" files that GitHub adds to every release contain only this page.

### Installing

1. Run the installer. It installs for your Windows account only and does not ask for an administrator.
2. Windows may say **"Windows protected your PC"**, because the installer has no paid code-signing certificate. Choose **More info**, then **Run anyway**.

If you want to be sure that the file is complete and the one published here, compare its SHA-256 with the `.sha256` file beside it. In PowerShell:

```powershell
Get-FileHash .\LayerFlow_<version>_x64-setup.exe -Algorithm SHA256
```

### Updating

LayerFlow looks here for a newer version when it starts, and shows a small **Update** button when there is one. Nothing is downloaded until you choose to install it. You can turn the check off under Help, "About and updates".

You can also run a newer installer over the installed version. Either way your projects, settings and saved sounds are kept.

### The files of a release

| File | For |
| --- | --- |
| `LayerFlow_<version>_x64-setup.exe` | You: the installer |
| `LayerFlow_<version>_x64-setup.exe.sha256` | You: its SHA-256 |
| `LayerFlow_<version>_x64-setup.exe.sig` | LayerFlow: the signature it checks before it installs an update |
| `latest.json` | LayerFlow: which version is the newest, and what is new in it |

## LayerFlow Ideas, for Android

A light grid for beats, bass lines and chords on the phone. An idea can be shared as a file, which LayerFlow for Windows opens. It needs a 64-bit phone with Android 7 or newer.

**[See its versions](../../releases?q=ideas-v&expanded=true)**, the newest one first. They are marked "Pre-release" only so that "Latest" stays LayerFlow for Windows.

### Installing it

1. Open this page on the phone, open the newest version and tap the file that ends in `.apk`.
2. Android asks before it lets your browser install apps. Tap **Settings**, turn on **Allow from this source**, and go back.
3. Tap **Install**. Google Play Protect may say that it does not know the developer, or offer to scan the app. That is because the app does not come from the Play Store. Choose **More details**, then **Install anyway**.

You can turn "Allow from this source" off again afterwards.

### Updating it

From version 0.6.0 on, the app looks here for a newer version about once a day, and shows **Update** in its list of ideas when there is one. Nothing is downloaded until you tap it, and Android asks before it installs. The first time, you must allow LayerFlow Ideas itself to install its updates. You can turn the check off in the app.

Older versions do not update themselves: install a newer one by hand, as above. It installs over 0.4.0 and later and keeps your ideas. An even older one must be removed first, and its ideas go with it: share those you want to keep.

The file `ideas.json` and the release "For LayerFlow Ideas: which version is the newest" are only for the app.
