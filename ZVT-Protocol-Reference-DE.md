# ZVT-Protokollreferenz

> [[English|ZVT-Protocol-Reference]] | [[Turkce|ZVT-Protocol-Reference-TR]] | [[Startseite|Home-DE]]

## ZVT-Befehls-Hex-Codes

### ECR -> Terminal Befehle

| Befehl | Hex-Code | Beschreibung |
|--------|----------|--------------|
| Registrierung | `06 00` | ECR am Terminal registrieren, Waehrung und Konfiguration setzen |
| Autorisierung | `06 01` | Zahlungstransaktion (Betrag in BCD) |
| Abmeldung (Log Off) | `06 02` | Ordnungsgemaesse Trennung vom Terminal |
| Abbruch (Abort) | `06 B0` | Laufende Operation abbrechen (ECR→PT) |
| Belegwiederholung | `06 20` | Letzten Beleg erneut drucken |
| Vorautorisierung | `06 22` | Betrag reservieren (Hotel, Mietwagen) |
| Buchung (Book Total) | `06 24` | Vorautorisierung abschliessen |
| Teilstorno | `06 25` | Transaktion teilweise stornieren |
| Stornierung (Reversal) | `06 30` | Vorherige Transaktion stornieren |
| Erstattung (Refund) | `06 31` | Erstattung durchfuehren |
| Tagesabschluss | `06 50` | Tagesabschluss durchfuehren |
| Diagnose | `06 70` | Terminalstatus abfragen |
| Statusabfrage | `05 01` | Terminalzustand pruefen |

### Terminal -> ECR Antworten

| Antwort | Hex-Code | Beschreibung |
|---------|----------|--------------|
| ACK | `80 00 00` | Positive Bestaetigung |
| NACK | `84 00 00` | Negative Bestaetigung (Befehl abgelehnt) |
| Abschluss (Completion) | `06 0F` | Transaktion abgeschlossen |
| Statusinformation | `04 0F` | Transaktionsergebnis mit BMP-Feldern |
| Zwischenstatus | `04 FF` | "Karte einfuehren", "PIN eingeben" usw. |
| Druckzeile (Print Line) | `06 D1` | Einzelne Belegzeile |
| Textblock (Print Text) | `06 D3` | Beleg-Textblock |
| Abbruch (Abort) | `06 1E` | Transaktion vom Terminal abgebrochen |

> **Hinweis zu Abort (06 B0 vs 06 1E):** `06 B0` ist der ECR→PT-Befehl zum Abbrechen. `06 1E` ist die PT→ECR-Antwort. `06 1E` als ECR→PT-Befehl funktioniert nicht.

## APDU-Paketformat

```
[CMD_CLASS(1)] [CMD_INSTR(1)] [LEN(1-3)] [DATA(N)]

Laengenkodierung:
  0x00-0xFE  -> 1 Byte Laenge (0-254 Bytes Daten)
  0xFF LL HH -> 3 Byte erweiterte Laenge (Little-Endian, bis 65535 Bytes)

Beispiele:
  06 00 08 ...        -> Registrierung, 8 Bytes Daten
  06 01 07 ...        -> Autorisierung, 7 Bytes Daten
  80 00 00            -> ACK (keine Daten)
  04 FF 03 ...        -> Zwischenstatus, 3 Bytes Daten
```

### Beispiel: Registrierungspaket

```
TX: 06 00 08 00 00 00 08 09 78 03 00
     |  |  |  |        |  |     |  |
     |  |  |  +--------+  |     |  +-- Service-Byte-Wert (0x00)
     |  |  |  Passwort     |     +-- BMP 0x03 (Service-Byte-Tag)
     |  |  |  (000000 BCD) |
     |  |  |               +-- Waehrungscode (0978 = EUR, positionell)
     |  |  +-- Laenge: 8 Bytes
     |  +-- Instruktion: 0x00
     +-- Klasse: 0x06 (Registrierung)
```

### Beispiel: Autorisierungspaket

```
TX: 06 01 07 04 00 00 00 01 00 19 40
     |  |  |  |  |              |  |
     |  |  |  |  +--------------+  +-- Zahlungsart EC-Cash (0x40)
     |  |  |  |  Betrag: 000001 00     BMP 0x19
     |  |  |  |  = 1,00 EUR (BCD)
     |  |  |  +-- BMP 0x04 (Betrag-Tag)
     |  |  +-- Laenge: 7 Bytes
     +--+-- Befehl: 06 01 (Autorisierung)
```

## Ergebniscodes (BMP 0x27)

