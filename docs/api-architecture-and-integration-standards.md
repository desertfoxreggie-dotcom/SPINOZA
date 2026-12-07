SPINOZA — API Mimarisi ve Entegrasyon Standartları

Belge sürümü: 0.1
Durum: Taslak
Proje: SPINOZA

1. Amaç

Bu belge, SPINOZA platformunun uygulama programlama arayüzü (API) mimarisini, iletişim standartlarını, güvenlik kurallarını ve dış sistem entegrasyon ilkelerini tanımlar.

Amaç:

- Ön yüz ile sunucu arasında tutarlı iletişim sağlamak.
- API güvenliğini korumak.
- Modüllerin birbirinden bağımsız geliştirilebilmesini sağlamak.
- Yeni özelliklerin sisteme kontrollü biçimde eklenmesini kolaylaştırmak.
- Gelecekte farklı istemcilerin aynı altyapıyı kullanabilmesini sağlamak.

2. Temel mimari yaklaşım

SPINOZA, ilk aşamada modüler bir uygulama mimarisi kullanmalıdır.

Ana bileşenler:

1. Web arayüzü.
2. API katmanı.
3. Kimlik doğrulama ve yetkilendirme katmanı.
4. İş mantığı katmanı.
5. Veritabanı katmanı.
6. Dosya ve medya depolama katmanı.
7. Arka plan görevleri.
8. Günlükleme ve izleme sistemi.

İlk sürümde gereksiz mikroservis karmaşıklığından kaçınılmalıdır.

Modüller mantıksal olarak ayrılmalı, ancak başlangıçta tek bir uygulama içinde çalışabilmelidir.

3. API tasarım ilkeleri

API aşağıdaki ilkelere uymalıdır:

- Tutarlı isimlendirme.
- Açık istek ve yanıt şemaları.
- Standart HTTP durum kodları.
- Girdi doğrulama.
- Sunucu tarafında yetkilendirme.
- Hata yanıtlarında hassas bilgi vermeme.
- Sayfalama desteği.
- Filtreleme ve sıralama standartları.
- Geriye dönük uyumluluğun gözetilmesi.
- API sürüm yönetimi.

API sözleşmeleri koddan bağımsız biçimde belgelenmelidir.

4. İsimlendirme ve URL standardı

API yolları küçük harfli ve tutarlı olmalıdır.

Örnek temel adres:

"/api/v1/"

Örnek kaynak yolları:

- "/api/v1/users"
- "/api/v1/profiles"
- "/api/v1/literary-works"
- "/api/v1/scientific-publications"
- "/api/v1/comments"
- "/api/v1/communities"
- "/api/v1/notifications"
- "/api/v1/moderation"
- "/api/v1/reviews"

Kaynak adlarında tutarlı çoğul isimlendirme kullanılmalıdır.

5. HTTP yöntemleri

Yöntem| Kullanım
GET| Veri görüntüleme
POST| Yeni kaynak oluşturma veya işlem başlatma
PUT| Kaynağın tamamını değiştirme
PATCH| Kaynağın belirli alanlarını değiştirme
DELETE| Kaynağı silme veya silme sürecini başlatma

Her endpoint yalnızca tanımlı amacına uygun işlemleri kabul etmelidir.

6. Yanıt standartları

Başarılı yanıtlar tutarlı bir veri yapısı kullanmalıdır.

Örnek:

"{"data": {"id": "uuid", "title": "Örnek"}}"

Liste yanıtlarında:

- "data"
- "pagination"
- "meta"

gibi alanlar kullanılabilir.

Hata yanıtları standart bir yapıda olmalıdır.

Örnek:

"{"error": {"code": "VALIDATION_ERROR", "message": "Gönderilen bilgiler geçersiz.", "request_id": "uuid"}}"

Kullanıcıya gösterilen mesajlar anlaşılır olmalıdır.

Teknik hata ayrıntıları, parola, token, veritabanı bilgisi veya sunucu iç yapısı istemciye gönderilmemelidir.

7. HTTP durum kodları

Kod| Kullanım
200| Başarılı
201| Yeni kaynak oluşturuldu
202| İşlem kabul edildi
204| Başarılı, yanıt gövdesi yok
400| Geçersiz istek
401| Kimlik doğrulama gerekli
403| İşlem için yetki yok
404| Kaynak bulunamadı
409| Çakışma
422| Veri doğrulama hatası
429| İstek sınırı aşıldı
500| Sunucu hatası
503| Hizmet geçici olarak kullanılamıyor

Durum kodları gerçek işlem sonucuyla uyumlu olmalıdır.

8. Kimlik doğrulama

