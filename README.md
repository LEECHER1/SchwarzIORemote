<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/logo-light.png">
    <img alt="SchwarzIO Remote Logo" src="docs/images/logo-light.png" width="128" height="128">
  </picture>

  <h1>SchwarzIO Remote</h1>

  <p>
    <strong>Schneller, selbst gehosteter Fernzugriff für macOS, Windows, Browser &amp; Android</strong><br>
    Hardware-beschleunigtes GPU-Streaming · Lippensynchrones 48-kHz-Audio · Ende-zu-Ende-verschlüsselt &amp; Ed25519-signiert
  </p>

  <p>
    <a href="https://github.com/LEECHER1/SchwarzIORemote/releases/latest">
      <img src="https://img.shields.io/github/v/release/LEECHER1/SchwarzIORemote?label=Release&color=0A84FF&style=flat-square" alt="Latest Release">
    </a>
    <img src="https://img.shields.io/badge/Status-Beta%20(In%20Entwicklung)-f59e0b?style=flat-square" alt="Beta Status">
    <img src="https://img.shields.io/badge/Plattformen-macOS%20%C2%B7%20Windows%20%C2%B7%20Web%20%C2%B7%20Android-22c55e?style=flat-square" alt="Plattformen">
    <img src="https://img.shields.io/badge/Updates-Ed25519%20signiert-6366f1?style=flat-square" alt="Ed25519 signiert">
  </p>

  <p>
    <a href="#-funktionen">Funktionen</a> ·
    <a href="#-screenshots">Screenshots</a> ·
    <a href="#-installation">Installation</a> ·
    <a href="#-bedienung--erste-schritte">Bedienung</a> ·
    <a href="#-sicherheit">Sicherheit</a> ·
    <a href="https://github.com/LEECHER1/SchwarzIORemote/releases">Downloads</a>
  </p>
</div>

---

> [!NOTE]
> **Beta-Hinweis:** SchwarzIO Remote befindet sich in aktiver Entwicklung. Kernfunktionen wie GPU-Fernsteuerung, Audio, Adressbuch, Mehrmonitor-Betrieb und signierte Updates laufen bereits im Alltagseinsatz, einzelne Bereiche und Plattformen werden laufend erweitert.

---

## Überblick

**SchwarzIO Remote** ist eine eigene, schlanke Remote-Desktop-Lösung mit nativer Hardware-Pipeline statt schwerfälliger Browser-Wrappers. Ein zentrales Web-Portal verwaltet Konto, Adressbuch und Signalisierung, während Bild, Ton und Eingaben direkt und verschlüsselt per WebRTC zwischen Host und Viewer übertragen werden.

### Aktuelle Versionen (`v0.6.103`)

