# SysPulse 0.1f

**Android Runtime Intelligence** · [Deutsch](#deutsch) · [English](#english) · [Screenshots](#screenshots)

## Deutsch

SysPulse ist eine kostenlose, proprietäre Android-App für Live-Systemmessungen. Sie arbeitet vollständig offline. Für die App wird kein Quellcode veröffentlicht.

- **Live-Dashboard.** CPU gesamt und pro Kern, aktuelle Frequenzen, RAM, logischer Swap und physischer ZRAM-Verbrauch. Akku und Thermik zeigen getrennte Messwerte. Beim Dynamic Tile Exchange tauscht eine angetippte Kachel mit der großen Live-Ansicht.
- **App- und Prozessanalyse.** Suche, Ranglisten und Details für zugeordnete Anwendungen und einzelne Prozesse. RSS und bedarfsgesteuert gemessener PSS werden getrennt ausgewiesen.
- **App-Kontrolle.** Eindeutig identifizierte Apps lassen sich nach Bestätigung stoppen oder neu starten. Die persönliche Schutzliste und der Schutz kritischer Funktionen gelten auch im optionalen Expertenmodus. Dieser erweitert die Auswahl um geeignete System- und Hersteller-Apps.
- **Floating Monitor, Aufzeichnungen und Ressourcenwarnungen.** Der schwebende Monitor, begrenzte lokale Langzeitaufzeichnungen und konfigurierbare Warnungen werden bewusst aktiviert. Eine Benachrichtigung bietet Steuerungsmöglichkeiten.
- **Voraussetzungen.** Android 9 (API 28) oder neuer. Erweiterte Messungen und Kontrollaktionen benötigen Shizuku ab Server-API 12 im Shell-Modus (UID 2000) und eine ausdrückliche Freigabe. Grundlegende Akku- und Thermalstatusdaten nutzt SysPulse über öffentliche Android-APIs. Root ist nicht erforderlich. Shizuku wird separat installiert und nach seinem Verfahren gestartet.
- **Zugriffe und Grenzen.** „Über anderen Apps einblenden“ wird für das Overlay benötigt. Android verwendet für bewusst gestartete Hintergrundfunktionen einen Foreground Service. Unter Android 13 und neuer steuert die Benachrichtigungsfreigabe deren Anzeige. Android, Hersteller und Benutzerprofil beeinflussen Datenzugriff, Hintergrundlauf und Overlay-Sichtbarkeit. Die vollständige Geräte- und Langzeitabnahme steht noch aus. [Datenschutz](PRIVACY.md)

### Installation und Updates

Verwende die permanent signierte APK aus den [GitHub Releases](https://github.com/dernikiausd/SysPulse/releases). Die permanent signierte 0.1e kann direkt auf 0.1f aktualisiert werden. Android prüft dafür Paket-ID und Signatur. Eine Deinstallation entfernt lokale App-Daten.

## English

SysPulse is a free proprietary Android app for live system monitoring. It works entirely offline. The application's source code is closed.

- **Live dashboard.** Total and per-core CPU load, current frequencies, RAM, logical swap, and physical ZRAM usage. Battery and thermal readings are shown separately. Dynamic Tile Exchange swaps a tapped tile with the large live panel.
- **App and process analysis.** Search, rankings, and details for attributed apps and individual processes. RSS and on-demand PSS are reported separately.
- **App controls.** Clearly identified apps can be stopped or restarted after confirmation. The personal protection list and safeguards for critical functions apply in the optional expert mode, which includes eligible system and vendor apps.
- **Floating Monitor, recordings, and resource alerts.** The overlay, bounded local long-term recordings, and configurable alerts are opt-in. An ongoing notification offers controls.
- **Requirements.** Android 9 (API 28) or later. Advanced measurements and controls require Shizuku server API 12 or later in shell mode (UID 2000) and explicit authorization. Basic battery and thermal status data use public Android APIs. Root is unnecessary. Shizuku is installed and started separately.
- **Permissions and limits.** The floating monitor requires permission to display over other apps. User-started background features use an Android foreground service. On Android 13 and later, notification permission controls visibility. Android, OEM policies, and the user profile affect data access, background operation, and overlay visibility. Physical-device and long-duration coverage is still limited. [Privacy](PRIVACY.md)

### Installation and updates

Use the permanently signed APK from [GitHub Releases](https://github.com/dernikiausd/SysPulse/releases). The permanently signed 0.1e can be updated directly to 0.1f. Android checks the package ID and signature. Uninstalling clears local app data.

## Screenshots

Aufnahmen aus einem isolierten Android-Emulator. Screenshots from an isolated Android emulator. [Aufnahmebedingungen / Capture notes](screenshots/README.md)

| Dashboard · DE | About SysPulse · EN | Floating Monitor · EN |
|:---:|:---:|:---:|
| [<img src="screenshots/dashboard-de.png" width="230" alt="Live-Dashboard Deutsch">](screenshots/dashboard-de.png) | [<img src="screenshots/about-en.png" width="230" alt="About SysPulse English">](screenshots/about-en.png) | [<img src="screenshots/floating-monitor-en.png" width="230" alt="Floating monitor over the QA app">](screenshots/floating-monitor-en.png) |

[Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Freeware license](LICENSE)

Entwickler / Developer **dernikiausd**
