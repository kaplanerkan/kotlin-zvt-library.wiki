# Transaktionstypen

> [[English|Transaction-Types]] | [[Turkce|Transaction-Types-TR]] | [[Startseite|Home-DE]]

## Alle Transaktionstypen auf einen Blick

| Button | Befehl | Was er tut | Erfordert |
|--------|--------|-----------|-----------|
| **Zahlung** | `06 01` | Belastet die Kundenkarte | Betrag + Karte |
| **Gutschrift** | `06 31` | Neue unabhaengige Erstattung — Geld geht zurueck an den Kunden | Betrag + Karte |
| **Storno** | `06 30` | Storniert eine vorherige Zahlung (als waere sie nie passiert) | Belegnr. + Karte |
| **Vorautorisierung** | `06 22` | Blockiert (reserviert) einen Betrag auf der Karte ohne Abbuchung | Betrag + Karte |
| **Buchung** | `06 24` | Schliesst eine Vorautorisierung durch Abbuchung des Betrags ab | Belegnr. + Trace + AID |
| **Vorautorisierung-Storno** | `06 25` | Storniert eine Vorautorisierung vollstaendig, gibt den blockierten Betrag frei | Belegnr. |
| **Abbruch** | `06 B0` | Bricht die laufende Operation ab | - |

## Detaillierte Beschreibungen

**Zahlung (06 01):** Standard-Kartenzahlung. Kunde legt die Karte vor, der Betrag wird sofort abgebucht. Gibt Belegnummer, Verfolgungsnummer und Kartendaten zurueck.

**Gutschrift (06 31) - Refund:** Eine voellig neue, unabhaengige Transaktion, die Geld auf die Kundenkarte zuruecksendet. Referenziert keine vorherige Transaktion. Kann Tage oder Wochen spaeter durchgefuehrt werden. Bearbeitungsgebuehren fallen an.

**Storno (06 30) - Reversal:** Storniert eine bestehende Zahlung anhand der Belegnummer. Die Originaltransaktion wird auf dem Host geloescht. Muss am selben Tag (vor dem Tagesabschluss) erfolgen. Keine Bearbeitungsgebuehren.

**Vorautorisierung (06 22) - Pre-Auth:** Blockiert einen Betrag auf der Karte, ohne ihn tatsaechlich abzubuchen. Wird fuer Hotels, Autovermietungen, Restaurants verwendet. Gibt eine Belegnummer zurueck, die fuer die Buchung benoetigt wird.

**Buchung (06 24) - Book Total:** Schliesst eine Vorautorisierung ab, indem der endgueltige Betrag abgebucht wird. Der abgebuchte Betrag kann kleiner oder gleich dem reservierten Betrag sein. Aus der Pre-Auth-Antwort werden **Belegnummer** (BMP 0x87), **Trace-Nummer** (BMP 0x0B) und **AID** (BMP 0x3B) benoetigt. Es wird kein Passwort gesendet. Die Karte muss erneut vorgelegt werden.

**APDU-Format:** `06 24 xx  87(Belegnr.) [04(Betrag)] 0B(Trace) 3B(AID)`

**Vorautorisierung-Storno (06 25) - Pre-Auth Reversal:** Storniert eine Vorautorisierung vollstaendig, der gesamte blockierte Betrag wird auf die Kundenkarte freigegeben. Es wird kein Passwort gesendet. Die **Belegnummer** der Vorautorisierung ist erforderlich. Der Betrag ist optional. Die Karte muss erneut vorgelegt werden. Hinweis: Die echte "Teilstorno" ist Befehl `06 23`.

**APDU-Format:** `06 25 xx  87(Belegnr.) [04(Betrag)]`

**Abbruch (06 B0) - Abort:** Bricht die aktuell laufende Operation am Terminal ab.

---

## Storno (Reversal) vs Gutschrift (Refund)

**Storno / Reversal (06 30):**
- **Storniert** eine bestehende Zahlung (als waere sie nie passiert)
- Referenziert die Originaltransaktion ueber die Belegnummer
- Muss in der Regel **am selben Tag** erfolgen (vor dem Tagesabschluss)
- Kunde muss die Karte ggf. erneut vorlegen (terminalabhaengig)
- Die Originaltransaktion wird auf dem Host **geloescht/storniert**
- In der Regel **keine Bearbeitungsgebuehr**
- Beispiel: Falscher Betrag an der Kasse eingegeben, sofort korrigieren

**Gutschrift / Refund (06 31):**
- Eine voellig **neue und unabhaengige** Transaktion
- Referenziert die Originaltransaktion **nicht**
- Kann **Tage oder Wochen spaeter** durchgefuehrt werden (keine Frist)
- Kunde **muss** die Karte vorlegen
- Erstellt einen **separaten Datensatz** auf dem Host
- Bearbeitungsgebuehr **wird berechnet** (es ist eine neue Transaktion)
- Beispiel: Kunde gibt Ware zurueck, Geld zurueckerstatten

**Zusammenfassung:**

| | Storno (Reversal) | Gutschrift (Refund) |
|---|---|---|
| Transaktionstyp | Storniert Original | Neue unabhaengige Transaktion |
| Zeitlimit | Gleicher Tag (vor Tagesabschluss) | Kein Limit |
| Belegnummer | Erforderlich | Nicht erforderlich |
| Bearbeitungsgebuehr | Keine | Ja |
| Karte | Terminalabhaengig | Muss vorgelegt werden |
| Host-Datensatz | Original wird geloescht | Separater Datensatz |