| Komponente | Version | Zielplattform | Paket |
| :--- | :--- | :--- | :--- |
| **Web-Portal** | `0.6.103` | Self-Hosted (Docker / Node.js) | `schwarzio-remote-0.6.103.sioupdate` |
| **macOS App** | `Beta 0.149` | Apple Silicon (`arm64`, macOS 14+) | `SchwarzIO-Remote-mac-Beta-0.149-arm64.zip` |
| **Windows App & Dienst** | `0.6.99` | Windows 10/11 (`x64`) | `SchwarzIO-Remote-windows-0.6.99-x64.zip` |
| **Android App** | `Beta 0.2.5` | Android (Client + Host-Addon) | siehe [Releases](https://github.com/LEECHER1/SchwarzIORemote/releases) |

---

## ✨ Funktionen

- **Natives GPU-Video-Streaming:**
  - **macOS:** VideoToolbox Hardware-Decoder → `AVSampleBufferDisplayLayer` mit adaptivem `CMTimebase`-PLL-Puffer für flüssige 60/120-Hz-ProMotion-Wiedergabe.
  - **Windows:** D3D11/DXGI-Aufnahme direkt über GPU-Encoder (Intel Quick Sync VDEnc, NVIDIA NVENC, AMD AMF, Fallback `libx264`) sowie nativer Media-Foundation-D3D11VA-Viewer.
  - Unterstützt **720p, 1080p, 1440p & 4K** mit bis zu **60 FPS** sowie einen dedizierten **Spiel-/Stream-Modus (120 FPS)** inkl. 3D-Maus (Pointer-Lock) und Gamepad-Weiterleitung.
- **Lippensynchroner 48-kHz-Systemton:**
  - Windows-WASAPI-Loopback mit 1-ms-Präzisionstimer (`timeBeginPeriod(1)`) und phasengekoppelter Sender-Taktung.
  - CoreAudio `AVAudioSourceNode` mit adaptivem WLAN-Jitter-Puffer, klickfreier Resampling-PLL und gekoppelter A/V-Lippensynchronisation.
- **Volle Bildschirm-Kontrolle:**
  - **Separate PC-Monitor-Auflösung:** Ändert auf Wunsch direkt die echte Monitor-Auflösung am entfernten Windows-PC (aus den real unterstützten Modi inkl. *„Original wiederherstellen“*), unabhängig von der Stream-Auflösung.
  - **Mehrmonitor-Wechsel** direkt aus der Sitzungsleiste sowie optionaler **Virtueller Monitor** (Windows VDD / macOS Virtual Display).
- **Alltags-Werkzeuge direkt in der Sitzung:**
  - **Zwischenablage** (Senden & Empfangen getrennt steuerbar)
  - **Dateiübertragung** (Drag & Drop oder Dateiauswahl)
  - **Integrierter Sitzungschat**
  - **Sondertasten** (`Strg+Alt+Entf`, Sperren, Task-Manager u. a.)
- **Windows-Systemdienst (Pre-Login & UAC):**
  - Optionaler Windows-Dienst für unbeaufsichtigten Zugriff bereits vor der Anmeldung, über Sperrbildschirm und UAC-Dialoge hinweg.
- **Kryptografisch signierte Updates:**
  - Alle Portal- und Desktop-Updates sind **Ed25519-signiert** und werden vor der Installation automatisch geprüft.

---

## 🖼 Screenshots

### Desktop-Oberfläche (Adressbuch & Eigener Host)
Übersichtliches Hauptfenster im Dark- und Light-Mode mit Adressbuch, Online-Status, 9-stelliger Host-ID, Einmalcode und Konfiguration für den Einfachen Zugriff:

<p align="center">
  <img src="docs/images/desktop-dashboard.png" alt="SchwarzIO Remote Desktop-Oberfläche" width="880">
</p>

### Schwebende Sitzungsleiste & Systemton
Die halbtransparente, frei verschiebbare und einklappbare Sitzungsleiste zeigt live Verbindungsart (`Direkt` / `Relay`), Auflösung, Bildrate sowie alle Sitzungswerkzeuge:

<p align="center">
  <img src="docs/images/session-toolbar.png" alt="Schwebende Sitzungsleiste" width="760">
</p>

<p align="center">
  <img src="docs/images/session-audio.png" alt="Systemton-Steuerung in der Sitzungsleiste" width="620">
</p>

### Web-Portal (Browser) & Android-Client

<table>
  <tr>
    <td align="center" width="62%">
      <img src="docs/images/web-display-menu.png" alt="Web-Portal Bild- und Qualitätseinstellungen" width="100%"><br>
      <sub><b>Web-Portal im Browser</b> – Bildqualität, Skalierung &amp; Profilwahl ohne Installation</sub>
    </td>
    <td align="center" width="38%">
      <img src="docs/images/android-login.png" alt="SchwarzIO Remote Android-App" width="240"><br>
      <sub><b>Android-App</b> – Portal-Login mit AES-256 Keystore</sub>
    </td>
  </tr>
</table>

---

## 🚀 Installation

Alle fertigen Pakete findest du immer unter **[Releases](https://github.com/LEECHER1/SchwarzIORemote/releases/latest)**.

### 1. macOS (Apple Silicon, macOS 14+)

1. Lade `SchwarzIO-Remote-mac-Beta-<version>-arm64.zip` aus dem aktuellen Release herunter.
2. Entpacke das ZIP und ziehe **`SchwarzIO Engine Host.app`** in deinen Ordner **`Programme` (`/Applications`)**.
3. Beim ersten Start (da die Beta aktuell ad-hoc signiert ist):
   - Rechtsklick auf die App → **Öffnen** (oder in *Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen*).
4. Wenn dieser Mac auch als **Host** gesteuert werden soll, erlaube unter *Systemeinstellungen → Datenschutz & Sicherheit*:
   - **Bildschirm- & Systemaudioaufnahme**
   - **Bedienungshilfen** (für Maus & Tastatur)
5. Melde dich in der Seitenleiste an deinem Portal an — zukünftige Updates lädt und verifiziert die App automatisch im Hintergrund.

---

### 2. Windows (Windows 10 / 11 · x64)

**Voraussetzungen:** Microsoft Edge WebView2 Runtime (auf Windows 11 vorinstalliert) und PowerShell.

1. Lade `SchwarzIO-Remote-windows-<version>-x64.zip` aus dem aktuellen Release herunter und entpacke das Archiv in einen beliebigen Ordner.
2. Öffne PowerShell in diesem Ordner und starte den Installer:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install-SchwarzIO.ps1
   ```
   - Installiert die App sauber nach `%LOCALAPPDATA%\Programs\SchwarzIO Remote`, legt den Startmenü-Eintrag an und richtet die lokale Python-Laufzeit (`.venv`) ein.
   - Bestehende Einstellungen, Host-Identität und das Adressbuch bleiben bei Updates erhalten.
3. **Optional – Systemdienst für Pre-Login & UAC** (in einer Administrator-PowerShell im Installationsordner):
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install-Service.ps1
   ```
4. **Optional – Virtueller Monitor (Headless / Zusatzbildschirm):**
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install-VirtualDisplay.ps1
   ```
5. **Rollback bei Bedarf:**
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Restore-SchwarzIO.ps1 -BackupName <Sicherungsname>
   ```

---

### 3. Web-Portal (Self-Hosted Update)

1. Lade `schwarzio-remote-<version>.sioupdate` aus dem aktuellen Release herunter.
2. Melde dich als Administrator im Web-Portal an.
3. Öffne **Menü → Einstellungen → Updates** und lade die `.sioupdate`-Datei hoch (oder nutze die integrierte GitHub-Update-Prüfung).
4. Das Portal prüft automatisch die Ed25519-Signatur, wendet das Update atomar an und startet sauber neu.

---

### 4. Android

1. Lade `SchwarzIO-Remote-android-<version>.apk` (Client) sowie bei Bedarf `SchwarzIO-Remote-android-host-addon-<version>.apk` aus dem Release herunter.
2. Installiere die APK auf deinem Android-Gerät (*Installation aus unbekannten Quellen* für den Browser/Dateimanager erlauben).
3. Trage beim ersten Start deine Portal-Adresse ein und melde dich an.

---

## 🧭 Bedienung & Erste Schritte

### Zugangsarten beim Verbinden
Jeder registrierte Host unterstützt drei getrennte, sichere Zugangswege:

1. **Einmalcode (8 Zeichen):** Gilt 5 Minuten und genau einmalig — ideal für spontanen Support.
2. **Lokale Freigabe:** Verbindung nur mit der 9-stelligen Host-ID anfragen; am Ziel-PC erscheint eine Bestätigung (*Zulassen / Ablehnen*).
3. **Einfacher Zugriff (Gerätepasswort):** Dauerhaftes, lokal auf dem Host gespeichertes Passwort (geschützt via macOS App-Speicher bzw. Windows DPAPI) für den unbeaufsichtigten Zugriff auf eigene Geräte.

### Stream-Auflösung vs. Monitor-Auflösung am entfernten PC
Im Einstellungsmenü der Sitzungsleiste (`🎚`) findest du zwei getrennte Bereiche:

- **Stream-Auflösung & Bildrate** (`Automatisch`, `Original`, `720p/1080p/4K · 30/60 FPS`, `120 FPS Spiel`): Steuert die Video-Übertragung. Ein Stream skaliert nicht über die echte Auflösung des Host-Monitors hinaus.
- **Entfernter PC · Bildschirm → Monitor-Auflösung:** Ändert bei Bedarf direkt die echte Windows-Desktop-Auflösung am entfernten PC aus den tatsächlich unterstützten Modi. Über **„Original wiederherstellen“** (oder automatisch beim Trennen) springt der PC wieder auf seine ursprüngliche Auflösung zurück.

### Nützliche Tastenkürzel

| Aktion | macOS | Windows / Browser |
| :--- | :--- | :--- |
| **3D-Maus (Pointer-Lock) im Spielmodus** | `Strg` + `Opt` + `G` | `Strg` + `Alt` + `G` |
| **3D-Maus entsperren** | `Esc` | `Esc` |
| **Sitzungsleiste einklappen / anheften** | Pin- / Pfeil-Symbol in der Leiste | Pin- / Pfeil-Symbol in der Leiste |

---

## 🔐 Sicherheit

- **Ende-zu-Ende-Verschlüsselung:** Bild, Ton, Eingaben, Zwischenablage, Chat und Dateien laufen über WebRTC DTLS-SRTP.
- **Ed25519-Geräteidentität V2:** Hosts signieren ihre WebRTC-DTLS-Fingerabdrücke kryptografisch; über öffentliche Gerätekarten (`SchwarzIO-Gerätekarte.json`) lassen sich Geräte fest koppeln (Pinning).
- **Ed25519-signierte Releases:** Jedes Release enthält signierte Manifeste (`macos-arm64.siodesktop`, `windows-x64.siodesktop`, `.sioupdate`) sowie `SHA256SUMS.txt`. Du kannst Downloads jederzeit lokal prüfen:
  ```bash
  shasum -a 256 -c SHA256SUMS.txt
  ```
- **Keine Aufzeichnung:** Weder Bild noch Systemton werden gespeichert; Audio- und Eingabefreigaben sind strikt an die laufende Sitzung gebunden.

---

## 🛠 Häufige Fragen & Tipps

- **Bild ruckelt im WLAN?**  
  Lasse *Stream-Auflösung & Bildrate* auf **Automatisch** oder **1080p · 60 FPS** und *Bitrate & Qualität* auf **Automatisch (Adaptiv)**. Der adaptive Video- und Audio-Puffer gleicht typische WLAN-Laufzeitschwankungen automatisch aus.
- **4K-Preset ausgewählt, Anzeige bleibt auf 1080p?**  
  Der entfernte Monitor steht wahrscheinlich auf `1920 × 1080`. Schalte im Menü unter **Entfernter PC · Bildschirm → Monitor-Auflösung** auf eine höhere verfügbare Auflösung um (sofern vom Monitor/Grafiktreiber unterstützt) oder nutze einen virtuellen 4K-Monitor.
- **Windows-Host soll auch am Sperrbildschirm erreichbar sein?**  
  Installiere den optionalen Windows-Dienst (`Install-Service.ps1`) und aktiviere den **Einfachen Zugriff** mit Gerätepasswort.

---

## 🗺 Ausblick

Geplante nächste Schritte auf dem Weg zu `1.0`:
- Separate PC-Monitor-Auflösung auch direkt im Web-Portal (Browser)
- Erweiterter Linux-Host & AppImage-Builds
- Notarisierte macOS-DMG & signierter Windows-Setup-Installer
- Noch detailliertere Einrichtungs-Doku für Self-Hosting (Docker / Reverse-Proxy / TURN)

---

<div align="center">
  <sub>Made with ❤️ for fast, private self-hosted remote access · <a href="https://github.com/LEECHER1/SchwarzIORemote/releases">Alle Releases ansehen</a></sub>
</div>
