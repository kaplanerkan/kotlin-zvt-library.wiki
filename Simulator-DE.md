# Terminal-Simulator

> [[English|Simulator]] | [[Turkce|Simulator-TR]] | [[Startseite|Home-DE]]

Eine reine Kotlin/JVM-Anwendung, die ein ZVT-Zahlungsterminal simuliert. Verhaelt sich exakt wie ein echtes CCV A920-Terminal — gleiches Binaerprotokoll, gleiche APDU-Struktur, gleiche BMP-Felder, gleicher ACK/Intermediate/Completion-Ablauf.

Entwickeln und testen Sie Ihren ZVT-ECR-Client **ohne echte Hardware**.

<img src="https://raw.githubusercontent.com/kaplanerkan/kotlin-zvt-library/main/screenshots/09_simulator_mode.png" width="300"/>

## Schnellstart

```bash
# Erstellen
./gradlew.bat :panda-zvt-simulator:build

# Ausfuehren (Standard: ZVT Port 20007, HTTP API Port 8080)
./gradlew.bat :panda-zvt-simulator:run

# Mit benutzerdefinierten Ports
./gradlew.bat :panda-zvt-simulator:run --args="--zvt-port 20007 --api-port 8080 --terminal-id 29001234"
```

## Verbindung von Android

Die Demo-App hat einen **Simulator-Modus**-Schalter. Bei Aktivierung startet der Ktor-Simulator-Server **direkt auf dem Android-Geraet** (TCP:20007 + HTTP:8080).

| Modus | Simulator-IP | HTTP API | Beschreibung |
|-------|-------------|----------|-------------|
| **Eingebettet (Toggle AN)** | Eigene IP des Geraets | `http://<geraet_ip>:8080` | Simulator laeuft auf dem Android-Geraet |
| **Eigenstaendig (PC)** | LAN-IP des PCs | `http://<pc_ip>:8080` | Simulator laeuft als JVM auf dem PC |

## Unterstuetzte Befehle

| Befehl | Hex | Handler | Antwortmuster |
|--------|-----|---------|---------------|
| Registrierung | `06 00` | RegistrationHandler | ACK -> StatusInfo(TID, Waehrung) -> Completion |
| Autorisierung | `06 01` | AuthorizationHandler | ACK -> 3x Intermediate -> StatusInfo(volle Txn) -> Completion |
| Abmeldung | `06 02` | LogOffHandler | Nur ACK |
| Belegwiederholung | `06 20` | RepeatReceiptHandler | ACK -> StatusInfo(letzte Txn) -> Completion |
| Vorautorisierung | `06 22` | PreAuthHandler | ACK -> 3x Intermediate -> StatusInfo(volle Txn) -> Completion |
| Buchung | `06 24` | BookTotalHandler | ACK -> StatusInfo -> Completion |
| Vorautorisierung-Storno | `06 25` | PreAuthReversalHandler | ACK -> StatusInfo -> Completion |
| Stornierung | `06 30` | ReversalHandler | ACK -> StatusInfo -> Completion |
| Erstattung | `06 31` | RefundHandler | ACK -> 3x Intermediate -> StatusInfo(volle Txn) -> Completion |
| Tagesabschluss | `06 50` | EndOfDayHandler | ACK -> Intermediate -> PrintLines -> StatusInfo -> Completion |
| Diagnose | `06 70` | DiagnosisHandler | ACK -> StatusInfo(TID) -> Completion |
| Statusabfrage | `05 01` | StatusEnquiryHandler | ACK -> StatusInfo(TID) -> Completion |
| Abbruch | `06 B0` | AbortHandler | ACK -> Completion |

## Standard-Simulationskarte

| Feld | Wert |
|------|------|
| PAN | `6763890000001230` (maskiert: `6763 89** **** 1230`) |
| Kartentyp | `6` (Mastercard) |
| Kartenname | `Mastercard` |
| Ablaufdatum | `12/2028` |
| Folgenr. | `1` |
| AID | `A000000004101001` |

Alle Kartendaten koennen zur Laufzeit ueber die REST-API geaendert werden.

## REST-API

Basis-URL: `http://localhost:8080`

### Verwaltungs-Endpunkte

| Methode | Pfad | Beschreibung |
|---------|------|-------------|
| `GET` | `/api/status` | Simulator-Status |
| `GET` | `/api/config` | Aktuelle Konfiguration |
| `PUT` | `/api/config` | Vollstaendige Konfiguration aktualisieren |
| `PUT` | `/api/error` | Fehlersimulation konfigurieren |
| `PUT` | `/api/card` | Simulierte Kartendaten aktualisieren |
| `PUT` | `/api/delays` | Antwortverzoegerungen konfigurieren |
| `GET` | `/api/transactions` | Alle Transaktionen auflisten |
| `GET` | `/api/transactions/last` | Letzte Transaktion |
| `DELETE` | `/api/transactions` | Alle Transaktionen loeschen |
| `POST` | `/api/reset` | Vollstaendiger Reset |

