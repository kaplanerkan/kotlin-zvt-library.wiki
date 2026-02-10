# Android icin ZVT Istemci Kutuphanesi (Kotlin)

> [[English|Home]] | [[Deutsch|Home-DE]]

**ZVT Istemci Kutuphanesi** Wiki'sine hosgeldiniz! Bu kutuphane, Yazar Kasa (ECR) ile Odeme Terminalleri (PT) arasinda TCP/IP uzerinden ZVT Protokolu (v13.13) iletisimini saglar.

## Hizli Erisim

| Sayfa | Aciklama |
|-------|----------|
| [[ZVT Protokol Referansi|ZVT-Protocol-Reference-TR]] | APDU formati, hex kodlar, BMP alanlari, sonuc kodlari, ara durum kodlari, kart tipi ID'leri |
| [[Islem Turleri|Transaction-Types-TR]] | 7 odeme islemi, Storno vs Iade, On Yetki akisi, test sonuclari |
| [[Simulator-TR]] | Terminal simulator REST API, curl ornekleri, yapilandirma, mimari |

## ZVT Nedir?

ZVT (Zahlungsverkehrstechnik), satis noktasi (POS) sistemleri ile odeme terminalleri arasindaki iletisimi saglayan Alman standart protokoludur. Almanya, Avusturya ve Isvicre'de kartli odeme islemlerinde yaygin olarak kullanilir.

