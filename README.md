# HarbourSSH downloads

HarbourSSH is a free SSH app for Windows. It keeps your servers, keys and passwords in an encrypted vault, and opens terminals, copies files and forwards ports.

**[Get the latest version](https://github.com/HarbourSSH/releases/releases/latest)**, or download it from [harbourssh.co.uk](https://harbourssh.co.uk).

## Installing

1. Download the file that ends in `-setup.exe` and open it.
2. Windows may say it doesn't recognise the app, because the file isn't signed yet. Choose **More info**, then **Run anyway**.
3. Choose **Install**, or run it without installing.

It's made for Windows 11, and doesn't need an administrator. It may work on 64-bit Windows 10, but that hasn't been tested. Only download it from here or from harbourssh.co.uk.

## Checking the file

Each release lists the SHA-256 of its installer. To compare it in PowerShell:

```powershell
Get-FileHash .\HarbourSSH-0.1.2-setup.exe
```

## Help

Ask on [Discord](https://discord.gg/jMMeza3Gpk).

This repository only holds the downloads. The licences of the libraries and fonts inside the app are in `LICENCES.txt` on each release.
