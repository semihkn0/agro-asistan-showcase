# Özellikler

[English](../features.md) | **Türkçe**

Aşağıdaki özellikler private kaynak kodunda uygulanmıştır. Hangi özelliklerin kullanılabildiği kullanıcının rolüne bağlıdır.

## Çiftçi

- **Tarlalar:**
  - tarla ekleme, yeniden adlandırma ve arşivleme;
  - tarlanın bulunduğu ilçe için hava durumu.
- **ÇKS belgesinden aktarım:**
  - Çiftçi Kayıt Sistemi belgesinin fotoğrafı ya da PDF'i cihaz üzerinde Google ML Kit metin tanıma ile okunur;
  - ada/parsel numaraları, alan, ürün ve il/ilçe ayrıştırılır;
  - metin tanıma cihazda çalışır; belge OCR için bir sunucuya gönderilmez.
- **Ürünler ve işlemler:**
  - ürün yaşam döngüsü (büyüyor, hasatta);
  - türüne göre giderler;
  - tarla işlemleri;
  - hasat miktarı.
- **Kâr-zarar:**
  - tarla ve dönem bazında gelir, gider ve net sonuç;
  - sade dille içgörüler (örneğin geliri olmayan bir dönem yüzde olarak değil, "gelir kaydı yok" olarak bildirilir).
- **Pazara çıkarma:**
  - hasat, taban fiyatlı bir zincir partisi olur;
  - görünürlük herkese açık, yalnızca QR ya da kapalı olabilir.
- **Teklifler:**
  - kabul, ret ya da karşı teklif;
  - partinin bir payı olarak gösterilen kısmi satışlar.
- Her parti için **Ürün Yolculuğu ve QR kod**.
- Ana sayfada ve tarla ekranlarında **yapay zekâ önerileri**. Her önerinin, modelin ara değerlerini gösteren bir "Nasıl hesaplandı?" bölümü vardır.
- **Bitki hastalığı ön teşhisi:**
  - yaprak fotoğrafından yapılır;
  - sonuç ürünün geçmişine kaydedilir.

## Toptancı ve market

- **Pazar:** ilan edilen partilere göz atma ve imzalı teklif verme.
- **Teslim cevabı:**
  - süre içinde teslimi onaylama ya da reddetme;
  - sahiplik yalnızca onaydan sonra geçer.
- **Yeniden satış:**
  - satın alınan stoğu yeniden ilan etme;
  - marketler için **raf fiyatını** zincire bir adım olarak kaydetme.
- **Ticaret analizi:**
  - alışlar, satışlar, nakliye ve depo masrafları;
  - kalan stok;
  - kilo başına kalan tutar.

## Kurum

- **Kurum paneli:** ürün ve il bazında, tarla kapısından rafa fiyat göstergeleri.
  - Yalnızca herkese açık zincir kayıtlarından hesaplanır.
  - Yalnızca tamamlanmış satışlar sayılır. Hâlâ bekleyen ya da iptal edilen satışlar hesaba katılmaz.

## Tüketici (hesap gerekmez)

- **QR koddan açılan doğrulama sayfası:**
  - ürün bilgileri;
  - tarladan rafa zaman çizelgesi;
  - fiyatın zincir boyunca nasıl paylaştırıldığı;
  - tarayıcıda sözleşmeye karşı denetlenen "doğrulandı" sonucu.

## Hesap ve cüzdan

- **Telefon numarasıyla giriş.**
- **Cihaz üzerindeki cüzdan:** otomatik oluşturulur; kullanıcının yönetmesi gereken bir kurtarma ifadesi (seed phrase) yoktur.
- Telefonunu kaybeden kullanıcı için **hesap kurtarma**:
  - kullanıcı SMS ile doğrulama yapar;
  - bekleme süresinin sonunda yeni cüzdan zincirde eski cüzdanın yerini alır;
  - bu süre içinde eski cüzdan değişikliği iptal edebilir.
- **Anlık ve uygulama içi bildirimler:**
  - yeni teklifler;
  - onaylar;
  - teslim sonuçları;
  - teslim süreleri.