- **Spesifikasyon**: ZVT Protokol Spesifikasyonu v13.13 (PA00P015_13.13_final)
- **Iletisim**: TCP/IP, varsayilan port **20007**
- **Kodlama**: Ikili APDU (Uygulama Protokol Veri Birimi)
- **Kaynaklar**: [terminalhersteller.de](https://www.terminalhersteller.de/downloads.aspx)

## Ozellikler

- **Tam ZVT Protokol v13.13** - 14 komut tipi, 50+ hata kodu, 25+ ara durum kodu
- **Coroutine tabanli** - Tum I/O suspend fonksiyonlarla, ana thread'i bloke etmez
- **Broken Pipe algilama** - IOException'da otomatik baglanti kesme, butonlar aninda devre disi
- **Baglanti durumu korumasi** - Terminal REGISTERED olana kadar butonlar devre disi
- **Jetpack Compose UI** - Material 3, turkuaz tema, isleme gore renkli butonlar, alt gezinme
- **Coklu dil** - Ingilizce, Turkce, Almanca (calisma zamaninda degistirilebilir)
- **BCD / TLV yardimcilari** - Protokol veri yapilari icin hazir util siniflari
- **Thread-safe** - Senkronize gonderim, IO dispatcher uzerinde calisma
- **Dosya loglama** - 30 gunluk donen log dosyalari, tam protokol izleme (TX/RX hex)
- **Koin DI** - Singleton client yasam dongusu, ViewModel enjeksiyonu

## Demo Uygulama

Demo uygulama (`app/`), Jetpack Compose Material 3 arayuzlu tam islevsel bir ZVT istemcisidir.

### Neler Yapilabilir

| Ekran | Islemler |
|-------|---------|
| **Baglanti** | Terminal'e IP:Port ile baglan, otomatik kayit, baglanti kes |
| **Odeme** | Odeme, Iade, Iptal, Islem Durdur |
| **On Yetki** | On Yetkilendirme, On Yetki Kapatma (Book Total), Kismi Iptal |
| **Terminal** | Tanilama, Durum Sorgulama, Gun Sonu, Fis Tekrarlama, Oturum Kapatma |
| **Gunluk** | Islem gecmisi, islem turune gore filtre |
| **Log** | Canli protokol log goruntuleyici (zaman damgasi ve onem seviyeleri) |

### Arayuz Ozellikleri

- Isleme gore renkli butonlar (turkuaz: odeme, cyan: sorgulama, amber: iptal, kirmizi: durdur/kes)
- Terminal baglanip kayit olana kadar tum butonlar devre disi
- Gercek zamanli ara durum gosterimi ("Kartinizi takin", "PIN girin" vb.)
- Islem sonuc karti (kart bilgisi, trace/fis numaralari, tarih/saat)
- Fis yazdirma destegi (terminalden gelen print line'lar)
- Baglanti durum gostergesi (kirmizi/yesil nokta)
- Dil degistirici (EN/TR/DE) toolbar'da
- Kayit yapilandirma penceresi (configByte ozellestirme)
- Gercek donanim olmadan gelistirme icin Simulator Modu

### Kayit Yapilandirma Penceresi (Registration Config)

Baglanti ekranindaki disli ikonu ile acilan bu pencere, Registration (06 00) komutunda gonderilen **configByte** degerini ozellestirmeye yarar:

| Onay Kutusu | Bit | Hex | Aciklama |
|-------------|-----|-----|----------|
| Receipt Payment | 1 | `0x02` | Odeme fisini ECR yazdirir (aksi halde terminal yazdirir) |
| Receipt Admin | 2 | `0x04` | Yonetim/kapanis fisini ECR yazdirir |
| Intermediate Status | 3 | `0x08` | Terminal ara durum mesajlari gonderir ("Kartinizi takin", "PIN girin") |
| Allow Payment | 4 | `0x10` | Odeme islevini ECR kontrol eder |
| Allow Admin | 5 | `0x20` | Yonetim islevlerini ECR kontrol eder |
| TLV Support | - | - | BMP 06 TLV container ile izin verilen komutlari gonderir (ayri bayrak) |

**Varsayilan:** `0x08` (yalnizca Intermediate Status aktif).

## Protokol Akisi

```
ECR -> PT:  Komut APDU (orn: yetkilendirme icin 06 01)
PT  -> ECR: Onay (80 00 00)
PT  -> ECR: Ara Durum (04 FF) [tekrarlanan] - "Kartinizi takin", "PIN girin"...
ECR -> PT:  Onay (80 00 00) [her biri icin]
PT  -> ECR: Durum Bilgisi (04 0F) - BMP alanlariyla islem sonucu
ECR -> PT:  Onay (80 00 00)
PT  -> ECR: Yazdirma Satiri (06 D1) [tekrarlanan] - Fis satirlari
ECR -> PT:  Onay (80 00 00) [her biri icin]
PT  -> ECR: Tamamlandi (06 0F) veya Durduruldu (06 1E)
ECR -> PT:  Onay (80 00 00)
```

## Bellek ve Kaynak Guvenligi

Kutuphane ve uygulama, bellek ve kaynak sizintilarina karsi koruyucu onlemler icerir:

| Bilesen | Koruma |
|---------|--------|
| **ZvtClient** | Thread-safe erisim icin `@Volatile` callback alani |
| **ZvtClient** | Fis satirlari icin `Collections.synchronizedList()` (IO coroutine'lerinden eslamanli erisim) |
| **ZvtClient** | Baglanti hatasi yollarinda socket temizligi (dosya tanimlayici sizintisini onler) |
| **ZvtClient** | `disconnect()` / `destroy()` icin tam temizlik: callback, fis satirlari, ara durum |
| **ZvtClient** | `handleConnectionLost()` temizlik oncesi callback'i yerel degiskene kaydeder |
| **FileLoggingTree** | Executor temizligi icin `shutdown()` metodu |

## Sorun Giderme / Gunluk Dosyalari

Uygulama otomatik olarak cihaz depolamasina gunluk dosyalari yazar. Gunlukler **30 gun** boyunca saklanir ve eski dosyalar otomatik olarak silinir.

**Gunluk dosya konumu:**
```
Android/data/com.panda_erkan.zvtclientdemo/files/Download/logs/zvt_YYYY-AA-GG.log
```

**Gunluk bicimi:**
```
2026-02-10 14:30:15.123 D/ZVT: ECR -> PT | TX Registration (06 00) | 11 bytes | 06-00-08-00-00-00-08-09-78-03-00
```

Bir sorunla karsilastiginizda, hata bildirirken lutfen ilgili gunluk dosyasini ekleyin.
