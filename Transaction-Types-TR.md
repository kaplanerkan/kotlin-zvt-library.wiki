# Islem Turleri

> [[English|Transaction-Types]] | [[Deutsch|Transaction-Types-DE]] | [[Ana Sayfa|Home-TR]]

## Tum Islem Turleri Bir Bakista

| Buton | Komut | Ne yapar | Gerekli |
|-------|-------|---------|---------|
| **Odeme** | `06 01` | Musteri kartindan tutar tahsil eder | Tutar + Kart |
| **Iade** | `06 31` | Yeni bagimsiz iade islemi — para musteriye geri doner | Tutar + Kart |
| **Storno** | `06 30` | Onceki odemeyi iptal eder (sanki hic olmamis gibi) | Receipt no + Kart |
| **On Yetki** | `06 22` | Kartta tutar bloke eder (tahsil etmeden) | Tutar + Kart |
| **Book Total** | `06 24` | On Yetki'yi tamamlayarak gercek tutari tahsil eder | Receipt no + Trace + AID |
| **On Yetki Iptali** | `06 25` | On Yetki'yi tamamen iptal eder, bloke tutari serbest birakir | Receipt no |
| **Islem Durdur** | `06 B0` | Devam eden islemi iptal eder | - |

## Detayli Aciklamalar

**Odeme (06 01):** Standart kart odemesi. Musteri kartini okutturur, tutar aninda tahsil edilir. Receipt number, trace number ve kart bilgileri doner.

**Iade (06 31) - Gutschrift:** Tamamen yeni ve bagimsiz bir islem olarak musterinin kartina para geri gonderir. Onceki isleme referans vermez. Gunler veya haftalar sonra yapilabilir. Islem ucreti alinir.

**Storno (06 30) - Reversal:** Mevcut bir odemeyi receipt number ile iptal eder. Orijinal islem host'ta silinir. Ayni gun icinde (gun sonu kapanindan once) yapilmalidir. Islem ucreti alinmaz.

**On Yetki (06 22) - Vorautorisierung:** Kartta tutar bloke eder ama tahsil etmez. Otel, arac kiralama, restoran gibi senaryolarda kullanilir. Book Total icin gerekli olan receipt number doner.

**Book Total (06 24) - Buchung:** On Yetki'yi tamamlayarak gercek tutari tahsil eder. Tahsil edilen tutar, bloke edilen tutardan az veya esit olabilir — aradaki fark otomatik serbest kalir. On Yetki cevabindan gelen **receipt number** (BMP 0x87), **trace number** (BMP 0x0B) ve **AID** (BMP 0x3B) zorunludur. Password gonderilmez. Kart tekrar okutulmalidir.

**APDU formati:** `06 24 xx  87(receipt-no) [04(tutar)] 0B(trace) 3B(AID)`

**On Yetki Iptali (06 25) - Pre-Auth Reversal:** Bir on yetkilendirmeyi tamamen iptal eder, bloke edilen tutarin tamami musterinin kartina serbest birakilir. Password gonderilmez. On Yetki'den gelen **receipt number** gereklidir. Tutar opsiyoneldir. Kart tekrar okutulmalidir. Not: Gercek "Kismi Iptal" (bloke tutari azaltma) komutu `06 23`'tur ve farkli bir komuttur.

**APDU formati:** `06 25 xx  87(receipt-no) [04(tutar)]`

**Islem Durdur (06 B0) - Abort:** Terminalde devam eden islemi iptal eder.

---

## Storno (Reversal) ve Gutschrift (Refund) Farki

Bu iki islem siklikla karistirilir. Iste temel fark:

**Storno / Reversal (06 30):**
- Yapilan bir odemeyi **geri alir** (sanki hic olmamis gibi)
- Orijinal isleme receipt number ile referans verir
- Genellikle **ayni gun icinde** yapilmali (gun sonu kapanindan once)
- Musteri kartini tekrar okutmasi **gerekebilir** (terminal bagli)
- Host'ta orijinal islem **silinir/iptal edilir**
- Komisyon/islem ucreti genellikle **alinmaz**
- Ornek: Kasada yanlis tutar girildi, hemen duzeltme

**Gutschrift / Refund (06 31):**
- Tamamen **yeni ve bagimsiz** bir islem
- Orijinal isleme referans **vermez**
- Gun sonu kapanindan **sonra da** yapilabilir (haftalarca sonra bile)
- Musteri kartini **okutmak zorunlu**
- Host'ta **ayri bir islem** olarak kaydedilir
- Komisyon/islem ucreti **alinir** (yeni islem oldugu icin)
- Ornek: Musteri urun iade etti, parasini geri ver

**Ozet:**

| | Storno (Reversal) | Gutschrift (Refund) |
|---|---|---|
| Islem tipi | Orijinali iptal | Yeni bagimsiz islem |
| Zaman siniri | Ayni gun (gun sonu oncesi) | Sinir yok |
| Receipt no | Gerekli | Gerekli degil |
| Komisyon | Yok | Var |
| Kart | Terminal bagli | Okutmak zorunlu |
| Host kaydi | Orijinal silinir | Ayri kayit olusur |

