# Terminal Simulatoru

> [[English|Simulator]] | [[Deutsch|Simulator-DE]] | [[Ana Sayfa|Home-TR]]

Gercek bir ZVT odeme terminalini simule eden saf Kotlin/JVM uygulamasi. Gercek bir CCV A920 terminali ile ayni davranir — ayni ikili protokol, ayni APDU yapisi, ayni BMP alanlari, ayni ACK/Intermediate/Completion akisi.

**Gercek donanim olmadan** ZVT ECR istemcinizi gelistirin ve test edin.

<img src="https://raw.githubusercontent.com/kaplanerkan/kotlin-zvt-library/main/screenshots/09_simulator_mode.png" width="300"/>

## Hizli Baslangic

```bash
# Derleme
./gradlew.bat :panda-zvt-simulator:build

# Calistirma (varsayilan: ZVT port 20007, HTTP API port 8080)
./gradlew.bat :panda-zvt-simulator:run

# Ozel portlarla calistirma
./gradlew.bat :panda-zvt-simulator:run --args="--zvt-port 20007 --api-port 8080 --terminal-id 29001234"
```

## Android'den Baglanti

Demo uygulamada **Simulator Modu** acma/kapama dugmesi vardir. Acildiginda Ktor simulator sunucusu **Android cihazin uzerinde** baslar (TCP:20007 + HTTP:8080).

| Mod | Simulator IP | HTTP API | Aciklama |
|-----|-------------|----------|----------|
| **Gomulu (toggle ON)** | Cihazin kendi IP'si | `http://<cihaz_ip>:8080` | Simulator cihazda calisir |
| **Bagimsiz (PC)** | PC'nin LAN IP'si | `http://<pc_ip>:8080` | Simulator PC'de JVM olarak calisir |

## Desteklenen Komutlar

| Komut | Hex | Handler | Yanit Deseni |
|-------|-----|---------|-------------|
| Kayit | `06 00` | RegistrationHandler | ACK -> StatusInfo(TID, para birimi) -> Completion |
| Yetkilendirme | `06 01` | AuthorizationHandler | ACK -> 3x Intermediate -> StatusInfo(tam txn) -> Completion |
| Oturum Kapatma | `06 02` | LogOffHandler | Yalnizca ACK |
| Fis Tekrarlama | `06 20` | RepeatReceiptHandler | ACK -> StatusInfo(son txn) -> Completion |
| On Yetki | `06 22` | PreAuthHandler | ACK -> 3x Intermediate -> StatusInfo(tam txn) -> Completion |
| Book Total | `06 24` | BookTotalHandler | ACK -> StatusInfo -> Completion |
| On Yetki Iptali | `06 25` | PreAuthReversalHandler | ACK -> StatusInfo -> Completion |
| Storno | `06 30` | ReversalHandler | ACK -> StatusInfo -> Completion |
| Iade | `06 31` | RefundHandler | ACK -> 3x Intermediate -> StatusInfo(tam txn) -> Completion |
| Gun Sonu | `06 50` | EndOfDayHandler | ACK -> Intermediate -> PrintLines -> StatusInfo -> Completion |
| Tanilama | `06 70` | DiagnosisHandler | ACK -> StatusInfo(TID) -> Completion |
| Durum Sorgulama | `05 01` | StatusEnquiryHandler | ACK -> StatusInfo(TID) -> Completion |
| Islem Durdur | `06 B0` | AbortHandler | ACK -> Completion |

## Varsayilan Simule Kart

| Alan | Deger |
|------|-------|
| PAN | `6763890000001230` (maskelenmis: `6763 89** **** 1230`) |
| Kart Tipi | `6` (Mastercard) |
| Kart Adi | `Mastercard` |
| Son Kullanma | `12/2028` |
| Sira No | `1` |
| AID | `A000000004101001` |

Tum kart verileri REST API ile calisma zamaninda degistirilebilir.

## REST API

Temel URL: `http://localhost:8080`

### Yonetim Endpoint'leri

| Metod | Yol | Aciklama |
|-------|-----|----------|
| `GET` | `/api/status` | Simulator durumu |
| `GET` | `/api/config` | Guncel yapilandirma |
| `PUT` | `/api/config` | Tam yapilandirmayi guncelle |
| `PUT` | `/api/error` | Hata simulasyonu yapilandir |
| `PUT` | `/api/card` | Simule kart verisini guncelle |
| `PUT` | `/api/delays` | Yanit gecikmelerini yapilandir |
| `GET` | `/api/transactions` | Tum islemleri listele |
| `GET` | `/api/transactions/last` | Son islem |
| `DELETE` | `/api/transactions` | Tum islemleri temizle |
| `POST` | `/api/reset` | Tam sifirlama |