Kimlik doğrulama güvenilir ve bakımı sürdürülebilir bir sistem üzerinden yürütülmelidir.

Temel kurallar:

- Parolalar açık metin olarak saklanmamalıdır.
- Güvenilir parola özetleme algoritmaları kullanılmalıdır.
- Oturumlar güvenli biçimde yönetilmelidir.
- E-posta doğrulaması desteklenmelidir.
- Parola sıfırlama bağlantıları süreli ve tek kullanımlık olmalıdır.
- Oturum kapatıldığında ilgili erişim iptal edilmelidir.
- Kritik hesaplarda çok faktörlü kimlik doğrulama desteklenmelidir.

Kimlik doğrulama sağlayıcısının seçimi teknoloji yığını kararıyla birlikte kesinleştirilecektir.

9. Yetkilendirme

Her korumalı API isteğinde sunucu tarafında yetki kontrolü yapılmalıdır.

Kontrol edilecek unsurlar:

- Kullanıcının kimliği.
- Rolü.
- Açıkça tanımlanmış izinleri.
- Kaynağın sahibi.
- Kaynağın gizlilik durumu.
- İşlemin kapsamı.
- Hesabın aktif olup olmadığı.

İstemciden gelen rol veya izin bilgilerine güvenilmemelidir.

Kurucu rolü ve kritik yönetim işlemleri özel güvenlik kontrollerine tabi olmalıdır.

10. Veri doğrulama

API'ye gelen her veri sunucu tarafında doğrulanmalıdır.

Kontroller:

- Veri türü.
- Uzunluk.
- Zorunlu alanlar.
- İzin verilen değerler.
- Dosya türü ve boyutu.
- İlişkisel bütünlük.
- Kullanıcı yetkisi.
- Beklenmeyen alanlar.

Girdi doğrulama için ortak şemalar kullanılmalıdır.

11. Sayfalama ve listeleme

Büyük veri kümeleri tek yanıt içinde gönderilmemelidir.

Liste endpoint'leri:

- Sayfa veya imleç tabanlı sayfalama.
- Sonuç sınırı.
- Sıralama.
- Filtreleme.
- Toplam kayıt sayısı (uygun olduğunda)

özelliklerini desteklemelidir.

İstemcinin istediği sonuç sınırı sunucu tarafından üst sınırla kısıtlanmalıdır.

12. Arama API'si

Arama endpoint'leri aşağıdaki alanları destekleyebilir:

- Eser başlığı.
- Bilimsel yayın başlığı.
- Yazar.
- İçerik türü.
- Bilimsel alan.
- Dil.
- Yayın tarihi.
- Etiket.

Arama sonuçlarında özel taslaklar, özel mesajlar ve yetkisiz içerikler bulunmamalıdır.

Arama motoru seçimi ayrı teknik kararla kesinleştirilecektir.

13. Dosya ve belge entegrasyonu

Dosya yükleme özelliği etkinleştirilirse:

- Dosya türü izin listesi kullanılmalıdır.
- Dosya boyutu sınırlandırılmalıdır.
- Dosya uzantısına tek başına güvenilmemelidir.
- İçerik türü kontrol edilmelidir.
- Zararlı dosya taraması değerlendirilmelidir.
- Dosyalar güvenli depolama alanında tutulmalıdır.
- Dosya erişimi yetkilendirilmelidir.
- Dosyalar doğrudan çalıştırılabilir hâle getirilmemelidir.

İlk sürümde güvenli dosya depolama sağlanamıyorsa yükleme özelliği ertelenmelidir.

14. Hız sınırlaması

API kötüye kullanımı önlemek için hız sınırlaması uygulamalıdır.

Özellikle:

- Giriş denemeleri.
- Parola sıfırlama.
- Kayıt.
- Yorum gönderme.
- Mesaj gönderme.
- Yayın başvurusu.
- Arama.
- Dosya yükleme.

işlemleri ayrı sınırlandırılmalıdır.

Sınırlar kullanıcı, IP adresi ve işlem türüne göre belirlenebilir.

15. Güvenlik standartları

API aşağıdaki risklere karşı korunmalıdır:

- Yetkisiz erişim.
- Nesne düzeyinde yetki ihlali.
- Yetki yükseltme.
- SQL enjeksiyonu.
- XSS.
- CSRF.
- Kimlik doğrulama hataları.
- Oturum ele geçirme.
- İstek sahteciliği.
- Aşırı veri gönderimi.
- Hassas veri sızıntısı.
- Otomatik kötüye kullanım.

Güvenlik testleri düzenli olarak yapılmalıdır.

16. CORS ve tarayıcı güvenliği

CORS politikası yalnızca gerekli kaynaklara izin verecek şekilde yapılandırılmalıdır.

