<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JImmyB0nes/DynDNS-Updater/main/docs/brand/banner-narrow-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/JImmyB0nes/DynDNS-Updater/main/docs/brand/banner-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JImmyB0nes/DynDNS-Updater/main/docs/brand/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/JImmyB0nes/DynDNS-Updater/main/docs/brand/banner-light.svg" alt="DynDNS Updater. Checks the public IPv4 of a Windows server every 10 minutes and updates DynDNS." width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/JImmyB0nes/DynDNS-Updater/releases/latest"><img src="https://img.shields.io/github/v/release/JImmyB0nes/DynDNS-Updater?style=flat-square&labelColor=2b2e36&color=ff6a33&label=release" alt="Latest release"></a>
  <a href="https://github.com/JImmyB0nes/DynDNS-Updater/releases"><img src="https://img.shields.io/github/downloads/JImmyB0nes/DynDNS-Updater/total?style=flat-square&labelColor=2b2e36&color=ff6a33&label=downloads" alt="Release downloads"></a>
  <img src="https://img.shields.io/badge/Windows-Server%20%7C%20PC-ff6a33?style=flat-square&labelColor=2b2e36" alt="Windows: Server | PC">
  <img src="https://img.shields.io/badge/PowerShell-script-ff6a33?style=flat-square&labelColor=2b2e36" alt="PowerShell: script">
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#files">Files</a> ·
  <a href="#checking-the-updater">Check</a> ·
  <a href="#security">Security</a> ·
  <a href="#uninstall">Uninstall</a>
</p>

The server checks its public IPv4 address **every 10 minutes** and updates your DynDNS host name when the address has changed. You enter the credentials once during setup; they are stored encrypted.

## Requirements

- Windows Server or Windows PC with administrator rights
- Internet connection
- DynDNS account with host name, username and password

## Installation

1. Download `DynDNS-Installer.exe` from the [latest release](https://github.com/JImmyB0nes/DynDNS-Updater/releases/latest) and copy it to the server.
2. Right-click the file and choose **Run as administrator**.
3. Enter the data the installer asks for. The password is not shown while you type.

   ```
   DynDNS Hostname:
   DynDNS Username:
   DynDNS Password:
   ```

The installer then creates the folder, encrypts the credentials, sets the file permissions, creates the scheduled task and runs a first test.

## How it works

```mermaid
flowchart LR
    A["Every 10 minutes"] --> B["Check public IPv4"]
    B --> C{"Changed?"}
    C -- No --> D["Do nothing"]
    C -- Yes --> E["Update DynDNS"]
    E --> F["Write log"]
```

The scheduled task is called `DynDNS`:

| Setting | Value |
| --- | --- |
| Interval | Every 10 minutes |
| User | SYSTEM |
| Logon required | No |

## Files

Everything is stored in `C:\scripts`:

| File | Purpose |
| --- | --- |
| `dyndns.ps1` | The updater |
| `DynDNS.config` | Configuration and encrypted credentials |
| `DynDNS.key` | Key for decryption |
| `DynDNS_LastIP.txt` | Last known public IP |
| `DynDNS.log` | Log |

> [!IMPORTANT]
> Do not delete or change `DynDNS.config` and `DynDNS.key`. The updater needs both to decrypt the credentials.

## Checking the updater

Show the scheduled task. **Last Result** `0` means the last run finished successfully.

```powershell
schtasks /Query /TN "DynDNS" /V /FO LIST
```

Run it now and read the log a few seconds later:

```powershell
schtasks /Run /TN "DynDNS"
Get-Content C:\scripts\DynDNS.log -Tail 10
```

| Log entry | Meaning |
| --- | --- |
| `DynDNS response: good xx.xx.xx.xx` | The host name was updated |
| `No change. IP: xx.xx.xx.xx` | The IP is already known, no request was sent. This is not an error |

To force a full update, delete the stored IP and run the task again:

```powershell
Remove-Item C:\scripts\DynDNS_LastIP.txt -Force
schtasks /Run /TN "DynDNS"
```

## Security

The password is entered hidden and never stored as plain text. The files that hold the credentials also get restricted Windows permissions.

## Uninstall

> [!WARNING]
> The second command deletes the whole folder `C:\scripts`, including the log, the credentials and anything else you keep there.

```powershell
schtasks /Delete /TN "DynDNS" /F
Remove-Item "C:\scripts" -Recurse -Force
```

---

<p align="center">
  <sub><a href="https://jimmybones.de">jimmybones.de</a> · <a href="https://github.com/JImmyB0nes">More projects by JImmyB0nes</a></sub>
</p>
