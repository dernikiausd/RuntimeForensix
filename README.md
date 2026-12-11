# RuntimeForensix

**Android Runtime Intelligence** · [Deutsch](#deutsch) · [English](#english) · [Screenshots](#screenshots)

## Deutsch

RuntimeForensix ist eine kostenlose, proprietäre Android-App für Live-Systemmessungen. Sie arbeitet vollständig offline. Für die App wird kein Quellcode veröffentlicht.

- **Einrichtungsassistent in 0.1g.** Sieben Schritte für Sprache, Design und optionale Berechtigungen. Der Assistent lässt sich überspringen und später wieder öffnen.
- **Live-Dashboard.** CPU gesamt und pro Kern, aktuelle Frequenzen, RAM, logischer Swap und physischer ZRAM-Verbrauch. Akku und Thermik zeigen getrennte Messwerte. Beim Dynamic Tile Exchange tauscht eine angetippte Kachel mit der großen Live-Ansicht.
- **App- und Prozessanalyse.** Suche, Ranglisten und Details für zugeordnete Anwendungen und einzelne Prozesse. RSS und bedarfsgesteuert gemessener PSS werden getrennt ausgewiesen.
- **App-Kontrolle.** Eindeutig identifizierte Apps lassen sich nach Bestätigung stoppen oder neu starten. Die persönliche Schutzliste und der Schutz kritischer Funktionen gelten auch im optionalen Expertenmodus. Dieser erweitert die Auswahl um geeignete System- und Hersteller-Apps.
- **Floating Monitor, Aufzeichnungen und Ressourcenwarnungen.** Der schwebende Monitor, begrenzte lokale Langzeitaufzeichnungen und konfigurierbare Warnungen werden bewusst aktiviert. Eine Benachrichtigung bietet Steuerungsmöglichkeiten.
- **Voraussetzungen.** Android 9 (API 28) oder neuer. Erweiterte Messungen und Kontrollaktionen benötigen Shizuku ab Server-API 12 im Shell-Modus (UID 2000) und eine ausdrückliche Freigabe. Grundlegende Akku- und Thermalstatusdaten nutzt RuntimeForensix über öffentliche Android-APIs. Root ist nicht erforderlich. Shizuku wird separat installiert und nach seinem Verfahren gestartet.
- **Zugriffe und Grenzen.** „Über anderen Apps einblenden“ wird für das Overlay benötigt. Android verwendet für bewusst gestartete Hintergrundfunktionen einen Foreground Service. Unter Android 13 und neuer steuert die Benachrichtigungsfreigabe deren Anzeige. Android, Hersteller und Benutzerprofil beeinflussen Datenzugriff, Hintergrundlauf und Overlay-Sichtbarkeit. Die vollständige Geräte- und Langzeitabnahme steht noch aus. [Datenschutz](PRIVACY.md)

### Installation und Updates

Verwende die permanent signierte APK aus den [GitHub Releases](https://github.com/dernikiausd/RuntimeForensix/releases). Der letzte veröffentlichte Build ist SysPulse 0.1f. RuntimeForensix 0.1g wird als kompatibles Update vorbereitet und ist noch nicht veröffentlicht. Android prüft dafür Paket-ID und Signatur. Eine Deinstallation entfernt lokale App-Daten.

## English

RuntimeForensix is a free proprietary Android app for live system monitoring. It works entirely offline. The application's source code is closed.

- **Guided setup in 0.1g.** Seven steps for language, appearance, and optional permissions. Setup can be skipped and reopened later.
- **Live dashboard.** Total and per-core CPU load, current frequencies, RAM, logical swap, and physical ZRAM usage. Battery and thermal readings are shown separately. Dynamic Tile Exchange swaps a tapped tile with the large live panel.
- **App and process analysis.** Search, rankings, and details for attributed apps and individual processes. RSS and on-demand PSS are reported separately.
- **App controls.** Clearly identified apps can be stopped or restarted after confirmation. The personal protection list and safeguards for critical functions apply in the optional expert mode, which includes eligible system and vendor apps.
- **Floating Monitor, recordings, and resource alerts.** The overlay, bounded local long-term recordings, and configurable alerts are opt-in. An ongoing notification offers controls.
- **Requirements.** Android 9 (API 28) or later. Advanced measurements and controls require Shizuku server API 12 or later in shell mode (UID 2000) and explicit authorization. Basic battery and thermal status data use public Android APIs. Root is unnecessary. Shizuku is installed and started separately.
- **Permissions and limits.** The floating monitor requires permission to display over other apps. User-started background features use an Android foreground service. On Android 13 and later, notification permission controls visibility. Android, OEM policies, and the user profile affect data access, background operation, and overlay visibility. Physical-device and long-duration coverage is still limited. [Privacy](PRIVACY.md)

### Installation and updates

Use the permanently signed APK from [GitHub Releases](https://github.com/dernikiausd/RuntimeForensix/releases). The latest published build is SysPulse 0.1f. RuntimeForensix 0.1g is being prepared as a compatible update and is not published yet. Android checks the package ID and signature. Uninstalling clears local app data.

## Screenshots

Alle Aufnahmen zeigen die permanent signierte, noch unveröffentlichte 0.1g (Build 13) auf einem isolierten Android-14-Emulator. Die Dashboard-Vorschau im Assistenten kennzeichnet ihre Beispielwerte. Systemmesswerte stammen aus dem Testgast und seinen virtuellen Geräten. Das Update-Angebot und die übernommenen Einstellungen wurden bei einem direkten Update aufgenommen.

All captures show the permanently signed, unpublished 0.1g (build 13) on an isolated Android 14 emulator. The setup preview labels its example readings. System measurements come from the guest and its virtual hardware. The test temperature sensor and battery and clock values are emulator data. The update offer and preserved preferences were captured during an in-place update.

| Dashboard | Design und Akzent / Theme and accent | Shizuku |
|:---:|:---:|:---:|
| [<img src="screenshots/08-dashboard.png" width="230" alt="Dashboard">](screenshots/08-dashboard.png) | [<img src="screenshots/03-design.png" width="230" alt="Design und Akzent / Theme and accent">](screenshots/03-design.png) | [<img src="screenshots/04-shizuku.png" width="230" alt="Shizuku">](screenshots/04-shizuku.png) |

| Über / About | Abschluss / Summary | Kacheltausch / Dynamic Tile Exchange |
|:---:|:---:|:---:|
| [<img src="screenshots/09-about.png" width="230" alt="Über / About">](screenshots/09-about.png) | [<img src="screenshots/07-summary.png" width="230" alt="Abschluss / Summary">](screenshots/07-summary.png) | [<img src="screenshots/14-tile-exchange.png" width="230" alt="Kacheltausch / Dynamic Tile Exchange">](screenshots/14-tile-exchange.png) |

| Diagnostik / Diagnostics | Floating Monitor | Arbeitsspeicher / Memory |
|:---:|:---:|:---:|
| [<img src="screenshots/12-diagnostics.png" width="230" alt="Diagnostik / Diagnostics">](screenshots/12-diagnostics.png) | [<img src="screenshots/18-overlay.png" width="230" alt="Floating Monitor">](screenshots/18-overlay.png) | [<img src="screenshots/15-memory.png" width="230" alt="Arbeitsspeicher / Memory">](screenshots/15-memory.png) |

[Vollständige Galerie / Full gallery](screenshots/README.md)

[Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Freeware license](LICENSE)

Entwickler / Developer **dernikiausd**
