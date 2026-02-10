# Transaction Types

> [[Turkce|Transaction-Types-TR]] | [[Deutsch|Transaction-Types-DE]] | [[Back to Home|Home]]

## All Transaction Types at a Glance

| Button | Command | What it does | Requires |
|--------|---------|-------------|----------|
| **Payment** | `06 01` | Charges the customer's card | Amount + Card |
| **Refund** | `06 31` | New independent refund transaction — money goes back to customer | Amount + Card |
| **Reversal** | `06 30` | Cancels a previous payment (as if it never happened) | Receipt number + Card |
| **Pre-Auth** | `06 22` | Blocks (reserves) an amount on the card without charging | Amount + Card |
| **Book Total** | `06 24` | Completes a Pre-Auth by charging the actual amount | Receipt number + Trace + AID |
| **Pre-Auth Reversal** | `06 25` | Fully cancels a Pre-Auth, releasing the blocked amount | Receipt number |
| **Abort** | `06 B0` | Cancels the currently running operation | - |

## Detailed Descriptions

**Payment (06 01):** Standard card payment. Customer presents card, amount is charged immediately. Returns receipt number, trace number, and card data.

**Refund (06 31) - Gutschrift:** A completely new, independent transaction that sends money back to the customer's card. Does not reference any previous transaction. Can be done days or weeks later. Processing fees apply.

**Reversal (06 30) - Storno:** Cancels an existing payment using its receipt number. The original transaction is deleted on the host. Must be done on the same day (before end-of-day settlement). No processing fees.

**Pre-Auth (06 22) - Vorautorisierung:** Blocks an amount on the card without actually charging it. Used for hotels, car rentals, restaurants. Returns a receipt number needed for Book Total.

**Book Total (06 24) - Buchung:** Completes a Pre-Auth by charging the final amount. The charged amount can be less than or equal to the reserved amount — the difference is automatically released. Requires the **receipt number**, **trace number** (BMP 0x0B), and **AID** (BMP 0x3B) from the original Pre-Auth response. The spec mandates trace and AID for reservation booking. Does **not** send a password (unlike Payment/Refund). Customer must present the card again.

**APDU format:** `06 24 xx  87(receipt-no) [04(amount)] 0B(trace) 3B(AID)`

**Pre-Auth Reversal (06 25) - Vorautorisierung Storno:** Fully cancels a pre-authorization, releasing the entire blocked amount back to the customer. Does **not** send a password. Requires the **receipt number** from the Pre-Auth. Amount is optional. Customer must present the card again. Note: The real "Partial Reversal" (reducing a reserved amount) is command `06 23`, which is a different command.

**APDU format:** `06 25 xx  87(receipt-no) [04(amount)]`

**Abort (06 B0) - Abbruch:** Cancels the currently running operation on the terminal (e.g., if the customer changes their mind while the card is being read).

---

## Reversal (Storno) vs Refund (Gutschrift)

These two operations are often confused. Here is the key difference:

**Storno / Reversal (06 30):**
- **Cancels** an existing payment (as if it never happened)
- References the original transaction via receipt number
- Must generally be done **on the same day** (before end-of-day settlement)
- Customer may need to present the card again (terminal dependent)
- The original transaction is **deleted/cancelled** on the host
- Usually **no processing fee** is charged
- Example: Wrong amount entered at the register, correct it immediately

**Gutschrift / Refund (06 31):**
- A completely **new and independent** transaction
- Does **not** reference the original transaction
- Can be done **days or weeks later** (no time limit)
- Customer **must** present the card
- Creates a **separate record** on the host
- Processing fee **is charged** (it is a new transaction)
- Example: Customer returns a product, give the money back

**Summary:**

| | Reversal (Storno) | Refund (Gutschrift) |
|---|---|---|
| Transaction type | Cancels original | New independent transaction |
| Time limit | Same day (before end-of-day) | No limit |
| Receipt number | Required | Not required |
| Processing fee | None | Yes |
| Card | Terminal dependent | Must be presented |
| Host record | Original is deleted | Separate record created |

In short: Reversal = "this transaction never happened", Refund = "make a new refund payment".

---

## Pre-Authorization Flow (Vorautorisierung)

Pre-Authorization is used to **reserve (block) an amount** on a customer's card without actually charging it. The actual charge happens later with Book Total, or the reservation can be partially or fully released.