### Operations-Endpunkte

| Methode | Pfad | Body | Beschreibung |
|---------|------|------|-------------|
| `POST` | `/api/operations/payment` | `{"amount": 12.50}` | Zahlung |
| `POST` | `/api/operations/refund` | `{"amount": 12.50}` | Erstattung |
| `POST` | `/api/operations/reversal` | `{"receiptNo": 1}` | Storno |
| `POST` | `/api/operations/pre-auth` | `{"amount": 50.00}` | Vorautorisierung |
| `POST` | `/api/operations/book-total` | `{"amount": 50.00, "receiptNo": 1}` | Buchung |
| `POST` | `/api/operations/pre-auth-reversal` | `{"receiptNo": 1}` | Vorautorisierung-Storno |
| `POST` | `/api/operations/end-of-day` | _(leer)_ | Tagesabschluss |
| `POST` | `/api/operations/diagnosis` | _(leer)_ | Diagnose |
| `POST` | `/api/operations/status-enquiry` | _(leer)_ | Statusabfrage |
| `POST` | `/api/operations/repeat-receipt` | _(leer)_ | Beleg wiederholen |
| `POST` | `/api/operations/registration` | _(leer)_ | Registrierung |
| `POST` | `/api/operations/log-off` | _(leer)_ | Abmelden |
| `POST` | `/api/operations/abort` | _(leer)_ | Abbruch |

### Curl-Beispiele

> Bei eingebettetem Modus `localhost` durch Geraete-IP ersetzen.

```bash
# Zahlung
curl -X POST http://localhost:8080/api/operations/payment \
  -H "Content-Type: application/json" -d '{"amount": 25.50}'

# Erstattung
curl -X POST http://localhost:8080/api/operations/refund \
  -H "Content-Type: application/json" -d '{"amount": 5.00}'

# Storno
curl -X POST http://localhost:8080/api/operations/reversal \
  -H "Content-Type: application/json" -d '{"receiptNo": 1}'

# Vorautorisierung
curl -X POST http://localhost:8080/api/operations/pre-auth \
  -H "Content-Type: application/json" -d '{"amount": 100.00}'

# Buchung
curl -X POST http://localhost:8080/api/operations/book-total \
  -H "Content-Type: application/json" -d '{"amount": 85.00, "receiptNo": 1}'

# Tagesabschluss
curl -X POST http://localhost:8080/api/operations/end-of-day

# Diagnose
curl -X POST http://localhost:8080/api/operations/diagnosis

# Fehlersimulation aktivieren
curl -X PUT http://localhost:8080/api/error \
  -H "Content-Type: application/json" -d '{"enabled": true, "errorCode": 104}'

# Kartendaten auf Visa aendern
curl -X PUT http://localhost:8080/api/card \
  -H "Content-Type: application/json" \
  -d '{"pan": "4111111111111111", "cardType": 10, "cardName": "Visa"}'

# Simulator zuruecksetzen
curl -X POST http://localhost:8080/api/reset
```

## Konfiguration

### Verzoegerungen

| Einstellung | Standard | Beschreibung |
|-------------|----------|-------------|
| `ackDelayMs` | `50` | Verzoegerung vor ACK-Senden |
| `intermediateDelayMs` | `500` | Verzoegerung zwischen Zwischenstatusmeldungen |
| `processingDelayMs` | `800` | Kartverarbeitungs-Simulationsverzoegerung |
| `printLineDelayMs` | `50` | Verzoegerung zwischen Druckzeilenmeldungen |
| `betweenResponsesMs` | `100` | Verzoegerung zwischen Antwortpaketen |
| `ackTimeoutMs` | `5000` | Timeout fuer ECR-ACK-Warten |

### Fehlersimulation

| Einstellung | Standard | Beschreibung |
|-------------|----------|-------------|
| `enabled` | `false` | Zufaellige Fehlerantworten aktivieren |
| `errorPercentage` | `0` | Prozentsatz fehlschlagender Transaktionen (0-100) |
| `forcedErrorCode` | `null` | Bestimmten ZVT-Fehlercode erzwingen |

Gaengige Fehlercodes zum Testen: `0x6C` (Timeout), `0x64` (Karte nicht lesbar), `0x78` (Karte abgelaufen), `0xC2` (Diagnose erforderlich).

## Technologie-Stack

| Komponente | Technologie |
|------------|-----------|
| Sprache | Kotlin 2.3.10 (JVM) |
| TCP-Server | Ktor Network (`ktor-network`) |
| HTTP-Server | Ktor Server (CIO-Engine) |
| Serialisierung | kotlinx.serialization JSON |
| Logging | SLF4J + Logback |
| Nebenlaeufigkeit | Kotlin Coroutines |
| JVM-Ziel | Java 17 |