Kurz gesagt: Storno = "diese Transaktion hat nie stattgefunden", Gutschrift = "eine neue Rueckerstattung durchfuehren".

---

## Vorautorisierung-Ablauf (Pre-Authorization)

Die Vorautorisierung dient dazu, einen Betrag auf der Kundenkarte zu **reservieren (blockieren)**, ohne ihn tatsaechlich abzubuchen.

**Anwendungsfaelle:**
- **Hotel:** Beim Check-in 500 EUR blockieren, beim Check-out den tatsaechlichen Betrag abbuchen
- **Autovermietung:** 1000 EUR als Kaution reservieren, nach Rueckgabe den realen Betrag abbuchen
- **Restaurant:** Rechnungsbetrag blockieren, spaeter mit Trinkgeld den Endbetrag abbuchen

**Ablauf:**

```
1. Pre-Auth (06 22)       -> Betrag auf Karte blockieren -> Belegnummer wird zurueckgegeben
   Kunde nutzt die Dienstleistung...
2. Book Total (06 24)     -> Tatsaechlichen Betrag abbuchen (Belegnummer erforderlich)
   ODER
   Partial Reversal (06 25) -> Teil des blockierten Betrags freigeben
```

**Schritt 1: Vorautorisierung (06 22)**
- Sendet Betrag und Waehrung an das Terminal
- Kunde muss die Karte vorlegen
- Der Betrag wird **blockiert**, aber **nicht abgebucht**
- Es wird eine **Belegnummer** zurueckgegeben

**Schritt 2a: Buchung (Book Total, 06 24)**
- Drei Werte aus der Pre-Auth-Antwort sind erforderlich:
  - **Belegnummer** (BMP 0x87)
  - **Trace-Nummer** (BMP 0x0B)
  - **AID** (BMP 0x3B)
- Es wird **kein Passwort** gesendet
- Der abgebuchte Betrag kann **kleiner oder gleich** dem blockierten Betrag sein
- Die Karte muss erneut vorgelegt werden

**Schritt 2b: Vorautorisierung-Storno (06 25)**
- Storniert die Vorautorisierung vollstaendig
- **Belegnummer** ist erforderlich
- Es wird **kein Passwort** gesendet
- Die Karte muss erneut vorgelegt werden

**Zusammenfassung:**

| Befehl | Hex | Zweck | Erfordert |
|--------|-----|-------|-----------|
| Vorautorisierung | `06 22` | Betrag auf Karte blockieren | Betrag + Karte |
| Buchung (Book Total) | `06 24` | Blockierten Betrag abbuchen | Belegnummer + Trace + AID (+ optionaler Betrag) |
| Vorautorisierung-Storno | `06 25` | Vorautorisierung stornieren | Belegnummer (+ optionaler Betrag) |

---

## Terminal-Operationen

### Detail-Popups

Alle Terminal-Operationen zeigen Ergebnisse in einem **Vollbild-Detail-Popup**:

| Operation | Popup zeigt |
|-----------|------------|
| **Diagnose** | Status, Verbindungszustand, Terminal-ID, Fehlerdetails |
| **Statusabfrage** | Verbindungszustand, Terminal-ID, Statusnachricht |
| **Tagesabschluss** | Status, Gesamtbetrag, Nachricht + automatisch abgerufener letzter Beleg |
| **Belegwiederholung** | Vollstaendige Transaktionsdetails |
| **Abmeldung** | Erfolg/Fehler-Status |

### Tagesabschluss + Automatische Belegwiederholung

Nach erfolgreichem Tagesabschluss loest die App **automatisch eine Belegwiederholung** aus. Beide Ergebnisse werden in einem einzigen Popup kombiniert.

---

## Testergebnisse (CCV A920, Februar 2025)

| # | Operation | Befehl | Test | Ergebnis |
|---|-----------|--------|------|----------|
| 1 | Zahlung | `06 01` | 0,10 EUR, girocard | Erfolgreich |
| 2 | Gutschrift | `06 31` | 0,10 EUR, Debit Mastercard | Erfolgreich |
| 3 | Storno | `06 30` | Stornierung per Belegnummer | Erfolgreich |
| 4 | Vorautorisierung | `06 22` | 0,30 EUR, Debit Mastercard | Erfolgreich |
| 5 | Buchung | `06 24` | Buchung mit Trace + AID | Erfolgreich |
| 6 | Vorautorisierung-Storno | `06 25` | Stornierung per Belegnummer | Erfolgreich |
| 7 | Abbruch | `06 B0` | Laufende Operation abbrechen | Erfolgreich |
| 8 | Diagnose | `06 70` | Terminal-Host-Konnektivitaetspruefung | Erfolgreich |
| 9 | Statusabfrage | `05 01` | Terminalstatus-Abfrage | Erfolgreich |
| 10 | Tagesabschluss | `06 50` | Tagesabschluss (0,60 EUR gesamt) | Erfolgreich |
| 11 | Belegwiederholung | `06 20` | Letzte Belegkopie | Erfolgreich |
| 12 | Abmeldung | `06 02` | Ordnungsgemaesse Trennung | Erfolgreich |
