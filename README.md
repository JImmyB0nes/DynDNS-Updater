🔄 **Automatische DynDNS-Aktualisierung**
Der Windows Server prüft **alle 10 Minuten** seine öffentliche IPv4-Adresse und aktualisiert den hinterlegten DynDNS-Hostnamen automatisch, sobald sich die IP-Adresse ändert.
🔐 **Die DynDNS-Zugangsdaten werden verschlüsselt gespeichert.**
Das Passwort wird bei der Einrichtung nicht sichtbar angezeigt und anschließend verschlüsselt auf dem Server abgelegt.



* * *

## 📋 Voraussetzungen

*   🖥️ Windows Server / Windows-PC
    
*   🔑 Administratorrechte
    
*   🌐 DynDNS-Account
    
*   🏷️ DynDNS-Hostname
    
*   👤 DynDNS-Benutzername
    
*   🔒 DynDNS-Passwort
    
*   🌍 Internetzugang
    

* * *

## 🚀 1. Installer starten

Die Datei:
DynDNS-installer.rar
auf den Windows Server kopieren.
Anschließend die EXE **als Administrator** starten.
💡 **Tipp:**
Rechtsklick auf die EXE → **Als Administrator ausführen**

* * *

## 🔐 2. DynDNS-Zugangsdaten eingeben

Der Installer fragt nacheinander folgende Daten ab:

```
DynDNS Hostname:
DynDNS Benutzername:
DynDNS Passwort:
```

🔒 Das Passwort wird während der Eingabe **nicht angezeigt**.
Nach der Eingabe werden die Zugangsdaten verschlüsselt gespeichert.

### 🔐 Sicherheit

Die Zugangsdaten werden **nicht als Klartext-Passwort** gespeichert.
Im Installationsverzeichnis werden unter anderem folgende Dateien angelegt:

```
C:\scripts\
├── 🔧 dyndns.ps1
├── 🔐 DynDNS.config
├── 🔑 DynDNS.key
├── 💾 DynDNS_LastIP.txt
└── 📋 DynDNS.log
```

Die Dateien mit den Zugangsdaten erhalten zusätzlich eingeschränkte Windows-Dateiberechtigungen.

* * *

## ⚙️ 3. Automatische Einrichtung

Der Installer erledigt die komplette Einrichtung automatisch.
Dabei werden:

*   📁 der Installationsordner erstellt
    
*   🔐 die Zugangsdaten verschlüsselt gespeichert
    
*   🔧 der DynDNS-Updater eingerichtet
    
*   🛡️ die Dateiberechtigungen gesetzt
    
*   ⏰ die Windows-Aufgabe erstellt
    
*   🧪 ein Funktionstest durchgeführt
    

* * *

## ⏰ 4. Automatische Windows-Aufgabe

Es wird automatisch eine geplante Aufgabe mit dem Namen

```
DynDNS
```

erstellt.

### Einstellungen

| Einstellung | Wert |
| --- | --- |
| ⏱️ Intervall | Alle 10 Minuten |
| 👤 Benutzer | SYSTEM |
| 🔄 Ausführung | Automatisch |
| 🖥️ Anmeldung erforderlich | Nein |
| ✅ Aufgabe | Aktiviert |

Die Aktualisierung läuft damit vollständig im Hintergrund.

* * *

## 🧪 5. Funktionstest

Nach der Installation führt der Installer automatisch einen ersten Test durch.

### ✅ Erfolgreiches Update

Beispielsweise:

```
DynDNS Antwort: good xx.xx.xx.xx
DynDNS erfolgreich aktualisiert.
```

### ℹ️ IP unverändert

Wenn die IP bereits bekannt ist:

```
Keine Aenderung. IP: xx.xx.xx.xx
```

Das ist **kein Fehler**. In diesem Fall wird kein unnötiger Update-Request an DynDNS gesendet.

* * *

## 🔎 6. Windows-Aufgabe kontrollieren

Mit folgendem Befehl kann geprüft werden, ob die Aufgabe korrekt eingerichtet wurde:

