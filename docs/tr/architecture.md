# Mimari

[English](../architecture.md) | **Türkçe**

Bu doküman AgroAsistan'ın nasıl kurulduğunu anlatır. Kaynak kodu içermez; uygulamanın kodu private bir depoda tutulmaktadır.

## 1. Bileşenler

| Bileşen | Görevi |
|---|---|
| Flutter uygulaması | Tüm roller (çiftçi, toptancı, market, kurum) için tek mobil uygulama |
| SQLite (cihazda) | Çiftçinin kişisel muhasebesi: tarlalar, ürünler, giderler, işlemler, satışlar, teşhisler, öneriler, senkronizasyon kuyruğu |
| Firebase Authentication | Telefon numarasıyla (SMS) giriş |
| Cloud Firestore | (a) kişisel kayıtların yedeği, (b) zincir kayıtlarının hızlı okunan kopyası (zincirden gelen alanları sunucu yönetir; sahipler sınırlı ilan ve fiyat alanlarını değiştirebilir), (c) teklifler, bildirimler, önbelleğe alınmış öneriler |
| Cloud Functions (Node.js) | Sözleşmeye yapılan tüm yazmalar için relayer; öneri motoru; bitki hastalığı ön teşhisi; zamanlanmış görevler |
| Akıllı sözleşme (Solidity) | Partiler, sahiplik, adım geçmişi, bekleyen teslimler, roller ve cüzdan kurtarma için doğruluk kaynağı |
| Firebase Hosting | QR kodlardan açılan statik tüketici doğrulama sayfası |
| Gemini API | Önerileri sade bir dille yazar; yaprak fotoğraflarından ön teşhis yapar |
| Hava durumu ve konum API'leri | Tarım modeli için tahmin ve geçmiş hava verisi; ilçe koordinatları |

## 2. Çevrimdışı öncelikli (offline-first) veri yönetimi

Çiftçinin muhasebesi, çekmeyen bir tarlada da çalışmak zorundadır. Bu yüzden **kişisel verilerin birincil deposu SQLite'tır**.

- Tarla, ürün, gider ve işlemlerdeki her değişiklik SQLite'a yazılır. Aynı yerel transaction **senkronizasyon kuyruğuna** da bir kayıt ekler; ikisi birlikte yazılır ya da hiçbiri yazılmaz.
- Senkronizasyon servisi kuyruğu sırayla Firestore'a gönderir:
  - uygulama açıldığında;
  - bağlantı geri geldiğinde;
  - kuyruğa yeni bir kayıt eklendiği anda.
- Servis her kayıttan önce oturum açmış hesabın değişmediğini denetler. Hesap değiştiyse gönderim durur ve kalan kayıtlar kuyrukta bekler.
- Defalarca başarısız olan kayıtlar artık kendiliğinden yeniden denenmez ve incelenmek üzere saklanır; silinmez.
- Zincirdeki sonuçlar yerel muhasebeye **idempotent** biçimde işlenir. Her işlem hash'i bir kez işlenir; böylece tekrar gelen bir satış ya da teslim sonucu stoğu veya geliri ikinci kez değiştirmez.
- Satış, ancak alıcı teslimi onayladıktan sonra gelire sayılır; o zamana kadar bekler. Alıcı reddederse ya da satış iptal edilirse satış iptal olarak işaretlenir ve miktarı stoğa geri döner.

### SQLite ve Firestore arasındaki görev ayrımı

| Veri | SQLite | Firestore | Zincir |
|---|---|---|---|
| Tarlalar, giderler, işlemler | Birincil | Yedek (yalnızca sahibi) | — |
| Partiler ve adımlar | Partiye yerel bağlantı | Kopya, herkese açık okunur; zincirden gelen alanları sunucu yönetir, sahibi ilan ve fiyat alanlarını düzenleyebilir | Doğruluk kaynağı |
| Teklifler | — | Birincil (imzalı, zincir dışında) | Yalnızca onaylandığında |
| Bildirimler | Yerel kopya | Birincil (yalnızca sahibi) | — |
| Yapay zekâ önerileri | Önbellek | Birincil (sunucu yazar) | — |

## 3. EIP-712 imzalı işlemler ve relayer

Her kullanıcının **cihazında üretilen** ve güvenli depoda tutulan bir cüzdan anahtarı vardır. Kullanıcılar hiçbir zaman bakiye tutmaz. Bunun yerine:

