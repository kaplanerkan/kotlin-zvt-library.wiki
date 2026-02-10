# ZVT-Client-Bibliothek fuer Android (Kotlin)

> [[English|Home]] | [[Turkce|Home-TR]]

Willkommen im **ZVT-Client-Bibliothek** Wiki! Diese Bibliothek implementiert das ZVT-Protokoll (v13.13) fuer die Kommunikation zwischen einer Elektronischen Registrierkasse (ECR) und Zahlungsterminals (PT) ueber TCP/IP.

## Schnellzugriff

| Seite | Beschreibung |
|-------|-------------|
| [[ZVT-Protokollreferenz|ZVT-Protocol-Reference-DE]] | APDU-Format, Hex-Codes, BMP-Felder, Ergebniscodes, Zwischenstatuscodes, Kartentyp-IDs |
| [[Transaktionstypen|Transaction-Types-DE]] | Alle 7 Zahlungsoperationen, Storno vs Gutschrift, Vorautorisierung-Ablauf, Testergebnisse |
| [[Simulator-DE]] | Terminal-Simulator REST-API, Curl-Beispiele, Konfiguration, Architektur |

## Was ist ZVT?

ZVT (Zahlungsverkehrstechnik) ist das deutsche Standardprotokoll fuer die Kommunikation zwischen Kassensystemen und Zahlungsterminals. Es wird in Deutschland, Oesterreich und der Schweiz haeufig fuer die Kartenzahlungsabwicklung eingesetzt.