### Islem Endpoint'leri

| Metod | Yol | Govde | Aciklama |
|-------|-----|-------|----------|
| `POST` | `/api/operations/payment` | `{"amount": 12.50}` | Odeme |
| `POST` | `/api/operations/refund` | `{"amount": 12.50}` | Iade |
| `POST` | `/api/operations/reversal` | `{"receiptNo": 1}` | Storno |
| `POST` | `/api/operations/pre-auth` | `{"amount": 50.00}` | On Yetki |
| `POST` | `/api/operations/book-total` | `{"amount": 50.00, "receiptNo": 1}` | On Yetki Kapat |
| `POST` | `/api/operations/pre-auth-reversal` | `{"receiptNo": 1}` | On Yetki Iptal |
| `POST` | `/api/operations/end-of-day` | _(bos)_ | Gun Sonu |
| `POST` | `/api/operations/diagnosis` | _(bos)_ | Tanilama |
| `POST` | `/api/operations/status-enquiry` | _(bos)_ | Durum Sorgu |
| `POST` | `/api/operations/repeat-receipt` | _(bos)_ | Fis Tekrarla |
| `POST` | `/api/operations/registration` | _(bos)_ | Kayit |
| `POST` | `/api/operations/log-off` | _(bos)_ | Oturum Kapat |
| `POST` | `/api/operations/abort` | _(bos)_ | Iptal |

### Curl Ornekleri

> Gomulu modda calisirken `localhost` yerine cihaz IP'sini kullanin.

```bash
# Odeme
curl -X POST http://localhost:8080/api/operations/payment \
  -H "Content-Type: application/json" -d '{"amount": 25.50}'

# Iade
curl -X POST http://localhost:8080/api/operations/refund \
  -H "Content-Type: application/json" -d '{"amount": 5.00}'

# Storno
curl -X POST http://localhost:8080/api/operations/reversal \
  -H "Content-Type: application/json" -d '{"receiptNo": 1}'

# On Yetki
curl -X POST http://localhost:8080/api/operations/pre-auth \
  -H "Content-Type: application/json" -d '{"amount": 100.00}'

# On Yetki Kapat
curl -X POST http://localhost:8080/api/operations/book-total \
  -H "Content-Type: application/json" -d '{"amount": 85.00, "receiptNo": 1}'

# Gun Sonu
curl -X POST http://localhost:8080/api/operations/end-of-day

# Tanilama
curl -X POST http://localhost:8080/api/operations/diagnosis

# Hata simulasyonu etkinlestir
curl -X PUT http://localhost:8080/api/error \
  -H "Content-Type: application/json" -d '{"enabled": true, "errorCode": 104}'

# Kart verisini Visa yap
curl -X PUT http://localhost:8080/api/card \
  -H "Content-Type: application/json" \
  -d '{"pan": "4111111111111111", "cardType": 10, "cardName": "Visa"}'

# Simulator sifirla
curl -X POST http://localhost:8080/api/reset
```

## Yapilandirma

### Gecikmeler

| Ayar | Varsayilan | Aciklama |
|------|-----------|----------|
| `ackDelayMs` | `50` | ACK gondermeden onceki gecikme |
| `intermediateDelayMs` | `500` | Ara durum mesajlari arasi gecikme |
| `processingDelayMs` | `800` | Kart isleme simulasyonu gecikmesi |
| `printLineDelayMs` | `50` | Yazdir satiri mesajlari arasi gecikme |
| `betweenResponsesMs` | `100` | Yanit paketleri arasi gecikme |
| `ackTimeoutMs` | `5000` | ECR ACK bekleme zaman asimi |

### Hata Simulasyonu

| Ayar | Varsayilan | Aciklama |
|------|-----------|----------|
| `enabled` | `false` | Rastgele hata yanitlarini etkinlestir |
| `errorPercentage` | `0` | Basarisiz olacak islem yuzdesi (0-100) |
| `forcedErrorCode` | `null` | Belirli bir ZVT hata kodu zorla |

Test icin yaygin hata kodlari: `0x6C` (zaman asimi), `0x64` (kart okunamiyor), `0x78` (kart suresi dolmus), `0xC2` (tanilama gerekli).

## Teknoloji Yigini

| Bilesen | Teknoloji |
|---------|-----------|
| Dil | Kotlin 2.3.10 (JVM) |
| TCP Sunucu | Ktor Network (`ktor-network`) |
| HTTP Sunucu | Ktor Server (CIO motoru) |
| Serilestirme | kotlinx.serialization JSON |
| Loglama | SLF4J + Logback |
| Eslamanlilik | Kotlin Coroutines |
| JVM Hedefi | Java 17 |
