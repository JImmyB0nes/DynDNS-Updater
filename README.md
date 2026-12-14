# DynDNS-Updater

🔄 **Automatic DynDNS Updates**
The Windows Server checks its public IPv4 address **every 10 minutes** and automatically updates the configured DynDNS hostname whenever the IP address changes.

🔐 **The DynDNS credentials are stored encrypted.**
The password is not displayed during setup and is then stored encrypted on the server.

* * *

## 📋 Requirements

*   🖥️ Windows Server / Windows PC

*   🔑 Administrator rights

*   🌐 DynDNS account

*   🏷️ DynDNS hostname

*   👤 DynDNS username

*   🔒 DynDNS password

*   🌍 Internet connection

* * *

## 🚀 1. Start the Installer

Copy the file:
DynDNS-installer.rar
to the Windows Server.
Then start the EXE **as Administrator**.

💡 **Tip:**
Right-click the EXE → **Run as administrator**

* * *

## 🔐 2. Enter the DynDNS Credentials

The installer asks for the following data in sequence:

```
DynDNS Hostname:
DynDNS Username:
DynDNS Password:
```

🔒 The password is **not displayed** while entering it.
After entering, the credentials are stored encrypted.

### 🔐 Security

The credentials are **not stored as a plain-text password**.
The following files are created in the installation directory, among others:

```
C:\scripts\
├── 🔧 dyndns.ps1
├── 🔐 DynDNS.config
├── 🔑 DynDNS.key
├── 💾 DynDNS_LastIP.txt
└── 📋 DynDNS.log
```

The files containing credentials additionally receive restricted Windows file permissions.

* * *

## ⚙️ 3. Automatic Setup

The installer completes the entire setup automatically.
It will:

*   📁 create the installation folder

*   🔐 store the credentials encrypted

*   🔧 set up the DynDNS updater

*   🛡️ set the file permissions

*   ⏰ create the Windows task

*   🧪 run a functionality test

* * *

## ⏰ 4. Automatic Windows Task

A scheduled task named

```
DynDNS
```

is created automatically.

### Settings

| Setting | Value |
| --- | --- |
| ⏱️ Interval | Every 10 minutes |
| 👤 User | SYSTEM |
| 🔄 Execution | Automatic |
| 🖥️ Logon required | No |
| ✅ Task | Enabled |

The update therefore runs completely in the background.

* * *

## 🧪 5. Functionality Test

After installation, the installer automatically runs a first test.

### ✅ Successful Update

For example:

```
DynDNS response: good xx.xx.xx.xx
DynDNS updated successfully.
```

### ℹ️ IP Unchanged

If the IP is already known:

```
No change. IP: xx.xx.xx.xx
```

This is **not an error**. In this case, no unnecessary update request is sent to DynDNS.

* * *

## 🔎 6. Check the Windows Task

The following command can be used to verify that the task was set up correctly:

```powershell
schtasks /Query /TN "DynDNS" /V /FO LIST
```

The following values should be present:

```
Status:                     Running / Ready
Scheduled Task State:       Enabled
Run As User:                SYSTEM
Repeat:                     Every 10 minutes
Last Result:                0
```

### 🟢 Important

**Last Result:** `0`
means the last run finished successfully.

* * *

## ▶️ 7. Start DynDNS Manually

For a manual test, the task can be started at any time:

```powershell
schtasks /Run /TN "DynDNS"
```

Then wait a few seconds.

* * *

## 📋 8. Check the Log

The log file is located at:

```
C:\scripts\DynDNS.log
```

Show the last entries:

```powershell
Get-Content C:\scripts\DynDNS.log -Tail 10
```

### ✅ Successful Update

```
IP changed:  -> xx.xx.xx.xx
DynDNS response: good xx.xx.xx.xx
DynDNS updated successfully.
```

### ℹ️ No Change

```
No change. IP: xx.xx.xx.xx
```

* * *

## 🔄 9. Force an Update

For a full functionality test, the last stored IP can be deleted.

```powershell
Remove-Item C:\scripts\DynDNS_LastIP.txt -Force
```

Then start the task:

```powershell
schtasks /Run /TN "DynDNS"
```

Then check the log:

```powershell
Get-Content C:\scripts\DynDNS.log -Tail 5
```

### 🟢 Expected Result

```
IP changed:  -> xx.xx.xx.xx
DynDNS response: good xx.xx.xx.xx
DynDNS updated successfully.
```

* * *

## 🛠️ 10. Troubleshooting

### ❌ DynDNS Is Not Updating

First check the log:

```powershell
Get-Content C:\scripts\DynDNS.log -Tail 20
```

Then start the task manually:

```powershell
schtasks /Run /TN "DynDNS"
```

Then check the log again.

* * *

### 🔐 Check Credentials / Configuration

The configuration files are located at:

```
C:\scripts\DynDNS.config
C:\scripts\DynDNS.key
```

⚠️ **Do not delete or modify these files.**
They are required for the encrypted storage and decryption of the DynDNS credentials.

* * *

## 🗑️ 11. Uninstallation

### ⏰ Remove the Scheduled Task

```powershell
schtasks /Delete /TN "DynDNS" /F
```

### 📁 Remove the Installation Folder

Then the folder

```
C:\scripts
```

can be removed.
⚠️ This also deletes the log file and the encrypted credentials.

* * *

# ✅ Result

After a successful installation, the solution runs fully automatically:

```
🖥️ Windows Server
       ↓
⏰ every 10 minutes
       ↓
🌍 check public IPv4 address
       ↓
🔎 IP changed?
       ↓
   ┌───┴───┐
   │       │
  No      Yes
   │       │
   ↓       ↓
 ℹ️       🌐
do      DynDNS
nothing update
           ↓
        📋 write log
```

### 🔐 Security

**Hostname, username, and password do not need to be permanently hardcoded in the script.**
The password is entered hidden during installation and **stored encrypted**.

### 🎯 Operation

**Install once → then automatic updates every 10 minutes.**