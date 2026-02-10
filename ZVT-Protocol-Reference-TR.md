# ZVT Protokol Referansi

> [[English|ZVT-Protocol-Reference]] | [[Deutsch|ZVT-Protocol-Reference-DE]] | [[Ana Sayfa|Home-TR]]

## ZVT Komut Hex Kodlari

### ECR -> Terminal Komutlari

| Komut | Hex Kodu | Aciklama |
|-------|----------|----------|
| Kayit (Registration) | `06 00` | ECR'yi terminale kaydet, para birimi ve konfigurasyonu ayarla |
| Yetkilendirme (Authorization) | `06 01` | Odeme islemi (tutar BCD formatinda) |
| Oturum Kapatma (Log Off) | `06 02` | Terminalden duzgun sekilde ayril |
| Islem Durdur (Abort) | `06 B0` | Devam eden islemi iptal et (ECR→PT) |
| Fis Tekrarlama (Repeat Receipt) | `06 20` | Son fisi tekrar yazdir |
| On Yetkilendirme (Pre-Auth) | `06 22` | Tutar ayir (otel, arac kiralama) |
| On Yetki Kapatma (Book Total) | `06 24` | On yetkilendirmeyi tamamla |
| Kismi Iptal (Partial Reversal) | `06 25` | Islemi kismen iptal et |
| Iptal (Reversal) | `06 30` | Onceki islemi iptal et |
| Iade (Refund) | `06 31` | Iade islemi |
| Gun Sonu (End of Day) | `06 50` | Gunluk toplu kapanisi yap |
| Tanilama (Diagnosis) | `06 70` | Terminal durumunu sorgula |
| Durum Sorgulama (Status Enquiry) | `05 01` | Terminal durumunu kontrol et |

### Terminal -> ECR Yanitlari

| Yanit | Hex Kodu | Aciklama |
|-------|----------|----------|
| ACK | `80 00 00` | Olumlu onay |
| NACK | `84 00 00` | Olumsuz onay (komut reddedildi) |
| Tamamlandi (Completion) | `06 0F` | Islem bitti |
| Durum Bilgisi (Status Info) | `04 0F` | BMP alanlariyla islem sonucu |
| Ara Durum (Intermediate Status) | `04 FF` | "Kartinizi takin", "PIN girin" vb. |
| Yazdir (Print Line) | `06 D1` | Tek fis satiri |
| Metin Blogu (Print Text Block) | `06 D3` | Fis metin blogu |
| Islem Durduruldu (Abort) | `06 1E` | Terminal tarafindan islem durduruldu |

> **Abort Hakkinda Not (06 B0 ve 06 1E):** `06 B0` ECR→PT yonunde kullanilir — devam eden islemi iptal etmek icin. `06 1E` ise PT→ECR yonunde terminalin "islem iptal edildi" bildirimidir. `06 1E`'yi ECR→PT komutu olarak gondermek calismaz.

## APDU Paket Formati

```
[CMD_CLASS(1)] [CMD_INSTR(1)] [LEN(1-3)] [DATA(N)]

Uzunluk kodlamasi:
  0x00-0xFE  -> 1 bayt uzunluk (0-254 bayt veri)
  0xFF LL HH -> 3 bayt uzatilmis uzunluk (little-endian, 65535 bayta kadar)

Ornekler:
  06 00 08 ...        -> Kayit, 8 bayt veri
  06 01 07 ...        -> Yetkilendirme, 7 bayt veri
  80 00 00            -> ACK (veri yok)
  04 FF 03 ...        -> Ara Durum, 3 bayt veri
```

### Ornek: Kayit Paketi

```
TX: 06 00 08 00 00 00 08 09 78 03 00
     |  |  |  |        |  |     |  |
     |  |  |  +--------+  |     |  +-- Servis bayt degeri (0x00)
     |  |  |  Sifre        |     +-- BMP 0x03 (Servis bayt etiketi)
     |  |  |  (000000 BCD) |
     |  |  |               +-- Para birimi kodu (0978 = EUR, konumsal)
     |  |  +-- Uzunluk: 8 bayt
     |  +-- Talimat: 0x00
     +-- Sinif: 0x06 (Kayit)
```

### Ornek: Yetkilendirme Paketi

```
TX: 06 01 07 04 00 00 00 01 00 19 40
     |  |  |  |  |              |  |
     |  |  |  |  +--------------+  +-- Odeme tipi EC-Cash (0x40)
     |  |  |  |  Tutar: 000001 00      BMP 0x19
     |  |  |  |  = 1.00 EUR (BCD)
     |  |  |  +-- BMP 0x04 (Tutar etiketi)
     |  |  +-- Uzunluk: 7 bayt
     +--+-- Komut: 06 01 (Yetkilendirme)
```