```powershell
schtasks /Query /TN "DynDNS" /V /FO LIST
```

Folgende Werte sollten vorhanden sein:

```
Status:                     Bereit
Status der geplanten Aufgabe: Aktiviert
Als Benutzer ausführen:     SYSTEM
Wiederholung:               alle 10 Minuten
Letztes Ergebnis:           0
```

### 🟢 Wichtig

**Letztes Ergebnis:** `0`
bedeutet, dass der letzte Lauf erfolgreich beendet wurde.

* * *

## ▶️ 7. DynDNS manuell starten

Für einen manuellen Test kann die Aufgabe jederzeit gestartet werden:

```powershell
schtasks /Run /TN "DynDNS"
```

Danach einige Sekunden warten.

* * *

## 📋 8. Log kontrollieren

Das Protokoll befindet sich unter:

```
C:\scripts\DynDNS.log
```

Die letzten Einträge anzeigen:

```powershell
Get-Content C:\scripts\DynDNS.log -Tail 10
```

### ✅ Erfolgreiches Update

```
IP geaendert:  -> xx.xx.xx.xx
DynDNS Antwort: good xx.xx.xx.xx
DynDNS erfolgreich aktualisiert.
```

### ℹ️ Keine Änderung

```
Keine Aenderung. IP: xx.xx.xx.xx
```

* * *

## 🔄 9. Update erzwingen

Für einen vollständigen Funktionstest kann die zuletzt gespeicherte IP gelöscht werden.

```powershell
Remove-Item C:\scripts\DynDNS_LastIP.txt -Force
```

Anschließend die Aufgabe starten:

```powershell
schtasks /Run /TN "DynDNS"
```

Danach das Log prüfen:

```powershell
Get-Content C:\scripts\DynDNS.log -Tail 5
```

### 🟢 Erwartetes Ergebnis

```
IP geaendert:  -> xx.xx.xx.xx
DynDNS Antwort: good xx.xx.xx.xx
DynDNS erfolgreich aktualisiert.
```

* * *

## 🛠️ 10. Fehlerbehebung

### ❌ DynDNS wird nicht aktualisiert

Zuerst das Log prüfen:

```powershell
Get-Content C:\scripts\DynDNS.log -Tail 20
```

Danach die Aufgabe manuell starten:

```powershell
schtasks /Run /TN "DynDNS"
```

Anschließend erneut das Log prüfen.

* * *

### 🔐 Zugangsdaten / Konfiguration prüfen

Die Konfigurationsdateien befinden sich unter:

```
C:\scripts\DynDNS.config
C:\scripts\DynDNS.key
```

⚠️ **Diese Dateien nicht löschen oder verändern.**
Sie werden für die verschlüsselte Speicherung und Entschlüsselung der DynDNS-Zugangsdaten benötigt.

* * *

## 🗑️ 11. Deinstallation

### ⏰ Geplante Aufgabe entfernen

```powershell
schtasks /Delete /TN "DynDNS" /F
```

### 📁 Installationsordner entfernen

Anschließend kann der Ordner

```
C:\scripts
```

entfernt werden.
⚠️ Dabei werden auch Logdatei und verschlüsselte Zugangsdaten gelöscht.

* * *

# ✅ Ergebnis

Nach erfolgreicher Installation läuft die Lösung vollständig automatisch:

```
🖥️ Windows Server
       ↓
⏰ alle 10 Minuten
       ↓
🌍 öffentliche IPv4-Adresse prüfen
       ↓
🔎 IP geändert?
       ↓
   ┌───┴───┐
   │       │
  Nein    Ja
   │       │
   ↓       ↓
 ℹ️       🌐
nichts   DynDNS
tun      aktualisieren
           ↓
        📋 Log schreiben
```

### 🔐 Sicherheit

**Hostname, Benutzername und Passwort müssen nicht dauerhaft manuell im Script hinterlegt werden.**
Das Passwort wird bei der Installation verdeckt eingegeben und **verschlüsselt gespeichert**.

### 🎯 Betrieb

**Einmal installieren → danach automatische Aktualisierung alle 10 Minuten.**