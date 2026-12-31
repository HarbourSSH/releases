# HarbourSSH downloads

HarbourSSH is a free SSH app for Windows, Linux and Android. It keeps your servers, keys and passwords in an encrypted vault, and opens terminals, copies files and forwards ports.

**[Get the latest version](https://github.com/HarbourSSH/releases/releases/latest)**, or download it from [harbourssh.co.uk](https://harbourssh.co.uk). Only download it from here or from there.

## Installing on Windows

1. Download the file that ends in `-setup.exe` and open it.
2. Windows may say it doesn't recognise the app, because the file isn't signed yet. Choose **More info**, then **Run anyway**.
3. Choose **Install**, or run it without installing.

It's made for Windows 11, and doesn't need an administrator. It may work on 64-bit Windows 10, but that hasn't been tested.

## Installing on Linux

Files with `x64` in their name are for Intel and AMD PCs. Files with `arm64` are for 64-bit ARM, such as a Raspberry Pi with the 64-bit system.

On Ubuntu 22.04, Debian 12, Raspberry Pi OS or anything newer, download the `.deb`:

```sh
sudo apt install ./HarbourSSH-0.2.0-x64.deb
```

On anything else, Alpine included, download the AppImage and let it run as a program:

```sh
chmod +x HarbourSSH-0.2.0-x64.AppImage
./HarbourSSH-0.2.0-x64.AppImage
```

If it says it can't mount the AppImage, add `--appimage-extract-and-run` after its name.

## Installing on Android

1. Download the `.apk` on your phone and open it. It needs Android 10 or newer.
2. Android asks you to allow your browser to install apps. Allow it, and go back.
3. Choose **Install**.

It isn't on Google Play. New versions install over the old one, and your vault stays.

## Checking a file

Each release lists the SHA-256 of its files. In PowerShell:

```powershell
Get-FileHash .\HarbourSSH-0.2.0-setup.exe
```

On Linux, use `sha256sum`. The Android app is always signed with the same key. The SHA-256 of its certificate is:

```
C3:E8:AC:F7:E0:39:3E:FE:6E:67:F3:BA:23:76:00:9E:BB:DC:46:40:FF:53:4B:DE:C9:87:71:F1:60:74:77:73
```

## Help

Ask on [Discord](https://discord.gg/jMMeza3Gpk).

This repository only holds the downloads. The licences of the libraries and fonts inside the app are in `LICENCES.txt` on each release.
