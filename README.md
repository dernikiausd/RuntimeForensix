# RuntimeForensix

**Android Runtime Intelligence** · [Deutsch](#deutsch) · [English](#english) · [Screenshots](#screenshots)

## Deutsch

RuntimeForensix ist eine kostenlose, proprietäre Android-App für Live-Systemmessungen. Sie arbeitet vollständig offline. Für die App wird kein Quellcode veröffentlicht.

- **Einrichtungsassistent.** Sieben Schritte für Sprache, Design und optionale Berechtigungen. Der Assistent lässt sich überspringen und später wieder öffnen.
- **Live-Dashboard.** CPU gesamt und pro Kern, aktuelle Frequenzen, RAM, logischer Swap und physischer ZRAM-Verbrauch. Akku und Thermik zeigen getrennte Messwerte. Im Dynamic Focus Dashboard bleiben RAM, Swap/ZRAM, Akku und Thermik am selben Platz. Tippen öffnet die Live-Ansicht oben. Ein zweites Tippen oder × bringt die CPU zurück.
- **App- und Prozessanalyse.** Suche, Ranglisten und Details für zugeordnete Anwendungen und einzelne Prozesse. RSS und bedarfsgesteuert gemessener PSS werden getrennt ausgewiesen.
- **App-Kontrolle.** Eindeutig identifizierte Apps lassen sich nach Bestätigung stoppen oder neu starten. Die persönliche Schutzliste und der Schutz kritischer Funktionen gelten auch im optionalen Expertenmodus. Dieser erweitert die Auswahl um geeignete System- und Hersteller-Apps.
- **Floating Monitor, Aufzeichnungen und Ressourcenwarnungen.** Der schwebende Monitor, begrenzte lokale Langzeitaufzeichnungen und konfigurierbare Warnungen werden bewusst aktiviert. Eine Benachrichtigung bietet Steuerungsmöglichkeiten.
- **Voraussetzungen.** Android 9 (API 28) oder neuer. Erweiterte Messungen und Kontrollaktionen benötigen Shizuku ab Server-API 12 im Shell-Modus (UID 2000) und eine ausdrückliche Freigabe. Grundlegende Akku- und Thermalstatusdaten nutzt RuntimeForensix über öffentliche Android-APIs. Root ist nicht erforderlich. Shizuku wird separat installiert und nach seinem Verfahren gestartet.
- **Zugriffe und Grenzen.** „Über anderen Apps einblenden“ wird für das Overlay benötigt. Android verwendet für bewusst gestartete Hintergrundfunktionen einen Foreground Service. Unter Android 13 und neuer steuert die Benachrichtigungsfreigabe deren Anzeige. Android, Hersteller und Benutzerprofil beeinflussen Datenzugriff, Hintergrundlauf und Overlay-Sichtbarkeit. Die vollständige Geräte- und Langzeitabnahme steht noch aus. [Datenschutz](PRIVACY.md)

### Installation und Updates

Verwende die permanent signierte APK aus den [GitHub Releases](https://github.com/dernikiausd/RuntimeForensix/releases). RuntimeForensix 0.1i kann die dauerhaft signierte Version 0.1h direkt aktualisieren. Android prüft dafür Paket-ID und Signatur. Eine Deinstallation entfernt lokale App-Daten.

## English

RuntimeForensix is a free proprietary Android app for live system monitoring. It works entirely offline. The application's source code is closed.

- **Guided setup.** Seven steps for language, appearance, and optional permissions. Setup can be skipped and reopened later.
- **Live dashboard.** Total and per-core CPU load, current frequencies, RAM, logical swap, and physical ZRAM usage. Battery and thermal readings are shown separately. Dynamic Focus Dashboard keeps RAM, swap/ZRAM, battery, and thermals in fixed positions. Tap a tile to focus its live view. Tap it again or select × to return to CPU.
- **App and process analysis.** Search, rankings, and details for attributed apps and individual processes. RSS and on-demand PSS are reported separately.
- **App controls.** Clearly identified apps can be stopped or restarted after confirmation. The personal protection list and safeguards for critical functions apply in the optional expert mode, which includes eligible system and vendor apps.
- **Floating Monitor, recordings, and resource alerts.** The overlay, bounded local long-term recordings, and configurable alerts are opt-in. An ongoing notification offers controls.
- **Requirements.** Android 9 (API 28) or later. Advanced measurements and controls require Shizuku server API 12 or later in shell mode (UID 2000) and explicit authorization. Basic battery and thermal status data use public Android APIs. Root is unnecessary. Shizuku is installed and started separately.
- **Permissions and limits.** The floating monitor requires permission to display over other apps. User-started background features use an Android foreground service. On Android 13 and later, notification permission controls visibility. Android, OEM policies, and the user profile affect data access, background operation, and overlay visibility. Physical-device and long-duration coverage is still limited. [Privacy](PRIVACY.md)

### Installation and updates

Use the permanently signed APK from [GitHub Releases](https://github.com/dernikiausd/RuntimeForensix/releases). RuntimeForensix 0.1i can update the permanently signed 0.1h in place. Android checks the package ID and signature. Uninstalling clears local app data.

## GitHub

Unter „Über RuntimeForensix“ führen Links zur Projektseite, zu den Downloads und zum Issue-Tracker. Android öffnet den externen Browser erst beim Antippen.

About RuntimeForensix links to the project, downloads, and issue tracker. Android opens the external browser when you tap a link.

[<img src="screenshots/02-github-de-petrol-turquoise.png" alt="GitHub unter Über RuntimeForensix / About RuntimeForensix" width="230">](screenshots/02-github-de-petrol-turquoise.png)

## Screenshots

Aufnahmen aus der signierten Version 0.1h (Build 14) auf einem Android-14-Emulator. Messwerte stammen aus der virtuellen Testumgebung.

Captured on the signed 0.1h (build 14) in an Android 14 emulator. Live readings come from the virtual test device.

| CPU · Petrol Dark · Türkis / Turquoise | RAM · Petrol Dark · Türkis / Turquoise | Swap / ZRAM · Gelb / Yellow |
| :---: | :---: | :---: |
| [<img src="screenshots/01-cpu.png" alt="CPU · Petrol Dark · Türkis / Turquoise" width="230">](screenshots/01-cpu.png) | [<img src="screenshots/02-ram.png" alt="RAM · Petrol Dark · Türkis / Turquoise" width="230">](screenshots/02-ram.png) | [<img src="screenshots/03-swap.png" alt="Swap / ZRAM · Gelb / Yellow" width="230">](screenshots/03-swap.png) |

| Akku / Battery · Blau / Blue | Thermik / Thermals · Rot / Red | AMOLED · Grasgrün / Grass green |
| :---: | :---: | :---: |
| [<img src="screenshots/04-battery.png" alt="Akku / Battery · Blau / Blue" width="230">](screenshots/04-battery.png) | [<img src="screenshots/05-thermal.png" alt="Thermik / Thermals · Rot / Red" width="230">](screenshots/05-thermal.png) | [<img src="screenshots/06-amoled.png" alt="AMOLED · Grasgrün / Grass green" width="230">](screenshots/06-amoled.png) |

| Entwicklerkontakt / Developer contact | Tablet | 200 % Systemschrift / System font |
| :---: | :---: | :---: |
| [<img src="screenshots/07-contact.png" alt="Entwicklerkontakt / Developer contact" width="230">](screenshots/07-contact.png) | [<img src="screenshots/08-tablet.png" alt="Tablet" width="230">](screenshots/08-tablet.png) | [<img src="screenshots/09-large-font.png" alt="200 % Systemschrift / System font" width="230">](screenshots/09-large-font.png) |

| CPU-Frequenzen / CPU frequencies | Kennzahlenkacheln bei 200 % / Tiles at 200 % |
| :---: | :---: |
| [<img src="screenshots/10-cpu-frequencies.png" alt="CPU-Frequenzen / CPU frequencies" width="230">](screenshots/10-cpu-frequencies.png) | [<img src="screenshots/11-large-font-tiles.png" alt="Kennzahlenkacheln bei 200 % / Tiles at 200 %" width="230">](screenshots/11-large-font-tiles.png) |

### Weitere Funktionen / More features

Aufnahmen aus 0.1g (Build 13). Diese Funktionen sind weiterhin verfügbar.

Captures from 0.1g (build 13). These features are still available.

| Willkommen / Welcome | Diagnostik / Diagnostics | Floating Monitor |
| :---: | :---: | :---: |
| [<img src="screenshots/01-welcome.png" alt="Willkommen / Welcome" width="230">](screenshots/01-welcome.png) | [<img src="screenshots/12-diagnostics.png" alt="Diagnostik / Diagnostics" width="230">](screenshots/12-diagnostics.png) | [<img src="screenshots/18-overlay.png" alt="Floating Monitor" width="230">](screenshots/18-overlay.png) |

[Vollständige Galerie / Full gallery](screenshots/README.md)

[Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Datenschutz / Privacy](PRIVACY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Freeware license](LICENSE)

Entwickler und Support / Developer and support **dernikiausd** · [dernikiausd.dev@web.de](mailto:dernikiausd.dev@web.de)