1. Uygulama işlem için tiplendirilmiş bir mesaj oluşturur ve EIP-712 ile imzalar. İmza alanı sözleşme adresine ve zincir kimliğine bağlıdır. İşlemler şunlardır:
   - hasat;
   - adım;
   - teklif;
   - onay;
   - teslim cevabı;
   - teslim iptali;
   - kurtarma iptali.
2. Uygulama mesajı ve imzayı çağrılabilir bir Cloud Function'a gönderir.
3. Fonksiyon:
   - çağıranın Firebase kimliğini, rolünü ve partinin sahipliğini denetler;
   - imzalayanı çözer;
   - imzalayanın hesaba kayıtlı cüzdanla aynı olduğunu denetler;
   - işlemi relayer cüzdanından gönderir ve ücreti öder.
4. Sözleşme **imzayı yeniden doğrular** ve kendi kurallarını uygular:
   - roller;
   - sahiplik;
   - süreler;
   - son geçerlilik ve tekrar oynatma koruması.
5. Makbuz geldikten sonra fonksiyon ortaya çıkan durumu Firestore'a yazar ve bildirimleri gönderir.

Relayer, işlem nonce çakışması riskini azaltmak için tek bir örnek olarak ve eşzamanlılık 1 ile çalışır.
Bir işlemin sonucu belirsizse (örneğin gönderimden sonra bağlantı koparsa) fonksiyon onu sonradan uzlaştırılmak üzere kaydeder ve körü körüne yeniden göndermez.

Mesajlar rastgele bir tuz (salt) ve son geçerlilik zamanı taşır; sözleşme de imzalayanı denetler. Sonuç olarak:
- relayer kullanıcı işlemlerini (hasat, adım, teklif, satış onayı, teslim cevabı) kullanıcı adına imzalayamaz;
- imzalı bir mesajı, imzayı geçersiz kılmadan değiştiremez;
- daha önce kullanılmış ya da süresi dolmuş bir mesajı yeniden oynatamaz.

Relayer'ın sözleşme üzerinde iki ayrı yönetim yetkisi vardır ve ikisi de kullanıcı imzası gerektirmez:
- **Rol atama:** bir cüzdana çiftçi, toptancı ya da market rolü verir.
- **Hesap kurtarmayı başlatma:** SMS doğrulamasından sonra yeni bir cüzdan önerir. Yeni cüzdan ancak bekleme süresinin sonunda geçerli olur; eski cüzdan bu süre içinde değişikliği iptal edebilir.

## 4. Akıllı sözleşme modeli

- **Roller:** çiftçi, toptancı ve market rolleri, kayıt rolüne sahip relayer tarafından zincirde atanır.
- **Parti:**
  - sahip;
  - gram cinsinden miktar;
  - adım sayısı;
  - son adımın hash'i;
  - alt partiler için ana partiye ve onu oluşturan satışa bağlantı.
- **Adım türleri:**
  - hasat;
  - satış;
  - nakliye;
  - depo;
  - raf fiyatı;
  - teslim;
  - iptal.
- **Hash zinciri:** her adımın hash'i, bir önceki adımın hash'ini ve kendi zincir dışı ayrıntılarının hash'ini kapsar.
- **Satışlar:**
  - satış için alıcının imzalı teklifi ve satıcının imzalı onayı gerekir;
  - kısmi satış bir alt parti oluşturur;
  - mal, alıcı cevap verene ya da süre dolana kadar bekleyen teslim olarak satıcıda kalır.
- **Cüzdan kurtarma:** yeni bir cüzdan, sözleşme yüklenirken belirlenen bir bekleme süresinden sonra eski cüzdanın yerini alabilir. Bu süre içinde eski cüzdan kendi imzasıyla kurtarmayı iptal edebilir.

## 5. Ürün izlenebilirliği

```mermaid
stateDiagram-v2
    state "Pazarda" as Listed
    state "Teklif verildi" as Offered
    state "Teslim bekliyor" as PendingDelivery
    state "Teslim edildi" as Delivered
    state "İade edildi" as Returned
    state "Rafta" as OnShelf
    [*] --> Listed: Çiftçi hasadı kaydeder
    Listed --> Offered: Alıcı teklifi imzalar (zincir dışı)
    Offered --> Listed: Teklif reddedildi / süresi doldu
    Offered --> PendingDelivery: Satıcı onayı imzalar, satış zincire yazılır
    PendingDelivery --> Delivered: Alıcı "teslim aldım" der
    PendingDelivery --> Returned: Alıcı "almadım" der
    PendingDelivery --> Returned: Süre doldu, satıcı iptal eder
    Returned --> Listed: Miktar satıcının partisine döner
    Delivered --> Listed: Yeni sahip partiyi yeniden ilan eder
    Delivered --> OnShelf: Market raf fiyatını kaydeder
    OnShelf --> [*]
```

