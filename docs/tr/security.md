# Güvenlik ve Gizlilik

[English](../security.md) | **Türkçe**

AgroAsistan, herkese açık bir **test ağında** çalışan akademik bir prototiptir. Bu doküman mevcut korumaları ve hâlâ geçerli olan sınırlamaları anlatır.

## Kısaca tehdit modeli

| Aktör | Önlemek istediğimiz |
|---|---|
| Başka bir kullanıcı | Başkasının kayıtlarını okumak ya da değiştirmek; sahibi olmadığı bir partiyi satmak; başkasına gelen bir teklife ya da teslime cevap vermek |
| İşletmeci / relayer | Kullanıcı adına işlem oluşturmak ya da değiştirmek; geçmişi sonradan yeniden yazmak |
| Ele geçirilmiş bir istemci | Zincirden kopyalanan verileri doğrudan yazmak; başkasının partisinde keyfi fiyat ya da miktar belirlemek |
| Tekrar oynatma | Eski bir imzalı mesajı yeniden göndermek |

## Anahtarlar ve gizli bilgiler

- **Kullanıcı anahtarları:**
  - cihazda üretilir;
  - Android Keystore destekli güvenli depoda tutulur;
  - uygulama tarafından sunucuya gönderilmez.
- Kaybolan bir anahtar **geri getirilmez**. Bunun yerine kurtarma akışıyla zincirde yeni bir anahtar onun yerini alır.
- **Relayer anahtarı ve Gemini API anahtarı** Firebase secret olarak saklanır; kaynak kontrolünde bulunmaz.
- Relayer; hasat, adım, teklif, satış onayı ve teslim cevabı gibi kullanıcı imzası gerektiren işlemleri imzalayamaz.
- Relayer'ın sözleşme üzerinde ayrıca bir kayıt rolü vardır. Bu rolün iki ayrı yetkisi vardır ve ikisi de kullanıcı imzası gerektirmez:
  - **Rol atama:** bir cüzdana çiftçi, toptancı ya da market rolü verir.
  - **Hesap kurtarmayı başlatma:** SMS doğrulamasından sonra yeni bir cüzdan önerir. Değişiklik ancak bir bekleme süresinin sonunda geçerli olur; eski cüzdan bu süre içinde değişikliği iptal edebilir.

## İmzalar

- Zincirdeki durumu değiştiren her kullanıcı işlemi bir **EIP-712 tiplendirilmiş mesajıdır**.
  - Mesajın alanı sözleşme adresini ve zincir kimliğini içerir; bu yüzden imzalar başka bir sözleşmede ya da ağda yeniden kullanılamaz.
  - Her mesaj rastgele bir tuz (salt) ve son geçerlilik zamanı taşır. Sözleşme, daha önce kullanılmış ya da süresi dolmuş mesajları reddeder.
- Relayer, işlemi göndermeden **önce** imzalayanı doğrular; böylece açıkça geçersiz istekler ücret harcatmaz.
  Sözleşme imzayı yeniden doğrular; bu sayede kullanıcı imzalı işlemlerin geçerliliği relayer'a güvenmeye bağlı değildir.
  Relayer'a yine de erişilebilirlik, rol atama, kurtarmayı başlatma ve Firestore kopyasını güncel tutma konularında güvenilir.
- Satış için birbirinden bağımsız iki imza gerekir: alıcının teklifi ve satıcının onayı.

## Yetkilendirme

- **Çağrılabilir fonksiyonlar**, herhangi bir işlemden önce Firebase kimliğini, rolü ve kaynağın sahipliğini denetler.
  - Hasadı yalnızca çiftçi kaydedebilir.
  - Adımı yalnızca partinin sahibi ekleyebilir.
  - Teklife ya da teslime yalnızca alıcısı cevap verebilir.
