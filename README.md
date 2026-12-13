# AgroAsistan

[English](README.en.md) | **Türkçe**

**Yapay zekâ destekli çiftçi maliyet yönetimi ve herkese açık bir blokzincir test ağı üzerinde tarladan rafa izlenebilirlik**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white)
![Polygon Amoy](https://img.shields.io/badge/Polygon-Amoy%20test%20a%C4%9F%C4%B1-7B3FE4?logo=polygon&logoColor=white)
![Durum](https://img.shields.io/badge/durum-akademik%20prototip-lightgrey)

> **Bu bir tanıtım (showcase) deposudur.** AgroAsistan'ın kaynak kodu private bir depoda tutulmaktadır.
> Bu depo; sistemin ne yaptığını, nasıl tasarlandığını ve nasıl test edildiğini anlatan dokümantasyonu ve uygulama ekran görüntülerini içerir.

AgroAsistan, **Semih Kaan Çiler**'in **Konya Teknik Üniversitesi (KTÜN)** Yazılım Mühendisliği bölümündeki bitirme projesidir.

---

## İçindekiler

- [Proje Özeti](#proje-özeti)
- [Problem Tanımı](#problem-tanımı)
- [Temel Özellikler](#temel-özellikler)
- [Uygulama Ekran Görüntüleri](#uygulama-ekran-görüntüleri)
- [Sistem Mimarisi](#sistem-mimarisi)
- [Teknoloji Yığını](#teknoloji-yığını)
- [Blokzincir Tabanlı İzlenebilirlik](#blokzincir-tabanlı-i̇zlenebilirlik)
- [Yapay Zekâ Destekli Karar Desteği](#yapay-zekâ-destekli-karar-desteği)
- [Güvenlik](#güvenlik)
- [Test ve Kalite Güvencesi](#test-ve-kalite-güvencesi)
- [Proje Durumu](#proje-durumu)
- [Geliştirici Hakkında](#geliştirici-hakkında)

---

## Proje Özeti

AgroAsistan, Android odaklı bir Flutter uygulamasıdır. Dört tür kullanıcıya hizmet eder: **çiftçiler, toptancılar,
marketler** ve il tarım müdürlüğü ya da kooperatif gibi **kurumlar**.

- Çiftçi tarla, gider ve kâr-zarar kayıtlarını telefonunda tutar. Bu kayıtlar **internetsiz** çalışır.
- Çiftçi hasadını pazara çıkardığında hasat, ortak pazarda bir **parti** olur. Toptancılar ve marketler bu partiye imzalı teklif verir.
- Her el değiştirme **Polygon Amoy test ağındaki** bir akıllı sözleşmeye yazılır: hasat, satış,
  teslim onayı, nakliye, depo ve raf fiyatı.
- Tüketici ürün üzerindeki QR kodu okutur. Açılan web sayfası **kayıt özetlerini (hash) tarayıcıda yeniden hesaplar**
  ve sözleşmedekiyle karşılaştırır. Bunun için uygulama yüklemek ya da hesap açmak gerekmez.

Kullanıcılar işlem ücreti ödemez ve kripto para bilmek zorunda değildir. Ücretleri sunucu tarafındaki relayer (aktarıcı) öder.
Hasat, satış ve teslim cevabı gibi kullanıcı işlemleri, kullanıcının cihazında tutulan anahtarla imzalanmak zorundadır. Bu yüzden relayer bu işlemleri kullanıcı adına imzalayamaz.
Relayer'ın sözleşme üzerinde iki ayrı yönetim yetkisi vardır: rol atamak ve hesap kurtarmayı başlatmak.

## Problem Tanımı

Tarım tedarik zincirinde fiyat şeffaflığı düşüktür:

- Çiftçiler çoğu zaman tarla başına gerçek maliyetlerini bilmez.
- Tüketiciler raf fiyatının ne kadarının üreticiye ulaştığını göremez.
- Mevcut izlenebilirlik beyanları genellikle, onu yayımlayan tarafın değiştirebildiği bir veritabanında tutulur.

AgroAsistan üç soruyu araştırır:

1. Çiftçinin muhasebesi sade kalıp bağlantı olmadan çalışabilir mi?
2. Zincirdeki her el değiştirme, **işletmeci dahil herhangi bir tarafın sonradan yaptığı değişiklik tespit edilebilecek** şekilde kaydedilebilir mi?
3. Bu, çiftçilerden cüzdan yönetmeleri ya da ağ ücreti ödemeleri istenmeden yapılabilir mi?

## Temel Özellikler

| Alan | Ne yapar |
|---|---|
| Tarla yönetimi | Tarlalar, ürünler, giderler ve işlemler. ÇKS (Çiftçi Kayıt Sistemi) belgeleri **cihaz üzerinde metin tanıma (OCR)** ile okunarak parsel, alan, ürün ve konum bilgileri otomatik doldurulabilir |
| Maliyet ve kâr analizi | Tarla ve dönem bazında gelir, gider ve net sonuç. SQLite üzerinde internetsiz çalışır |
| Pazar | Çiftçiler parti ilan eder, toptancılar ve marketler teklif verir. Karşı teklif ve **kısmi satış** desteklenir |
| İzlenebilirlik | Hasat, satış, teslim, nakliye, depo ve raf fiyatı adımları zincirde, birbirine hash ile bağlı bir geçmiş olarak kaydedilir |
| Teslim onayı | Satılan mal, alıcı 3 gün içinde onaylayana ("teslim aldım") ya da reddedene ("almadım") kadar kilitli kalır. Süre dolunca satıcı satışı iptal edip malını geri alabilir |
| Yapay zekâ destekli öneriler | Kural tabanlı tarımsal uyarılar, Gemini ile sade bir dille yazılır |
| Bitki hastalığı ön teşhisi | Yaprak fotoğrafı Gemini'ye gönderilir; olası hastalık, güven düzeyi ve öneriler döner. Sonuç kesin teşhis değil, ön değerlendirmedir |
| Ticaret analizi | Toptancı ve market için: alışlar, satışlar, lojistik masrafları ve kilo başına kalan tutar |
| Kurum paneli | Ürün ve il bazında, tarladan rafa anonim fiyat göstergeleri. Yalnızca herkese açık zincir kayıtlarından hesaplanır |
| Tüketici doğrulama sayfası | QR kod, ürün geçmişini sözleşmeye karşı yeniden doğrulayan herkese açık bir sayfa açar |
| Hesap kurtarma | Telefonunu kaybeden kullanıcı SMS ile doğrulama yapar ve yeni bir cüzdan alır. Değişiklik bir bekleme süresinden sonra geçerli olur; eski cüzdan bu süre içinde değişikliği iptal edebilir |

Daha ayrıntılı açıklama: [docs/tr/features.md](docs/tr/features.md).

## Uygulama Ekran Görüntüleri

Demo verilerle çalışan gerçek uygulama ekranlarıdır. Gizlilik için bazı tanımlayıcılar maskelenmiştir.

### Çiftçi deneyimi

| Çiftçi ana sayfası | Tarla yönetimi | Finansal analiz |
| :---: | :---: | :---: |
| <img src="assets/screenshots/home.png" alt="Çiftçi ana sayfası" width="230"> | <img src="assets/screenshots/field.png" alt="Tarla yönetimi" width="230"> | <img src="assets/screenshots/analysis.png" alt="Finansal analiz" width="230"> |

### Tarla işlemleri ve pazar

| Satışlar, giderler ve işlemler | Finansal içgörüler | Pazar ve teklifler |
| :---: | :---: | :---: |
| <img src="assets/screenshots/field-operations.png" alt="Satışlar, giderler ve işlemler" width="230"> | <img src="assets/screenshots/insights.png" alt="Finansal içgörüler" width="230"> | <img src="assets/screenshots/marketplace.png" alt="Pazar ve teklifler" width="230"> |

### Ticaret ve kurum panelleri

| Toptancı stoğu | Ticaret analizi | Kurum paneli |
| :---: | :---: | :---: |
| <img src="assets/screenshots/wholesaler-home.png" alt="Toptancı stoğu" width="230"> | <img src="assets/screenshots/trade-analysis.png" alt="Ticaret analizi" width="230"> | <img src="assets/screenshots/institution-panel.png" alt="Kurum paneli" width="230"> |

### Blokzincir izlenebilirliği

| İmzalı ürün geçmişi | Teslim ve satış geçmişi |
| :---: | :---: |
| <img src="assets/screenshots/traceability.png" alt="İmzalı ürün geçmişi" width="230"> | <img src="assets/screenshots/traceability-delivery.png" alt="Teslim ve satış geçmişi" width="230"> |

### Tüketici doğrulaması

| Ürün doğrulama belgesi | Doğrulama zaman çizelgesi |
| :---: | :---: |
| <img src="assets/screenshots/verification.png" alt="Ürün doğrulama belgesi" width="230"> | <img src="assets/screenshots/verification-timeline.png" alt="Doğrulama zaman çizelgesi" width="230"> |

## Sistem Mimarisi

```mermaid
flowchart TB
    subgraph Device["Android cihaz · Flutter uygulaması"]
        direction LR
        UI["Flutter arayüzü"]
        DB[("SQLite<br/>çevrimdışı muhasebe")]
        Q["Senkronizasyon kuyruğu"]
        KS["Güvenli depo<br/>kullanıcının imza anahtarı"]
        OCR["ML Kit OCR<br/>cihaz üzerinde"]
        OCR --> UI
        KS --> UI
        UI --> DB --> Q
    end

    subgraph Firebase["Firebase"]
        direction LR
        AUTH["Authentication<br/>telefon / SMS"]
        CF["Cloud Functions · Node.js<br/>relayer · öneriler · teşhis"]
        FS[("Firestore<br/>yedek + zincir kopyası")]
        FCM["Cloud Messaging"]
    end

    subgraph Outside["Blokzincir ve dış servisler"]
        direction LR
        SC["Akıllı sözleşme<br/>Polygon Amoy test ağı"]
        GEM["Gemini API"]
        WX["Hava durumu + konum API'leri"]
    end

    subgraph Public["Herkese açık doğrulama · hesap gerekmez"]
        direction LR
        C(["Tüketicinin tarayıcısı"])
        HOST["Firebase Hosting<br/>doğrulama sayfası"]
    end

    UI -- "EIP-712 imzalı işlem" --> CF
    Q -- "kişisel kayıt yedeği" --> FS
    FS -. "okuma" .-> UI
    CF -- "imzayı doğrula, ücreti öde" --> SC
    CF -- "makbuzdan sonra kopyala" --> FS
    CF --> FCM
    CF --> GEM
    CF --> WX
    C -- "QR okut" --> HOST
    HOST -. "geçmişi yükle" .-> FS
    HOST -. "zincir başını oku" .-> SC
```

Görev dağılımı:

- **SQLite**, çiftçinin kendi muhasebesidir. Bağlantı olmadan çalışır.
- **Firestore**, kişisel kayıtların yedeğini ve zincir kayıtlarının hızlı okunabilen bir kopyasını tutar.
  - Zincirden gelen alanları sunucu yönetir.
  - İstemci yalnızca güvenlik kurallarının izin verdiği sınırlı ilan ve fiyat alanlarını değiştirebilir.
- **Cloud Functions**, sözleşmeye yazan tek bileşendir (relayer). Ayrıca zamanlanmış görevleri çalıştırır: öneriler, teslim süreleri ve bildirimler.
- **Akıllı sözleşme**, sahiplik ve geçmiş için doğruluk kaynağıdır.
  - İsim, telefon numarası ve parsel kimliği gibi doğrudan kişisel tanımlayıcılar zincire yazılmaz. Ürün ayrıntıları hash olarak saklanır.
  - Cüzdan adresleri, miktarlar ve fiyatlar test ağında herkese açıktır. Aynı adrese ait işlemler birbiriyle ilişkilendirilebilir.

Ayrıntılı açıklama: [docs/tr/architecture.md](docs/tr/architecture.md).

## Teknoloji Yığını

| Katman | Teknolojiler |
|---|---|
| Mobil uygulama | Flutter, Dart, sqflite, web3dart, flutter_secure_storage, Google ML Kit metin tanıma, mobile_scanner, qr_flutter |
| Sunucu | Firebase Authentication, Cloud Firestore, Cloud Functions (Node.js 22, ethers v6), Cloud Messaging, Hosting |
| Blokzincir | Solidity 0.8, OpenZeppelin (AccessControl, EIP712, ECDSA), Hardhat, Polygon Amoy test ağı |
| Yapay zekâ | Model yedeklemeli Gemini API, kural motoru ve tarım modeli (büyüme derece-günü, su dengesi, don ve hastalık riski pencereleri) |
| Web | Statik tüketici doğrulama sayfası (HTML + ethers.js) |
| Kalite | Dart `flutter_test`, Node.js yerleşik test çalıştırıcısı, Hardhat + Chai, ESLint |

## Blokzincir Tabanlı İzlenebilirlik

```mermaid
sequenceDiagram
    autonumber
    actor F as Çiftçi
    actor W as Toptancı
    participant R as Relayer (Cloud Function)
    participant SC as Akıllı sözleşme
    participant DB as Firestore kopyası
    actor C as Tüketici

    F->>R: Hasat kaydı, cihazda imzalı (EIP-712)
    R->>SC: Hasadı kaydet: yeni parti, 1. adım
    R->>DB: Makbuzdan sonra partiyi kopyala
    W->>R: İmzalı teklif (miktar, birim fiyat)
    R->>DB: Teklif zincir dışında saklanır, ücret yok
    F->>R: Teklifin imzalı onayı
    R->>SC: Satışı onayla: iki imza da denetlenir
    SC-->>SC: Alt parti oluşur, satıcıda kilitli kalır
    Note over SC: Alıcının cevap için 3 günü var
    alt Alıcı teslimi onaylar
        W->>R: İmzalı "teslim aldım"
        R->>SC: Teslimi onayla: sahiplik alıcıya geçer
    else Alıcı reddeder
        W->>R: İmzalı "almadım"
        R->>SC: Teslimi reddet: mal satıcının partisine döner
    else Süre dolar
        F->>R: İmzalı iptal
        R->>SC: Süre sonunda satışı iptal et
    end
    R->>DB: Her makbuzdan sonra kopya güncellenir
    C->>DB: QR okutur, sayfa geçmişi yükler
    C->>SC: Sayfa zincir başını okur, hash'leri tarayıcıda karşılaştırır
```

Tasarım ilkeleri:

- **Hash ile bağlı adımlar.** Her adım bir önceki adımın hash'ini içerir. Önceki bir adımın sırası değiştirilir ya da düzenlenirse hash zinciri değişir ve doğrulama bunu tespit eder.
- **Her satışta iki imza.** Satış için alıcının imzalı teklifi ve satıcının imzalı onayı gerekir. Relayer, kullanıcıların cihazlarındaki anahtarlar olmadan bu imzalardan hiçbirini üretemez.
- **Tekrar oynatma koruması.** İmzalı mesajlar rastgele bir tuz (salt) ve son geçerlilik zamanı taşır; ayrıca EIP-712 alanına, yani sözleşme adresine ve zincir kimliğine bağlıdır.
- **Kısmi satışlar**, ana partiye bağlantısını koruyan bir alt parti oluşturur. Böylece ürünün tüm yolculuğu görünür kalır.
- **Zincir dışında veri, zincirde hash.** Ürün ayrıntıları kanonik bir JSON kodlamasıyla hash'lenir. Uygulama, relayer ve doğrulama sayfası aynı kodlamayı kullanır; testler bunların uyumlu olduğunu denetler.

## Yapay Zekâ Destekli Karar Desteği

AgroAsistan **hesaplamayı** ve **dili** birbirinden ayırır:

1. **Deterministik katman.** Her sayıyı ve her uyarıyı sunucudaki tarım modeli ve kural motoru üretir:
   - büyüme derece-günü ve gelişim evresi;
   - buharlaşma-terleme ve yağıştan su dengesi;
   - gelişim evresine göre don riski;
   - hastalığa elverişli saatler;
   - ilaçlama pencereleri ve maliyet değişimleri.
2. **Dil katmanı.** Gemini bu sonuçları çiftçi için sade bir Türkçeyle yeniden yazar. Kendi önerisini ekleyemez:
   - her öneri, onu üreten kuralın kimliğini taşımak zorundadır;
   - geçerli kimliği olmayan öneriler atılır.
3. **Yedekleme.** Bir Gemini modeli erişilemez durumdaysa ya da istek sınırına takılırsa sunucu sıradaki modeli dener. Hiçbiri cevap vermezse kural tabanlı metin yine gösterilir.

Bitki hastalığı özelliği bir fotoğraf ve ürün adını gönderir. Uygulama isteğe kullanıcının konumunu ya da profil bilgilerini eklemez.
Fotoğrafın kendisi denetlenmez veya anonimleştirilmez:
- karede görünen her şey olduğu gibi gönderilir;
- uygulama gömülü görüntü metadata'sını açıkça silmez.

Kullanıcı başına günlük bir sınır vardır. Sunucu bu hakkı API'yi çağırmadan önce bir Firestore transaction'ı içinde ayırır.

## Güvenlik

- **Anahtarlar cihazda kalır.** Kullanıcının imza anahtarı telefonda üretilir ve Android Keystore destekli güvenli depoda tutulur. Uygulama anahtarı sunucuya göndermez.
- **Relayer anahtarı** depoda değil, Firebase secret olarak saklanır.
- **Firestore güvenlik kuralları:**
  - kullanıcılar yalnızca kendi kişisel kayıtlarını okuyup yazabilir;
  - zincirden gelen alanları (sahiplik, miktarlar, adım geçmişi) ve teklifleri sunucu yönetir;
  - istemciler yalnızca kendi partilerindeki sınırlı ilan ve fiyat alanlarını ve bildirimlerinin okundu durumunu değiştirebilir;
  - tüketicilerin hesapsız doğrulama yapabilmesi için parti verileri herkese açık olarak okunabilir.
- **Sunucu tarafı denetimler:** relayer fonksiyonları, işlem göndermeden önce çağıranın kimliğini, rolünü ve sahipliğini denetler.
- **Veri en aza indirme:**
  - isim, telefon numarası ve parsel kimliği zincire yazılmaz, ancak cüzdan adresleri herkese açıktır ve ilişkilendirilebilir;
  - öneri isteği bu tanımlayıcılar olmadan oluşturulur;
  - teşhis fotoğrafları çekildiği haliyle gönderilir (yukarıya bakın).

Ayrıntılar ve bilinen sınırlamalar: [docs/tr/security.md](docs/tr/security.md).

## Test ve Kalite Güvencesi

Projede üç otomatik test paketi ve kayıt altına alınmış bir uçtan uca test oturumu vardır:

- **Flutter (`flutter test`):**
  - sözleşmeyle EIP-712 imza uyumu;
  - çevrimdışı muhasebe ve senkronizasyon kuyruğu davranışı;
  - ticaret analizi;
  - fiyat özetleri;
  - teşhis sonucunun ayrıştırılması.
- **Cloud Functions (`eslint` + `node --test`):**
  - öneri kuralları ve tarım modeli;
  - Gemini çıktısının doğrulanması;
  - sahte (mock) sözleşme ve Firestore nesneleriyle satış, iade ve kurtarma akışları;
  - uygulamayla hash uyumu.
- **Akıllı sözleşme (Hardhat):**
  - teslim onayı ve iptal;
  - imza denetimleri;
  - hesap kurtarma;
  - relayer davranışı.
- **Android emülatöründe uçtan uca oturum:** test ağında, sentetik demo hesaplarla çiftçi → toptancı → market yolculuğunun tamamı. Her adımda üç kaynak karşılaştırıldı: SQLite, Firestore ve zincir.

Uçtan uca oturum kritik bir hata buldu: zincirde başarılı olan bir satıştan sonra sunucu hata veriyor ve Firestore
zincirle uyumsuz kalıyordu. Hata düzeltildi; regresyon riskini azaltmak için bir lint kuralı ve regresyon testi eklendi.
Etkilenen kayıtlar korumalı, tek seferlik bir betikle uzlaştırıldı.
Ayrıntılar: [docs/tr/testing.md](docs/tr/testing.md).

## Proje Durumu

- Bitirme projesi olarak geliştirilmiş **akademik bir prototiptir** (2026).
- **Polygon Amoy test ağında** çalışır. Üretim ağına yüklenmemiştir ve üzerinden gerçek para geçmez.
- Android emülatöründe test edilmiştir; iOS test edilmemiştir.
- Kaynak kodu private'tır. Teknik değerlendiriciler tanıtım veya demo talep edebilir.

## Geliştirici Hakkında

**Semih Kaan Çiler**, Konya Teknik Üniversitesi Yazılım Mühendisliği son sınıf öğrencisi.
Mobil geliştirme, yazılım mimarisi ve güvenli sistemlerle ilgileniyor.

Yazılım mühendisliği bitirme projesi olarak, yapay zekâ destekli geliştirme araçları kullanılarak geliştirilmiştir. Çalışmanın odağında sistem tasarımı, özelliklerin entegrasyonu, kod incelemesi, test ve teknik dokümantasyon yer almaktadır.

- GitHub: [@semihkn0](https://github.com/semihkn0)

---

<sub>Dokümantasyon © 2026 Semih Kaan Çiler. Ürün adları ve logolar ilgili sahiplerine aittir.</sub>
