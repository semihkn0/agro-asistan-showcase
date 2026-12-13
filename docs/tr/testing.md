# Test ve Kalite Güvencesi

[English](../testing.md) | **Türkçe**

## Otomatik test paketleri

| Paket | Çalıştırıcı | Neleri kapsar |
|---|---|---|
| Flutter uygulaması | `flutter test` | Sözleşmeyle EIP-712 imza uyumu; zincir kayıtlarının doğrulanması; çevrimdışı senkronizasyon kuyruğu (sıra, hesap değişimi, deneme sınırı); ürün ve tarlaların silinmesi ve arşivlenmesi; kâr-zarar metinleri; fiyat özetleri; ticaret analizi; kurum fiyat göstergeleri; anlık bildirimlerin işlenmesi; teşhis sonucunun ayrıştırılması |
| Cloud Functions | `eslint . && node --test` | Öneri kuralları ve tarım modeli; Gemini çıktısının doğrulanması ve model yedeklemesi; sabah önerileri; bitki hastalığı ön teşhisi ve günlük hak; sahte (mock) sözleşme ve sahte Firestore ile satış, iade ve teslim akışları; rol atama; cüzdan kurtarma; ücret tahmini; yeniden deneme mantığı; sunucu ile uygulama arasında hash uyumu |
| Akıllı sözleşme | Hardhat + Chai, yerel ağ | Hasat, adımlar, teklifler ve satışlar; kısmi satışlar ve alt partiler; teslim onayı, reddi ve süre sonunda iptal; imza ve son geçerlilik denetimleri; cüzdan kurtarma ve kurtarma iptali; relayer davranışı |

Sözleşme testleri Hardhat'in bellekteki yerel ağında çalışacak şekilde tasarlanmıştır; sunucu testleri sahte nesneler kullanır. Otomatik test paketlerinin herkese açık bir ağa işlem göndermesi amaçlanmamıştır.

Farklı uygulamalar arasındaki tutarlılık bilinçli olarak test edilir. Uygulama (Dart) ve relayer (Node.js), sözleşmeyle aynı kayıt hash'lerini ve EIP-712 özetlerini üretmek zorundadır; bunu ayrı testler denetler. Doğrulama sayfası da aynı kanonik kodlamayı kullanır.

## Uçtan uca test oturumu

Tedarik zincirinin tamamı, Polygon Amoy test ağına karşı bir **Android emülatöründe** elle test edildi. Testte sentetik demo hesaplar (çiftçi, toptancı, market) ve bir demo tarla kullanıldı:

1. Çiftçi: giriş yapar, tarla ve ürün ekler, gider ekler, hasadı kaydeder ve finansal analizi kontrol eder.
2. Çiftçi: partiyi pazara çıkarır. Parti kimliği, miktar, fiyat, sahip ve son adım hash'i **SQLite, Firestore ve zincir** arasında karşılaştırıldı.
3. Toptancı: teklif verir. Teklifin yalnızca zincir dışında kaldığı denetlenir: ücret ödenmez ve parti değişmez.
4. Çiftçi: kısmi bir satışı kabul eder.
5. Toptancı: teslimi reddeder. Hem zincir hem yerel muhasebe malı geri döndürmelidir.
6. İkinci bir satış ve ardından teslim onayı.
7. Toptancı malı bir markete satar. Market teslimi onaylar ve raf fiyatını kaydeder.
8. Tüketici: web'de ve uygulamada QR sayfasıyla doğrulama yapar. İptal edilen satış dahil tüm geçmiş gösterilmelidir.

Oturum her adımda şunları kaydetti:

- üç veri kaynağındaki beklenen ve gerçekleşen değerler;
- yalnızca amaçlanan işlemlerin gönderildiğini doğrulamak için relayer'ın nonce değeri ve bakiyesi;
- her sözleşme fonksiyonunun harcadığı gas.

### Bulunan ve düzeltilen hatalar

| Önem | Sorun | Düzeltme |
|---|---|---|
| Kritik | Zincirde başarılı bir satıştan sonra sunucu yanlış bir değişken adı yüzünden hata verdi ve Firestore'u güncellemedi. Zincir ile kopya ayrıştı | Düzeltildi. Test komutuna ESLint `no-undef` kuralı eklendi; regresyon riskini azaltmak için başarılı yol ve "Firestore yazımı başarısız" yolu için regresyon testleri eklendi. Etkilenen kayıtlar korumalı, tek seferlik bir betikle uzlaştırıldı: betik işlem göndermez, ön koşulları zincire karşı denetler, yedek alarak atomik biçimde yazar; sonuçlar doğrulandı |
| Yüksek | Tüketici fiyat özeti iptal edilmiş bir satışın fiyatını kullanıyordu | Özet artık yalnızca partinin kendi soyundaki tamamlanmış satışları sayıyor; web ve mobilde aynı kural geçerli. İki tarafta da regresyon testleri var |
| Yüksek | Bazı ürün güncellemeleri senkronizasyon kuyruğuna eklenmiyordu | Yedeklenmesi gereken tüm yerel değişiklikler artık aynı transaction içinde kuyruğa giriyor |
| Orta | Reddedilen kısmi satıştan sonra satışa açık miktar geri artmıyordu | Geri dönen miktar açık ilana tam olarak bir kez geri ekleniyor |
| Orta | Senkronizasyon yalnızca uygulama açılışında ve bağlantı değişiminde çalışıyordu | Senkronizasyon artık kuyruğa yeni kayıt eklendiğinde de başlıyor |
| Orta | İlçe geneli uyarılar ürünsüz tarlalara da bağlanıyordu | Uyarılar artık yalnızca üzerinde ürün olan tarlalara bağlanıyor |
| Düşük | Bazı formlarda yanlış para birimi simgesi; gelir sıfırken yanıltıcı oran; profilde eski rol işlemi referansı | Düzeltildi; mantığın değiştiği yerlere testler eklendi |

Bazı akışlar bu kayıtlı oturumun parçası değildi ve sonraki bir tura planlandı:

- gerçek cihazda hesap kurtarma;
- çevrimdışı kayıt;
- hesap izolasyonu;
- teşhis;
- öneriler;
- kurum paneli.