- **Firestore güvenlik kuralları:**
  - kişisel kayıtları yalnızca sahibi okuyup yazabilir;
  - zincirden gelen alanları (sahiplik, miktarlar, adım geçmişi) ve teklifleri sunucu yönetir; istemciler bunlara yazamaz;
  - parti sahipleri yalnızca ilan durumunu, taban fiyatı ve satışa açık miktarı, kuralların denetlediği sınırlar içinde değiştirebilir;
  - teslim bekleyen bir parti yeniden ilan edilemez;
  - bildirim token'ları sahibine özeldir ve başka bir hesaba taşınamaz;
  - sonucu belirsiz işlemleri izleyen koleksiyon tüm istemcilere kapalıdır.

## Gizlilik

- **Zincirde:**
  - İsim, telefon numarası ve parsel kimliği gibi doğrudan kişisel tanımlayıcılar zincire yazılmaz.
  - Zincirde miktarlar, fiyatlar, cüzdan adresleri, adım türleri ve zincir dışı ayrıntıların hash'leri bulunur.
  - Cüzdan adresleri herkese açıktır ve bir adrese ait tüm işlemler birbiriyle ilişkilendirilebilir. Bir adresi hangi kişinin kullandığını öğrenen biri, o kişinin zincirdeki geçmişini izleyebilir.
- **Herkese açık kopya:** tüketicilerin hesapsız doğrulama yapabilmesi için parti ve adım verileri bilinçli olarak herkese açıktır.
- **Yapay zekâ servisleri:**
  - öneri isteği, isim, telefon numarası ve parsel kimliği içermeyen bir özettir;
  - teşhis isteği fotoğrafı ve ürün adını içerir. Uygulama konum ya da profil bilgisi eklemez, ancak:
    - fotoğrafın içeriğini denetlemez;
    - gömülü görüntü metadata'sını açıkça silmez.

    Fotoğrafta görünen ya da metadata'sında bulunan her şey yapay zekâ servisine ulaşabilir.
- **OCR** cihazda çalışır.

## Kötüye kullanım ve maliyet sınırları

- Bitki hastalığı ön teşhisinin kullanıcı başına günlük bir sınırı vardır:
  - hak, yapay zekâ API'si çağrılmadan **önce** bir Firestore transaction'ı içinde ayrılır;
  - çağrı başarısız olursa hak geri verilir.
- Teklifler zincir dışında saklanır ve ücret gerektirmez. Ücret yalnızca satış onaylandığında ödenir.

## Bilinen sınırlamalar

- **Yalnızca test ağı.** Sözleşme Polygon Amoy'da çalışır ve bağımsız bir güvenlik denetiminden geçmemiştir.
- **Tek relayer.** Erişilebilirlik, sunucu tarafındaki tek bir cüzdana ve onun test token bakiyesine bağlıdır. Mevcut tasarımda kullanıcılar işlemleri kendileri gönderemez.
- **Relayer yetkileri.** Relayer anahtarı ele geçirilirse saldırgan rol atayabilir ya da cüzdan kurtarma başlatabilir. Kurtarma, bekleme süresi ve eski cüzdanın iptal hakkıyla sınırlıdır. Saldırgan kullanıcı işlemlerini imzalayamaz.
- **Doğrulama sayfasına güven.** Tüketici sayfası Firestore'da değiştirilmiş kayıtları tespit eder, ancak sunulan sayfanın ve okuduğu herkese açık RPC uç noktasının bütünlüğüne bağımlıdır.
- **Kopyanın tutarlılığı.** Firestore her zincir makbuzundan sonra güncellenir. Bu yazma başarısız olursa, uzlaştırma yapılana kadar zincir ile kopya ayrışabilir.
  - Bu durum uçtan uca test sırasında bir kez yaşandı, bkz. [testing.md](testing.md).
  - Başarısız yazmalar artık yeniden deneniyor ve uzlaştırma için kayda alınıyor. Onarım için korumalı bir betik mevcut.
- **Herkese açık parti verisi.** Cüzdan adresleri ve partilerin ticaret fiyatları, tasarım gereği herkes tarafından görülebilir.
- **Yapay zekâ çıktısı tavsiye niteliğindedir.** Teşhis bir ön değerlendirmedir; tarımsal ya da bitki sağlığı açısından kesin teşhis değildir.
- **Platform kapsamı.** Anahtar depolama ve testler Android'i hedefler. iOS test edilmemiştir.