## 6. Tüketici doğrulaması

QR kod, parti için statik bir doğrulama sayfasının adresini içerir. Sayfa:

1. partiyi ve tüm geçmişini (ana partiler dahil) herkese açık Firestore kopyasından yükler;
2. her adımın hash'ini, uygulama ve relayer ile aynı kanonik kodlamayı kullanarak tarayıcıda yeniden hesaplar;
3. partinin son hash'ini herkese açık bir RPC uç noktası üzerinden **doğrudan sözleşmeden** okur;
4. yalnızca yeniden hesaplanan zincir zincirdeki değerle sona eriyorsa "doğrulandı" gösterir. Aksi halde hangi adımların uyuşmadığını bildirir.

Bu yöntem, Firestore kayıtlarının bütünlüğünü zincirdeki hash değerleriyle karşılaştırır: Firestore'da değiştirilmiş bir kayıt doğrulamanın başarısız olmasına yol açar.

Bazı güven varsayımları sürer:
- Sayfa projenin hosting'inden sunulur. Değiştirilmiş bir sayfa yanlış sonuç gösterebilir.
- Zincirdeki değer herkese açık bir RPC uç noktasından okunur; sonuç ancak o uç nokta kadar güvenilirdir.

Sayfadaki fiyat özeti yalnızca tamamlanmış satışları sayar. İptal edilen satışlar zaman çizelgesinde kalır ama iptal edildi olarak işaretlenir.

## 7. Kural tabanlı öneriler ve Gemini arasındaki görev ayrımı

| Konu | Kural motoru / model (deterministik) | Gemini (dil) |
|---|---|---|
| Sayılar (derece-gün, su açığı, maliyetler) | Hesaplanır | Değiştiremez |
| Hangi uyarıların olduğu | Kurallar belirler | Yeni uyarı ekleyemez |
| Öncelik | Kurallar belirler | Korumak zorundadır |
| Anlatım | — | Sade, çiftçinin anlayacağı metin |

Sunucu öneri motorunu şu durumlarda çalıştırır:

- istek üzerine;
- zamanlanmış olarak (sabah önerileri);
- daha önce üretilen kural tabanlı metne Gemini anlatımını ekleyen bir arka plan görevinde.

Uygulama sunucuya isim, telefon numarası ve parsel kimliği içermeyen bir özet gönderir.

## 8. Kimlik doğrulama ve yetkilendirme

- Giriş, Firebase telefon doğrulamasıyla yapılır.
- Roller çiftçi, toptancı, market ve kurumdur:
  - rol, profil oluşturulurken belirlenir;
  - Firestore kuralları yalnızca bu dört değeri kabul eder;
  - zincirdeki roller, kullanıcıya ilk gerektiği anda relayer tarafından atanır.
- Çağrılabilir fonksiyonlar her istekte kimliği, rolü ve sahipliği denetler; örneğin:
  - hasadı yalnızca çiftçi kaydedebilir;
  - partiyi yalnızca sahibi ilan edebilir;
  - teklife ya da teslime yalnızca alıcısı cevap verebilir.
- Firestore kuralları istemciyi küçük bir alan kümesiyle sınırlar:
  - kendi partilerinde fiyat ve ilan bilgisi;
  - profil alanları;
  - bildirimi okundu olarak işaretleme.

## 9. Depo yapısı (private kaynak)

| Klasör | İçerik |
|---|---|
| `lib/` | Flutter uygulaması: ekranlar, servisler, veri modelleri, SQLite yardımcısı |
| `functions/` | Cloud Functions: relayer, öneri kuralları, tarım modeli, teşhis, testler |
| `blockchain/` | Solidity sözleşmesi, yükleme betikleri, Hardhat testleri |
| `dogrulama_web/` | Tüketici doğrulama sayfası |
| `test/` | Flutter testleri |
| `araclar/` | Bakım betikleri: salt okunur yedekler, demo sıfırlama, korumalı uzlaştırma |
