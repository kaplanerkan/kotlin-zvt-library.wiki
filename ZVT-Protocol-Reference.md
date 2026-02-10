# ZVT Protocol Reference

> [[Turkce|ZVT-Protocol-Reference-TR]] | [[Deutsch|ZVT-Protocol-Reference-DE]] | [[Back to Home|Home]]

## ZVT Command Hex Codes

### ECR -> Terminal Commands

| Command | Hex Code | Description |
|---------|----------|-------------|
| Registration | `06 00` | Register ECR with terminal, set currency and config |
| Authorization | `06 01` | Payment transaction (amount in BCD) |
| Log Off | `06 02` | Graceful disconnect from terminal |
| Abort | `06 B0` | Cancel an ongoing operation (ECR→PT) |
| Repeat Receipt | `06 20` | Re-print last receipt |
| Pre-Authorization | `06 22` | Reserve amount (hotel, car rental) |
| Book Total | `06 24` | Complete a pre-authorization |
| Partial Reversal | `06 25` | Partially reverse a transaction |
| Reversal | `06 30` | Cancel a previous transaction |
| Refund | `06 31` | Refund a transaction |
| End of Day | `06 50` | Close daily batch |
| Diagnosis | `06 70` | Query terminal status |
| Status Enquiry | `05 01` | Check terminal state |

### Terminal -> ECR Responses

| Response | Hex Code | Description |
|----------|----------|-------------|
| ACK | `80 00 00` | Positive acknowledgement |
| NACK | `84 00 00` | Negative acknowledgement (command rejected) |
| Completion | `06 0F` | Transaction finished |
| Status Information | `04 0F` | Transaction result with BMP fields |
| Intermediate Status | `04 FF` | "Insert card", "Enter PIN", etc. |
| Print Line | `06 D1` | Single receipt line |
| Print Text Block | `06 D3` | Block of receipt text |
| Abort | `06 1E` | Transaction aborted by terminal |

> **Note on Abort (06 B0 vs 06 1E):** `06 B0` is the ECR→PT command to cancel an ongoing transaction. `06 1E` is the PT→ECR response sent by the terminal when a transaction is aborted. Using `06 1E` as an ECR→PT command does not work.

## APDU Packet Format

```
[CMD_CLASS(1)] [CMD_INSTR(1)] [LEN(1-3)] [DATA(N)]

Length encoding:
  0x00-0xFE  -> 1 byte length (0-254 bytes data)
  0xFF LL HH -> 3 byte extended length (little-endian, up to 65535 bytes)

Examples:
  06 00 08 ...        -> Registration, 8 bytes data
  06 01 07 ...        -> Authorization, 7 bytes data
  80 00 00            -> ACK (no data)
  04 FF 03 ...        -> Intermediate Status, 3 bytes data
```

### Example: Registration Packet

```
TX: 06 00 08 00 00 00 08 09 78 03 00
     |  |  |  |        |  |     |  |
     |  |  |  +--------+  |     |  +-- Service byte value (0x00)
     |  |  |  Password     |     +-- BMP 0x03 (Service byte tag)
     |  |  |  (000000 BCD) |
     |  |  |               +-- Currency code (0978 = EUR, positional)
     |  |  +-- Length: 8 bytes
     |  +-- Instruction: 0x00
     +-- Class: 0x06 (Registration)
```

### Example: Authorization Packet

```
TX: 06 01 07 04 00 00 00 01 00 19 40
     |  |  |  |  |              |  |
     |  |  |  |  +--------------+  +-- Payment type EC-Cash (0x40)
     |  |  |  |  Amount: 000001 00     BMP 0x19
     |  |  |  |  = 1.00 EUR (BCD)
     |  |  |  +-- BMP 0x04 (Amount tag)
     |  |  +-- Length: 7 bytes
     +--+-- Command: 06 01 (Authorization)
```

## Result Codes (BMP 0x27)

| Code | Constant | Description |
|------|----------|-------------|
| `00` | `RC_SUCCESS` | Successful |
| `64` | `RC_CARD_NOT_READABLE` | Card not readable (LRC/parity error) |
| `65` | `RC_CARD_DATA_NOT_PRESENT` | Card data not present |
| `66` | `RC_PROCESSING_ERROR` | Processing error |
| `6C` | `RC_ABORT_VIA_TIMEOUT` | Abort via timeout or abort key |
| `6F` | `RC_WRONG_CURRENCY` | Wrong currency |
| `78` | `RC_CARD_EXPIRED` | Card expired |
| `7D` | `RC_COMMUNICATION_ERROR` | Communication error |
| `9A` | `RC_ZVT_PROTOCOL_ERROR` | ZVT protocol error |
| `A0` | `RC_RECEIVER_NOT_READY` | Receiver not ready |
| `B4` | `RC_ALREADY_REVERSED` | Already reversed |
| `B5` | `RC_REVERSAL_NOT_POSSIBLE` | Reversal not possible |
| `C2` | `RC_DIAGNOSIS_REQUIRED` | Diagnosis required |
| `C3` | `RC_MAX_AMOUNT_EXCEEDED` | Maximum amount exceeded |
| `FF` | `RC_SYSTEM_ERROR` | System error |

> Full list: 50+ result codes defined in `ZvtConstants.kt`

## Intermediate Status Codes (04 FF)

| Code | Message |
|------|---------|
| `00` | Waiting for amount confirmation |
| `01` | Please watch PIN-pad |
| `04` | Waiting for FEP response |
| `0A` | Insert card |
| `0B` | Please remove card |
| `0E` | Please wait |
| `15` | Incorrect PIN |
| `18` | PIN try limit exceeded |
| `1C` | Approved, please take goods |
| `1D` | Declined |

## BMP Fields Parsed

| BMP | Name | Format |
|-----|------|--------|
| `04` | Amount | 6 byte BCD |
| `06` | TLV Container | BER-TLV length |
| `0B` | Trace Number | 3 byte BCD |
| `0C` | Time (HHMMSS) | 3 byte BCD |
| `0D` | Date (MMDD) | 2 byte BCD |
| `0E` | Expiry Date (YYMM) | 2 byte BCD |
| `17` | Card Sequence Number | 2 byte BCD |
| `19` | Payment Type | 1 byte |
| `22` | PAN/EF_ID | LLVAR BCD |
| `27` | Result Code | 1 byte |
| `29` | Terminal ID | 4 byte BCD |
| `2A` | VU Number | 15 byte ASCII |
| `37` | Original Trace | 3 byte BCD |
| `3B` | AID | 8 byte fixed |
| `3C` | Additional Data/TLV | LLLVAR |
| `49` | Currency Code | 2 byte BCD |
| `87` | Receipt Number | 2 byte BCD |
| `88` | Turnover Number | 3 byte BCD |
| `8A` | Card Type | 1 byte |
| `8B` | Card Name | LLVAR ASCII |
| `8C` | Card Type ID Network | 1 byte |
| `A0` | Result Code AS | 1 byte |
| `BA` | AID Parameter | 5 byte fixed |

## Card Type IDs (BMP 0x8A)

Based on ZVT Spec v13.13, Chapter 12: "List of ZVT-card-type IDs".

| ID (dec) | Hex | Card Type |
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
| 255 | `0xFF` | See TLV tag 41 (ID >= 256) |

> Full list: 280+ card types defined in ZVT Spec Chapter 12. IDs >= 256 use TLV tag 41 instead of BMP 0x8A.
