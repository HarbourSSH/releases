<div align="center">
  <img src="images/logo.png" alt="" width="88">
  <h1>HarbourSSH</h1>
  <p>A free SSH app that keeps your servers and keys together, locked with a key only you have.</p>
  <p><a href="https://github.com/HarbourSSH/releases/releases/latest"><b>Download the latest version</b></a></p>
</div>

![The HarbourSSH window: a list of servers, with details of the selected one beside it](images/servers.png)

This is where the downloads for Windows, Linux and Android live. You can also get them from [harbourssh.co.uk](https://harbourssh.co.uk). Don't trust a copy from anywhere else.

## What it does

- **Terminals.** Open a server with one click, directly or through another server.
- **Files.** Copy them both ways. It asks before replacing anything.
- **Ports.** Use something running on a server as if it were on your own device.
- **Servers inside servers.** Network namespaces and containers open like any other server.
- **An encrypted vault.** It opens with a password or a passkey, and we can't read what's in it.
- **Syncing, if you want it.** It needs a free account. Everything else works without one.

## Which file to get

Every file is on the [latest release](https://github.com/HarbourSSH/releases/releases/latest).

| Your device | The file's name ends in |
| --- | --- |
| Windows 11 | `-setup.exe` |
| Ubuntu 22.04, Debian 12 or newer | `-x64.deb` |
| Raspberry Pi OS 64-bit, or Ubuntu and Debian on ARM | `-arm64.deb` |
| Fedora, Arch, Alpine and other Linux systems | `-x64.AppImage` |
| The same on 64-bit ARM | `-arm64.AppImage` |
| Android 10 or newer | `.apk` |

## Installing it

### Windows

1. Open the file. Windows may say it doesn't recognise the app, because the file isn't signed yet. Choose **More info**, then **Run anyway**.
2. Choose **Install**, or run it without installing. It doesn't need an administrator.

### Ubuntu, Debian and Raspberry Pi OS

In the folder you downloaded it to:

```sh
sudo apt install ./HarbourSSH-*.deb
```

### Other Linux systems

Allow the AppImage to run as a program, then open it:

```sh
chmod +x HarbourSSH-*.AppImage
./HarbourSSH-*.AppImage
```

If it says it can't mount, add `--appimage-extract-and-run` to the end of the second line.

### Android

1. Open the file on your phone. Android asks you to allow your browser to install apps.
2. Allow it, go back and choose **Install**.

HarbourSSH isn't on Google Play, so an app with its name there isn't ours.

## Updating

From 1.1.0, choose **Update now** in the app. On older versions, install the new version over the old one. Your vault stays where it is either way. From 0.2.0, the app tells you when there's a new version, and you can turn that off.

## Checking a file

Each release lists the SHA-256 of its files. To see the one of yours in PowerShell on Windows:

```powershell
Get-FileHash .\HarbourSSH-*-setup.exe
```

On Linux:

```sh
sha256sum HarbourSSH-*
```

The Android app is always signed with the same key. The SHA-256 of its certificate is:

```
C3:E8:AC:F7:E0:39:3E:FE:6E:67:F3:BA:23:76:00:9E:BB:DC:46:40:FF:53:4B:DE:C9:87:71:F1:60:74:77:73
```

## Getting help

Ask on [Discord](https://discord.gg/jMMeza3Gpk), or email [contact@harbourssh.co.uk](mailto:contact@harbourssh.co.uk) if it's private. Found a security problem? Please email it instead of posting it.

This repository only holds the downloads, not the app's code. The licences of the libraries and fonts inside the app are in `LICENCES.txt` on each release.