- **Spezifikation**: ZVT-Protokollspezifikation v13.13 (PA00P015_13.13_final)
- **Transport**: TCP/IP, Standardport **20007**
- **Kodierung**: Binaere APDU (Anwendungsprotokolldateneinheit)
- **Ressourcen**: [terminalhersteller.de](https://www.terminalhersteller.de/downloads.aspx)

## Funktionen

- **Volles ZVT-Protokoll v13.13** - 14 Befehlstypen, 50+ Fehlercodes, 25+ Zwischenstatuscodes
- **Coroutine-basiert** - Alle I/O als Suspend-Funktionen, kein Main-Thread-Blocking
- **Broken-Pipe-Erkennung** - Automatische Trennung bei IOException, Buttons sofort deaktiviert
- **Verbindungsstatus-Schutz** - Buttons deaktiviert bis Terminal REGISTERED ist
- **Jetpack Compose UI** - Material 3, Tuerkis-Theme, operationsgefaerbte Buttons, Bottom-Navigation
- **Mehrsprachig** - Englisch, Tuerkisch, Deutsch (zur Laufzeit umschaltbar)
- **BCD / TLV Helfer** - Vollstaendige Kodierung/Dekodierung fuer Protokolldatenstrukturen
- **Thread-sicher** - Synchronisiertes Senden, IO-Dispatcher fuer alle Socket-Operationen
- **Datei-Logging** - 30-Tage rollierende Logdateien mit vollstaendigem Protokoll-Trace (TX/RX Hex)
- **Koin DI** - Singleton-Client-Lebenszyklus, ViewModel-Injektion

## Demo-App

Die Demo-Anwendung (`app/`) ist ein voll funktionsfaehiger ZVT-Client mit Jetpack Compose Material-3-UI.

### Was Sie tun koennen

| Bildschirm | Operationen |
|------------|------------|
| **Verbindung** | Verbinden mit Terminal ueber IP:Port, Auto-Registrierung, Trennen |
| **Zahlung** | Zahlung, Erstattung, Stornierung, Abbruch |
| **Vorautorisierung** | Vorautorisierung, Buchung (Book Total), Teilstorno |
| **Terminal** | Diagnose, Statusabfrage, Tagesabschluss, Belegwiederholung, Abmeldung |
| **Journal** | Transaktionsverlauf mit Filtern nach Operationstyp |
| **Log** | Live-Protokoll-Viewer mit Zeitstempeln und Schwerestufen |

### UI-Funktionen

- Operationsgefaerbte Buttons (Tuerkis fuer Zahlungen, Cyan fuer Abfragen, Amber fuer Stornos, Rot fuer Abbruch/Trennen)
- Alle Buttons deaktiviert bis Terminal verbunden und registriert ist
- Echtzeit-Zwischenstatus-Anzeige ("Karte einfuehren", "PIN eingeben" usw.)
- Transaktionsergebnis-Karte mit Kartendaten, Trace-/Belegnummern, Datum/Uhrzeit
- Belegdruck-Unterstuetzung (Druckzeilen vom Terminal)
- Verbindungsstatus-Anzeige (roter/gruener Punkt)
- Sprachumschalter (EN/TR/DE) in der Toolbar
- Registrierungskonfigurationsdialog zur Anpassung des ConfigBytes
- Simulator-Modus fuer Entwicklung ohne echte Hardware

### Registrierungskonfiguration

Der Registrierungskonfigurationsdialog (Zahnrad-Symbol) ermoeglicht die Anpassung des **configByte** bei der Registrierung (06 00):

| Checkbox | Bit | Hex | Beschreibung |
|----------|-----|-----|--------------|
| Receipt Payment | 1 | `0x02` | ECR druckt Zahlungsbelege (sonst druckt das Terminal) |
| Receipt Admin | 2 | `0x04` | ECR druckt Verwaltungs-/Abschlussbelege |
| Intermediate Status | 3 | `0x08` | Terminal sendet Zwischenstatusmeldungen |
| Allow Payment | 4 | `0x10` | ECR steuert die Zahlungsfunktion |
| Allow Admin | 5 | `0x20` | ECR steuert Verwaltungsfunktionen |
| TLV Support | - | - | BMP 06 TLV-Container mit erlaubten Befehlen senden |

**Standard:** `0x08` (nur Intermediate Status aktiviert).

## Protokollablauf

```
ECR -> PT:  Befehl-APDU (z.B. 06 01 fuer Autorisierung)
PT  -> ECR: Bestaetigung (80 00 00)
PT  -> ECR: Zwischenstatus (04 FF) [wiederholt] - "Karte einfuehren", "PIN eingeben"...
ECR -> PT:  Bestaetigung (80 00 00) [fuer jeden]
PT  -> ECR: Statusinformation (04 0F) - Transaktionsergebnis mit BMP-Feldern
ECR -> PT:  Bestaetigung (80 00 00)
PT  -> ECR: Druckzeile (06 D1) [wiederholt] - Belegzeilen
ECR -> PT:  Bestaetigung (80 00 00) [fuer jede]
PT  -> ECR: Abschluss (06 0F) oder Abbruch (06 1E)
ECR -> PT:  Bestaetigung (80 00 00)
```

## Speicher- und Ressourcensicherheit

Die Bibliothek und App enthalten Schutzmassnahmen gegen Speicher- und Ressourcenlecks:

| Komponente | Schutz |
|------------|--------|
| **ZvtClient** | `@Volatile` Callback-Feld fuer thread-sichere Zugriffe |
| **ZvtClient** | `Collections.synchronizedList()` fuer Belegzeilen (gleichzeitiger Zugriff aus IO-Coroutinen) |
| **ZvtClient** | Socket-Bereinigung bei Verbindungsfehlern (verhindert Dateideskriptor-Lecks) |
| **ZvtClient** | Vollstaendige Bereinigung bei `disconnect()` / `destroy()` |
| **ZvtClient** | `handleConnectionLost()` speichert Callback lokal vor Bereinigung |
| **FileLoggingTree** | `shutdown()`-Methode fuer Executor-Bereinigung |

## Fehlerbehebung / Protokolldateien

Die Anwendung schreibt automatisch Protokolldateien auf den Geraetespeicher. Protokolle werden **30 Tage** aufbewahrt.

**Speicherort:**
```
Android/data/com.panda_erkan.zvtclientdemo/files/Download/logs/zvt_JJJJ-MM-TT.log
```

**Format:**
```
2026-02-10 14:30:15.123 D/ZVT: ECR -> PT | TX Registration (06 00) | 11 bytes | 06-00-08-00-00-00-08-09-78-03-00
```

Wenn ein Problem auftritt, fuegen Sie bitte die Protokolldatei bei der Fehlermeldung bei.
