# ZVT Client Library for Android (Kotlin)

> [[Turkce|Home-TR]] | [[Deutsch|Home-DE]]

Welcome to the **ZVT Client Library** Wiki! This library implements the ZVT Protocol (v13.13) for communication between an Electronic Cash Register (ECR) and Payment Terminals (PT) over TCP/IP.

## Quick Links

| Page | Description |
|------|-------------|
| [[ZVT Protocol Reference]] | APDU format, hex codes, BMP fields, result codes, intermediate status codes, card type IDs |
| [[Transaction Types]] | All 7 payment operations, Reversal vs Refund, Pre-Auth flow, test results |
| [[Simulator]] | Terminal simulator REST API, curl examples, configuration, architecture |

## What is ZVT?

ZVT (Zahlungsverkehrstechnik) is the German standard protocol for communication between point-of-sale systems and payment terminals. It is widely used in Germany, Austria, and Switzerland for card payment processing.

- **Spec**: ZVT Protocol Specification v13.13 (PA00P015_13.13_final)
- **Transport**: TCP/IP, default port **20007**
- **Encoding**: Binary APDU (Application Protocol Data Unit)
- **Resources**: [terminalhersteller.de](https://www.terminalhersteller.de/downloads.aspx)

## Features

- **Full ZVT Protocol v13.13** - 14 command types, 50+ error codes, 25+ intermediate statuses
- **Coroutine-based** - All I/O as suspend functions, no main-thread blocking
- **Broken Pipe detection** - Auto-disconnect on IOException, UI buttons disabled immediately
- **Connection state guard** - Buttons disabled until terminal is REGISTERED
- **Jetpack Compose UI** - Material 3, turquoise theme, operation-colored buttons, bottom navigation
- **Multi-language** - English, Turkish, German (runtime switchable)
- **BCD / TLV helpers** - Complete encoding/decoding for protocol data structures
- **Thread-safe** - Synchronized send, IO dispatcher for all socket operations
- **File logging** - 30-day rolling log files with full protocol trace (TX/RX hex)
- **Koin DI** - Singleton client lifecycle, ViewModel injection

## Demo App

The demo application (`app/`) is a fully functional ZVT client with Jetpack Compose Material 3 UI.

### What You Can Do

| Screen | Operations |
|--------|-----------|
| **Connection** | Connect to terminal via IP:Port, auto-register, disconnect |
| **Payment** | Payment, Refund, Reversal, Abort |
| **Pre-Auth** | Pre-Authorization, Book Total (close pre-auth), Partial Reversal |
| **Terminal** | Diagnosis, Status Enquiry, End of Day, Repeat Receipt, Log Off |
| **Journals** | Transaction history with filters by operation type |
| **Log** | Live protocol log viewer with timestamps and severity levels |

### UI Features

- Operation-colored buttons (teal for payments, cyan for queries, amber for reversals, red for abort/disconnect)
- All buttons disabled until terminal is connected and registered
- Real-time intermediate status display ("Insert card", "Enter PIN", etc.)
- Transaction result card with card data, trace/receipt numbers, date/time
- Receipt printing support (print lines from terminal)
- Connection state indicator (red/green dot)
- Language switcher (EN/TR/DE) in toolbar
- Registration Config dialog for configByte customization
- Simulator Mode toggle for development without real hardware

### Registration Config Dialog

The Registration Config dialog (gear icon on connection screen) allows customizing the **configByte** sent during Registration (06 00). Each checkbox maps to a bit in the config byte:

| Checkbox | Bit | Hex | Description |
|----------|-----|-----|-------------|
| Receipt Payment | 1 | `0x02` | ECR prints payment receipts (otherwise terminal prints) |
| Receipt Admin | 2 | `0x04` | ECR prints admin/settlement receipts |
| Intermediate Status | 3 | `0x08` | Terminal sends status messages ("Insert card", "Enter PIN") |
| Allow Payment | 4 | `0x10` | ECR controls payment function |
| Allow Admin | 5 | `0x20` | ECR controls admin functions |
| TLV Support | - | - | Include BMP 06 TLV container with permitted commands (separate flag) |

**Default:** `0x08` (only Intermediate Status enabled).

## Protocol Flow

```
ECR -> PT:  Command APDU (e.g. 06 01 for Authorization)
PT  -> ECR: ACK (80 00 00)
PT  -> ECR: Intermediate Status (04 FF) [repeated] - "Insert card", "Enter PIN"...
ECR -> PT:  ACK (80 00 00) [for each]
PT  -> ECR: Status Information (04 0F) - Transaction result with BMP fields
ECR -> PT:  ACK (80 00 00)
PT  -> ECR: Print Line (06 D1) [repeated] - Receipt lines
ECR -> PT:  ACK (80 00 00) [for each]
PT  -> ECR: Completion (06 0F) or Abort (06 1E)
ECR -> PT:  ACK (80 00 00)
```

## Memory & Resource Safety

The library and app include defensive measures against memory leaks and resource leaks:

| Component | Protection |
|-----------|-----------|
| **ZvtClient** | `@Volatile` callback field for thread-safe access |
| **ZvtClient** | `Collections.synchronizedList()` for receipt lines (concurrent access from IO coroutines) |
| **ZvtClient** | Socket cleanup on connection error paths (prevents file descriptor leaks) |
| **ZvtClient** | Full cleanup on `disconnect()` / `destroy()`: callback, receipt lines, intermediate status |
| **ZvtClient** | `handleConnectionLost()` saves callback locally before cleanup to prevent use-after-clear |
| **FileLoggingTree** | `shutdown()` method for executor cleanup |

## Troubleshooting / Log Files

The application automatically writes log files to the device storage. Logs are kept for **30 days** and old files are automatically deleted.

**Log file location:**
```
Android/data/com.panda_erkan.zvtclientdemo/files/Download/logs/zvt_YYYY-MM-DD.log
```

**Log format:**
```
2026-02-10 14:30:15.123 D/ZVT: ECR -> PT | TX Registration (06 00) | 11 bytes | 06-00-08-00-00-00-08-09-78-03-00
2026-02-10 14:30:15.456 D/ZVT: PT -> ECR | RX ACK (80 00) | 3 bytes | 80-00-00
```

If you encounter a problem, please attach the relevant log file when reporting an issue.