| Code | Konstante | Beschreibung |
|------|-----------|--------------|
| `00` | `RC_SUCCESS` | Erfolgreich |
| `64` | `RC_CARD_NOT_READABLE` | Karte nicht lesbar (LRC/Paritaetsfehler) |
| `65` | `RC_CARD_DATA_NOT_PRESENT` | Kartendaten nicht vorhanden |
| `66` | `RC_PROCESSING_ERROR` | Verarbeitungsfehler |
| `6C` | `RC_ABORT_VIA_TIMEOUT` | Abbruch ueber Timeout oder Abbruchtaste |
| `6F` | `RC_WRONG_CURRENCY` | Falsche Waehrung |
| `78` | `RC_CARD_EXPIRED` | Karte abgelaufen |
| `7D` | `RC_COMMUNICATION_ERROR` | Kommunikationsfehler |
| `9A` | `RC_ZVT_PROTOCOL_ERROR` | ZVT-Protokollfehler |
| `A0` | `RC_RECEIVER_NOT_READY` | Empfaenger nicht bereit |
| `B4` | `RC_ALREADY_REVERSED` | Bereits storniert |
| `B5` | `RC_REVERSAL_NOT_POSSIBLE` | Stornierung nicht moeglich |
| `C2` | `RC_DIAGNOSIS_REQUIRED` | Diagnose erforderlich |
| `C3` | `RC_MAX_AMOUNT_EXCEEDED` | Maximalbetrag ueberschritten |
| `FF` | `RC_SYSTEM_ERROR` | Systemfehler |

> Vollstaendige Liste: 50+ Ergebniscodes in `ZvtConstants.kt`

## Zwischenstatuscodes (04 FF)

| Code | Nachricht |
|------|-----------|
| `00` | Warten auf Betragsbestaetigung |
| `01` | Bitte PIN-Pad beobachten |
| `04` | Warten auf FEP-Antwort |
| `0A` | Karte einfuehren |
| `0B` | Bitte Karte entfernen |
| `0E` | Bitte warten |
| `15` | Falsche PIN |
| `18` | PIN-Versuchslimit ueberschritten |
| `1C` | Genehmigt, bitte Ware entnehmen |
| `1D` | Abgelehnt |

## Geparste BMP-Felder

| BMP | Name | Format |
|-----|------|--------|
| `04` | Betrag | 6 Byte BCD |
| `06` | TLV-Container | BER-TLV-Laenge |
| `0B` | Verfolgungsnummer | 3 Byte BCD |
| `0C` | Uhrzeit (HHMMSS) | 3 Byte BCD |
| `0D` | Datum (MMTT) | 2 Byte BCD |
| `0E` | Ablaufdatum (JJMM) | 2 Byte BCD |
| `17` | Kartenfolgenummer | 2 Byte BCD |
| `19` | Zahlungsart | 1 Byte |
| `22` | PAN/EF_ID | LLVAR BCD |
| `27` | Ergebniscode | 1 Byte |
| `29` | Terminal-ID | 4 Byte BCD |
| `2A` | VU-Nummer | 15 Byte ASCII |
| `37` | Originalverfolgung | 3 Byte BCD |
| `3B` | AID | 8 Byte fest |
| `3C` | Zusatzdaten/TLV | LLLVAR |
| `49` | Waehrungscode | 2 Byte BCD |
| `87` | Belegnummer | 2 Byte BCD |
| `88` | Umsatznummer | 3 Byte BCD |
| `8A` | Kartentyp | 1 Byte |
| `8B` | Kartenname | LLVAR ASCII |
| `8C` | Kartentyp-Netzwerk-ID | 1 Byte |
| `A0` | Ergebniscode AS | 1 Byte |
| `BA` | AID-Parameter | 5 Byte fest |

## Kartentyp-IDs (BMP 0x8A)

Basierend auf ZVT-Spezifikation v13.13, Kapitel 12.

| ID (dez) | Hex | Kartentyp |
|----------|-----|-----------|
| 5 | `0x05` | girocard |
| 6 | `0x06` | Mastercard |
| 8 | `0x08` | American Express |
| 10 | `0x0A` | Visa |
| 11 | `0x0B` | Visa Electron |
| 12 | `0x0C` | Diners |
| 13 | `0x0D` | V PAY |
| 14 | `0x0E` | JCB |
| 30 | `0x1E` | Geldkarte |
| 46 | `0x2E` | Maestro |
| 87 | `0x57` | Bancontact |
| 97 | `0x61` | Alipay |
| 198 | `0xC6` | CUP (China UnionPay) |
| 232 | `0xE8` | Discover |
| 255 | `0xFF` | Siehe TLV-Tag 41 (ID >= 256) |

> 280+ Kartentypen in ZVT-Spezifikation Kapitel 12.