**Use cases:**
- **Hotel:** Block 500 EUR at check-in, charge the actual amount at check-out
- **Car rental:** Reserve 1000 EUR as deposit, charge the real cost after return
- **Restaurant:** Block the bill amount, charge with tip included later

**Flow:**

```
1. Pre-Auth (06 22)       -> Block amount on card -> receipt number returned
   Customer uses the service...
2. Book Total (06 24)     -> Charge actual amount (receipt number required)
   OR
   Partial Reversal (06 25) -> Release part of the blocked amount
```

**Step 1: Pre-Authorization (06 22)**
- Sends the amount and currency to the terminal
- Customer presents the card (insert/tap)
- The amount is **blocked** on the customer's account but **not charged**
- Returns a **receipt number** — this is required for the next step

**Step 2a: Book Total (06 24)**
- Completes the pre-authorization by charging the actual amount
- Requires three values from the Pre-Auth response:
  - **Receipt number** (BMP 0x87) — identifies the original pre-authorization
  - **Trace number** (BMP 0x0B) — must be sent for reservation booking (spec requirement)
  - **AID** (BMP 0x3B) — must be sent for reservation booking (spec requirement)
- Does **not** send a password (unlike Payment/Refund/Reversal)
- The charged amount can be **less than or equal to** the blocked amount (amount is optional — if omitted, full pre-auth is booked)
- Customer must present the card again
- Example: Pre-Auth 100 EUR, Book Total 85 EUR (remaining 15 EUR is released)

**Step 2b: Pre-Auth Reversal (06 25)**
- Fully cancels the pre-authorization, releasing the entire blocked amount
- Requires the **receipt number** (BMP 0x87) from the Pre-Auth
- Does **not** send a password (same as Book Total)
- Amount is optional (if omitted, full pre-auth is reversed)
- Customer must present the card again
- Example: Pre-Auth 100 EUR, Pre-Auth Reversal → 100 EUR released

**Summary:**

| Command | Hex | Purpose | Requires |
|---------|-----|---------|----------|
| Pre-Authorization | `06 22` | Block amount on card | Amount + Card |
| Book Total | `06 24` | Charge blocked amount | Receipt number + Trace + AID (+ optional Amount) |
| Pre-Auth Reversal | `06 25` | Cancel pre-auth, release blocked amount | Receipt number (+ optional Amount) |

---

## Terminal Operations

### Terminal Operations (Detail Popups)

All terminal operations show their results in a **full-screen detail popup**:

| Operation | Popup Shows |
|-----------|------------|
| **Diagnosis** | Status, connection state, Terminal ID, error details |
| **Status Enquiry** | Connection state, Terminal ID, status message |
| **End of Day** | Status, total amount, message + auto-fetched last receipt |
| **Repeat Receipt** | Full transaction details: amount, trace, receipt, card data, date/time, receipt lines |
| **Log Off** | Success/failure status |

### End of Day + Auto Repeat Receipt

When End of Day completes successfully, the app **automatically triggers Repeat Receipt** to fetch the last transaction receipt. Both results are combined in a single popup showing:
- End of Day status and total amount (from BMP 0x04)
- Detailed receipt lines from the terminal (via Repeat Receipt)

---

## Test Results (CCV A920, February 2025)

All 7 operations have been tested on a real CCV A920 terminal with Debit Mastercard and girocard:

| # | Operation | Command | Test | Result |
|---|-----------|---------|------|--------|
| 1 | Payment | `06 01` | 0.10 EUR, girocard | Successful |
| 2 | Refund | `06 31` | 0.10 EUR, Debit Mastercard | Successful |
| 3 | Reversal | `06 30` | Cancel payment by receipt number | Successful |
| 4 | Pre-Auth | `06 22` | 0.30 EUR, Debit Mastercard | Successful |
| 5 | Book Total | `06 24` | Book pre-auth with trace + AID | Successful |
| 6 | Pre-Auth Reversal | `06 25` | Cancel pre-auth by receipt number | Successful |
| 7 | Abort | `06 B0` | Cancel running operation | Successful |
| 8 | Diagnosis | `06 70` | Terminal host connectivity check | Successful |
| 9 | Status Enquiry | `05 01` | Terminal state query | Successful |
| 10 | End of Day | `06 50` | Daily batch close (0.60 EUR total) | Successful |
| 11 | Repeat Receipt | `06 20` | Last receipt copy (full detail) | Successful |
| 12 | Log Off | `06 02` | Graceful disconnect | Successful |