## Sonuc Kodlari (BMP 0x27)

| Kod | Sabit | Aciklama |
|-----|-------|----------|
| `00` | `RC_SUCCESS` | Basarili |
| `64` | `RC_CARD_NOT_READABLE` | Kart okunamiyor (LRC/parite hatasi) |
| `65` | `RC_CARD_DATA_NOT_PRESENT` | Kart verisi mevcut degil |
| `66` | `RC_PROCESSING_ERROR` | Isleme hatasi |
| `6C` | `RC_ABORT_VIA_TIMEOUT` | Zaman asimi veya iptal tusu ile durdurma |
| `6F` | `RC_WRONG_CURRENCY` | Yanlis para birimi |
| `78` | `RC_CARD_EXPIRED` | Kartin suresi dolmus |
| `7D` | `RC_COMMUNICATION_ERROR` | Iletisim hatasi |
| `9A` | `RC_ZVT_PROTOCOL_ERROR` | ZVT protokol hatasi |
| `A0` | `RC_RECEIVER_NOT_READY` | Alici hazir degil |
| `B4` | `RC_ALREADY_REVERSED` | Zaten iptal edilmis |
| `B5` | `RC_REVERSAL_NOT_POSSIBLE` | Iptal mumkun degil |
| `C2` | `RC_DIAGNOSIS_REQUIRED` | Tanilama gerekli |
| `C3` | `RC_MAX_AMOUNT_EXCEEDED` | Maksimum tutar asildi |
| `FF` | `RC_SYSTEM_ERROR` | Sistem hatasi |

> Tam liste: `ZvtConstants.kt` dosyasinda 50+ sonuc kodu tanimli

## Ara Durum Kodlari (04 FF)

| Kod | Mesaj |
|-----|-------|
| `00` | Tutar onay bekleniyor |
| `01` | Lutfen PIN-pad'e bakin |
| `04` | FEP yaniti bekleniyor |
| `0A` | Kartinizi takin |
| `0B` | Lutfen kartinizi cikartin |
| `0E` | Lutfen bekleyin |
| `15` | Yanlis PIN |
| `18` | PIN deneme limiti asildi |
| `1C` | Onaylandi, urunleri alin |
| `1D` | Reddedildi |

## Ayristirilan BMP Alanlari

| BMP | Ad | Bicim |
|-----|-----|-------|
| `04` | Tutar | 6 bayt BCD |
| `06` | TLV Kapsayici | BER-TLV uzunluk |
| `0B` | Izleme Numarasi | 3 bayt BCD |
| `0C` | Saat (SSDDSS) | 3 bayt BCD |
| `0D` | Tarih (AAGU) | 2 bayt BCD |
| `0E` | Son Kullanma Tarihi (YYAA) | 2 bayt BCD |
| `17` | Kart Sira Numarasi | 2 bayt BCD |
| `19` | Odeme Turu | 1 bayt |
| `22` | PAN/EF_ID | LLVAR BCD |
| `27` | Sonuc Kodu | 1 bayt |
| `29` | Terminal Kimligi | 4 bayt BCD |
| `2A` | VU Numarasi | 15 bayt ASCII |
| `37` | Orijinal Izleme | 3 bayt BCD |
| `3B` | AID | 8 bayt sabit |
| `3C` | Ek Veri/TLV | LLLVAR |
| `49` | Para Birimi Kodu | 2 bayt BCD |
| `87` | Fis Numarasi | 2 bayt BCD |
| `88` | Ciro Numarasi | 3 bayt BCD |
| `8A` | Kart Turu | 1 bayt |
| `8B` | Kart Adi | LLVAR ASCII |
| `8C` | Kart Turu Ag Kimligi | 1 bayt |
| `A0` | Sonuc Kodu AS | 1 bayt |
| `BA` | AID Parametresi | 5 bayt sabit |

## Kart Tipi Kimlikleri (BMP 0x8A)

ZVT Spec v13.13, Bolum 12: "ZVT-card-type ID Listesi" temel alinmistir.

| ID (dec) | Hex | Kart Tipi |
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
| 255 | `0xFF` | TLV tag 41'e bakin (ID >= 256) |

> Tam liste: ZVT Spec Bolum 12'de 280+ kart tipi tanimli. 256 ve uzeri ID'ler BMP 0x8A yerine TLV tag 41 kullanir.