Kisacasi: Storno = "bu islem hic olmadi", Gutschrift = "yeni bir para iadesi yap".

---

## On Yetkilendirme Akisi (Pre-Authorization / Vorautorisierung)

On Yetkilendirme, musterinin kartindan **tutar ayirmak (bloke etmek)** icin kullanilir, gercek tahsilat yapilmaz.

**Kullanim senaryolari:**
- **Otel:** Check-in'de 500 EUR bloke et, check-out'ta gercek tutari tahsil et
- **Arac kiralama:** Depozito olarak 1000 EUR ayir, iade sonrasi gercek tutari al
- **Restoran:** Hesap tutarini bloke et, bahsisle birlikte son tutari tahsil et

**Akis:**

```
1. Pre-Auth (06 22)       -> Kartta tutari bloke et -> receipt number doner
   Musteri hizmeti alir...
2. Book Total (06 24)     -> Gercek tutari tahsil et (receipt number gerekli)
   VEYA
   Partial Reversal (06 25) -> Blokenin bir kismini serbest birak
```

**Adim 1: On Yetkilendirme (06 22)**
- Tutar ve para birimini terminale gonderir
- Musteri kartini okutmalidir
- Tutar musterinin hesabinda **bloke edilir** ama **cekilmez**
- Bir **receipt number** doner — sonraki adim icin gereklidir

**Adim 2a: Book Total (06 24)**
- On yetkilendirmeyi tamamlayarak gercek tutari tahsil eder
- Pre-Auth cevabindan gelen uc deger gereklidir:
  - **Receipt number** (BMP 0x87)
  - **Trace number** (BMP 0x0B)
  - **AID** (BMP 0x3B)
- Password gonderilmez
- Tahsil edilen tutar, bloke edilen tutardan **az veya esit** olabilir
- Kart tekrar okutulmalidir
- Ornek: Pre-Auth 100 EUR, Book Total 85 EUR (kalan 15 EUR serbest kalir)

**Adim 2b: On Yetki Iptali / Pre-Auth Reversal (06 25)**
- On yetkilendirmeyi tamamen iptal eder, bloke edilen tutarin tamami serbest kalir
- **Receipt number** gereklidir
- Password gonderilmez
- Tutar opsiyoneldir
- Kart tekrar okutulmalidir

**Ozet:**

| Komut | Hex | Amac | Gerekli |
|-------|-----|------|---------|
| On Yetkilendirme | `06 22` | Kartta tutar bloke et | Tutar + Kart |
| Book Total | `06 24` | Bloke tutari tahsil et | Receipt number + Trace + AID (+ opsiyonel Tutar) |
| On Yetki Iptali | `06 25` | On yetkiyi iptal et, blokeyi kaldir | Receipt number (+ opsiyonel Tutar) |

---

## Terminal Islemleri

### Terminal Islemleri (Detay Popup)

Tum terminal islemleri sonuclarini **tam ekran detay popup**'inda gosterir:

| Islem | Popup Icerigi |
|-------|--------------|
| **Tanilama** | Durum, baglanti durumu, Terminal ID, hata detaylari |
| **Durum Sorgulama** | Baglanti durumu, Terminal ID, durum mesaji |
| **Gun Sonu** | Durum, toplam tutar, mesaj + otomatik son fis |
| **Fis Tekrarlama** | Tam islem detaylari: tutar, trace, fis, kart bilgisi, tarih/saat, fis satirlari |
| **Oturum Kapatma** | Basari/basarisizlik durumu |

### Gun Sonu + Otomatik Fis Tekrarlama

Gun Sonu basariyla tamamlandiginda, uygulama **otomatik olarak Fis Tekrarlama**'yi tetikler. Her iki sonuc tek bir popup'ta birlestirilir.

---

## Test Sonuclari (CCV A920, Subat 2025)

| # | Islem | Komut | Test | Sonuc |
|---|-------|-------|------|-------|
| 1 | Odeme | `06 01` | 0.10 EUR, girocard | Basarili |
| 2 | Iade (Gutschrift) | `06 31` | 0.10 EUR, Debit Mastercard | Basarili |
| 3 | Storno (Reversal) | `06 30` | Receipt number ile iptal | Basarili |
| 4 | On Yetki (Pre-Auth) | `06 22` | 0.30 EUR, Debit Mastercard | Basarili |
| 5 | On Yetki Kapatma (Book Total) | `06 24` | Trace + AID ile kapatma | Basarili |
| 6 | On Yetki Iptali | `06 25` | Receipt number ile iptal | Basarili |
| 7 | Islem Durdur (Abort) | `06 B0` | Devam eden islemi iptal | Basarili |
| 8 | Tanilama (Diagnosis) | `06 70` | Terminal host baglanti kontrolu | Basarili |
| 9 | Durum Sorgulama | `05 01` | Terminal durum sorgusu | Basarili |
| 10 | Gun Sonu | `06 50` | Gunluk toplu kapanisi (0,60 EUR) | Basarili |
| 11 | Fis Tekrarlama | `06 20` | Son fis kopyasi (tam detay) | Basarili |
| 12 | Oturum Kapatma | `06 02` | Duzgun baglanti kesme | Basarili |