Kimlik bilgileri kullanılan isteklerde izin verilen kaynaklar açıkça tanımlanmalıdır.

Gereksiz "*" izinlerinden kaçınılmalıdır.

Tarayıcı güvenlik başlıkları uygulanmalıdır.

17. API sürüm yönetimi

İlk sürüm "/api/v1/" altında yayımlanacaktır.

Geriye dönük uyumluluğu bozan değişiklikler yeni API sürümü gerektirebilir.

Değişiklikler:

- Belgelenmeli.
- Test edilmeli.
- İstemciler üzerindeki etkisi değerlendirilmelidir.
- Eski sürümün kaldırılma takvimi açıklanmalıdır.

Gereksiz sürüm çoğaltılmamalıdır.

18. Dış entegrasyonlar

Harici servisler yalnızca gerekli olduğunda kullanılmalıdır.

Her entegrasyon için:

- Sağlayıcı ve amacı.
- Paylaşılan veri türleri.
- Yetki kapsamı.
- Ücret ve kullanım sınırları.
- Gizlilik etkisi.
- Hata durumları.
- Sağlayıcıdan ayrılma yöntemi.

belgelenmelidir.

API anahtarları ve gizli bilgiler kaynak koduna yazılmamalıdır.

19. Arka plan görevleri

Uzun süren işlemler gerektiğinde arka plan görevlerine aktarılabilir.

Örnekler:

- E-posta gönderimi.
- Bildirim dağıtımı.
- Büyük veri dışa aktarma.
- Dosya işleme.
- Arama dizini güncelleme.
- Yedekleme görevleri.

Görevler başarısız olduğunda tekrar deneme ve hata kaydı mekanizması bulunmalıdır.

Aynı işlemin yanlışlıkla birden fazla kez uygulanmasını önlemek için idempotency ilkeleri değerlendirilmelidir.

20. Günlükleme ve izleme

API işlemleri hata ayıklama ve güvenlik incelemesi için yeterli düzeyde kaydedilmelidir.

Kayıtlarda:

- İstek kimliği.
- İşlem türü.
- Zaman.
- Sonuç.
- Gerekli olduğunda kullanıcı kimliği.
- Hata kodu.

bulunabilir.

Parola, oturum belirteci, özel mesaj içeriği ve gereksiz kişisel veriler kaydedilmemelidir.

21. Performans ve ölçeklenebilirlik

API tasarımı aşağıdaki hedefleri gözetmelidir:

- Verimli veritabanı sorguları.
- Uygun indeksler.
- Sayfalama.
- Önbellekleme.
- Bağlantı havuzu yönetimi.
- Gereksiz veri aktarımının azaltılması.
- Uzun işlemlerin arka plana alınması.

Mimari 10.000'den fazla kayıtlı kullanıcı ve 500 eşzamanlı kullanıcı hedefi gözetilerek tasarlanmalıdır.

Bu değerler garanti edilmiş kapasite değildir. Gerçek kapasite yük testleriyle ölçülmelidir.

22. API belgeleri ve testleri

API belgeleri:

- Endpoint adreslerini.
- HTTP yöntemlerini.
- İstek şemalarını.
- Yanıt şemalarını.
- Yetki gereksinimlerini.
- Hata kodlarını.
- Örnek istekleri.

içermelidir.

OpenAPI standardı değerlendirilmelidir.

Otomatik testlerde başarılı, hatalı, yetkisiz ve sınır durumları kapsanmalıdır.

23. Teknoloji bağımsızlığı

API sözleşmeleri belirli bir barındırma veya kimlik doğrulama sağlayıcısına gereksiz biçimde bağımlı olmamalıdır.

Sağlayıcı değişikliği gerektiğinde iş mantığının tamamının yeniden yazılması önlenmelidir.

Veri erişimi ve dış servis entegrasyonları ayrı katmanlarda tutulmalıdır.

24. İlk sürüm kapsamı

İlk sürüm için öncelikli API alanları:

1. Kimlik doğrulama.
2. Kullanıcı profilleri.
3. Edebî eserler.
4. Bilimsel yayınlar.
5. Yayın başvuruları.
6. Moderasyon.
7. Temel arama.
8. Temel yorum işlemleri.
9. Yönetim ve yetki kontrolü.

Gelişmiş entegrasyonlar ve kapsamlı arka plan görevleri sonraki sürümlere bırakılabilir.

25. Son ilke

SPINOZA API'si güvenli, tutarlı, belgelenmiş, test edilebilir ve genişletilebilir olmalıdır.

Yeni bir özellik eklenirken güvenlik, gizlilik, veri bütünlüğü ve mevcut modüllerle uyumluluk korunmalıdır.