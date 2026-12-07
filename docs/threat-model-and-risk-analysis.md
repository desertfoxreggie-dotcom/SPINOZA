SPINOZA — Tehdit Modeli ve Güvenlik Risk Analizi

Belge sürümü: 0.1
Durum: Taslak
Proje: SPINOZA

1. Amaç

Bu belge, SPINOZA platformunu tehdit edebilecek güvenlik risklerini belirler, olası saldırı senaryolarını değerlendirir ve riskleri azaltmak için uygulanması gereken önlemleri tanımlar.

Güvenlik yalnızca teknik bir özellik değildir. Kullanıcı hesapları, kişisel veriler, bilimsel yayınlar, edebî eserler, özel mesajlar ve yönetim yetkileri birlikte korunmalıdır.

2. Korunacak varlıklar

Aşağıdaki varlıklar güvenlik açısından kritik kabul edilir:

- Kullanıcı hesapları.
- Parola ve kimlik doğrulama bilgileri.
- Oturum belirteçleri.
- Kullanıcı profilleri.
- Özel mesajlar.
- Taslaklar ve özel notlar.
- Edebî eserler.
- Bilimsel çalışmalar.
- Yayın sürüm geçmişleri.
- Moderasyon kayıtları.
- Akademik hakemlik raporları.
- Veritabanı.
- Dosya depolama alanı.
- Yönetici ve kurucu hesapları.
- API anahtarları ve gizli yapılandırmalar.
- Yedekler.
- Güvenlik ve işlem kayıtları.

3. Güvenlik hedefleri

SPINOZA aşağıdaki güvenlik hedeflerini benimser:

1. Gizlilik: Yetkisiz kişiler özel verilere erişememelidir.
2. Bütünlük: Veriler izinsiz değiştirilememeli veya bozulmamalıdır.
3. Erişilebilirlik: Platform ve veriler gerektiğinde kullanılabilir olmalıdır.
4. Kimlik doğrulama: Kullanıcıların kimliği güvenli biçimde doğrulanmalıdır.
5. Yetkilendirme: Her kullanıcı yalnızca izin verilen işlemleri yapabilmelidir.
6. İzlenebilirlik: Kritik işlemler denetlenebilir olmalıdır.
7. Kurtarılabilirlik: Veri kaybı ve hizmet kesintisi durumunda geri dönüş mümkün olmalıdır.

4. Tehdit aktörleri

Değerlendirilecek tehdit aktörleri:

- Otomatik botlar.
- Spam gönderen hesaplar.
- Kötü niyetli kullanıcılar.
- Hesap ele geçirmeye çalışan kişiler.
- Yetkilerini kötüye kullanan kullanıcılar.
- Ele geçirilmiş yönetici hesapları.
- Zararlı dosya yükleyen kişiler.
- Dış saldırganlar.
- Hizmet sağlayıcı kaynaklı riskler.
- Yazılım tedarik zincirindeki güvenlik açıkları.

Tehdit aktörlerinin beceri ve amaçları farklı olabileceğinden tek bir savunma yöntemi yeterli kabul edilmemelidir.

5. Risk değerlendirme yöntemi

Her risk iki temel ölçüte göre değerlendirilir:

- Olasılık: Riskin gerçekleşme ihtimali.
- Etki: Gerçekleştiğinde oluşturacağı zarar.

Risk seviyeleri:

- Düşük.
- Orta.
- Yüksek.
- Kritik.

Bir riskin seviyesi, teknik değişiklikler, yeni tehditler ve gerçek olaylar doğrultusunda yeniden değerlendirilmelidir.

6. Kimlik doğrulama saldırıları

Riskler

- Parola tahmin saldırıları.
- Kimlik bilgisi doldurma saldırıları.
- Hesap ele geçirme.
- Oturum çalma.
- Parola sıfırlama mekanizmasının kötüye kullanılması.
- E-posta doğrulama bağlantılarının kötüye kullanılması.

Önlemler

- Güçlü parola politikası.
- Güvenli parola saklama veya güvenilir kimlik sağlayıcısı kullanımı.
- Giriş denemelerine hız sınırı.
- Şüpheli giriş tespiti.
- Güvenli oturum çerezleri.
- Oturum yenileme ve iptal mekanizması.
- Parola sıfırlamada süreli ve tek kullanımlık belirteçler.
- Yönetici hesaplarında iki aşamalı doğrulama.
- Kritik işlemlerde yeniden kimlik doğrulama.

7. Yetki yükseltme ve erişim kontrolü

Riskler

- Normal kullanıcının yönetici işlemi yapması.
- Moderatörün yetkisini aşması.
- Başka kullanıcının özel verilerine erişilmesi.
- Topluluk yöneticisinin platform genelinde yetki kazanması.
- API üzerinden yetkisiz işlem yapılması.
- Kurucu hesabı veya yetkisinin ele geçirilmesi.

Önlemler

- Yetki kontrolleri sunucu tarafında uygulanmalıdır.
- Her API isteğinde kaynak sahipliği ve rol kontrol edilmelidir.
- Kullanıcı tarafından gönderilen rol bilgisine güvenilmemelidir.
- Kurucu yetkisi güvenli biçimde korunmalıdır.
- Yetki değişiklikleri kayıt altına alınmalıdır.
- Normal kullanıcılar kendi yetkilerini yükseltememelidir.
- Topluluk rolleri platform yönetim yetkisi sağlamamalıdır.
- Yetki testleri otomatikleştirilmelidir.

8. Enjeksiyon ve zararlı girdi saldırıları

Riskler

- SQL enjeksiyonu.
- Zararlı HTML ve JavaScript.
- Siteler arası betik çalıştırma (XSS).
- Komut enjeksiyonu.
- Dosya adı ve yol manipülasyonu.
- Hatalı veya beklenmeyen veri gönderimi.

Önlemler

- Parametreli veritabanı sorguları.
- Sunucu tarafı girdi doğrulama.
- Güvenli çıktı kodlama.
- Güvenilir HTML temizleme yöntemi.
- İçerik Güvenlik Politikası (CSP).
- Dosya adı ve türü doğrulama.
- Gereksiz sunucu hata ayrıntılarının kullanıcıya gösterilmemesi.
- Güvenilmeyen içeriğin doğrudan çalıştırılmaması.

9. Siteler arası istek sahteciliği ve oturum güvenliği

Riskler

- CSRF saldırıları.
- Oturum sabitleme.
- Oturum belirtecinin çalınması.
- Güvenli olmayan çerez ayarları.

Önlemler

- CSRF koruması.
- Uygun SameSite çerez ayarı.
- HTTPS zorunluluğu.
- Secure ve HttpOnly çerez özellikleri.
- Oturum belirteçlerinin güvenli yenilenmesi.
- Çıkışta oturumun geçersiz kılınması.
- Kritik işlemlerde ek doğrulama.

10. Özel veri ve gizlilik ihlalleri

Riskler

- Özel mesajların açığa çıkması.
- Taslakların herkese açık olması.
- Özel profillerin yanlışlıkla görünmesi.
- Hakem kimliklerinin ifşa edilmesi.
- Kullanıcı verilerinin gereksiz toplanması.
- Yedeklerdeki verilerin korunmaması.
- Arama motorlarının özel içerikleri indekslemesi.

Önlemler

- Varsayılan olarak özel çalışma alanları.
- Sunucu tarafında erişim kontrolü.
- Özel içeriklerin arama indeksine alınmaması.
- Hassas verilerin gereksiz yere saklanmaması.
- Veritabanı ve yedek erişiminin sınırlandırılması.
- Gizlilik ayarlarının sunucu tarafında uygulanması.
- Özel mesajların yönetici erişimi ve hukuki gereklilikleri açıkça tanımlanmalıdır.
- Günlük kayıtlarına mesaj içerikleri ve parolalar yazılmamalıdır.

11. Dosya yükleme tehditleri

İlk sürümde dosya yükleme ertelenebilir. Açılması durumunda aşağıdaki önlemler zorunludur:

- İzin verilen dosya türlerinin listelenmesi.
- Dosya uzantısı ve gerçek içerik türünün kontrol edilmesi.
- Dosya boyutu sınırları.
- Zararlı dosya taraması.
- Güvenli dosya adlandırma.
- Dosyaların çalıştırılabilir konumlarda tutulmaması.
- Yetkilendirilmiş indirme.
- Dosya saklama süresi ve silme politikası.
- Gerektiğinde indirme hız sınırı.

12. Spam ve otomatik kötüye kullanım

Riskler

- Sahte hesap oluşturma.
- Otomatik yorum ve mesaj gönderimi.
- Beğeni ve takip manipülasyonu.
- Yayın başvurusu kuyruğunun doldurulması.
- Arama ve API kaynaklarının tüketilmesi.

Önlemler

- İşlem bazlı hız sınırlaması.
- E-posta doğrulaması.
- Şüpheli davranış tespiti.
- Kademeli hesap kısıtlamaları.
- Raporlama ve engelleme araçları.
- Gerekli durumlarda insan denetimi.
- Aşırı kullanımın izlenmesi.

13. Hizmet engelleme ve kaynak tüketimi

Riskler

- DDoS saldırıları.
- Aşırı API isteği.
- Pahalı veritabanı sorguları.
- Büyük içerik gönderimleri.
- Arama sisteminin kötüye kullanılması.
- Ücretsiz hizmet limitlerinin tüketilmesi.

Önlemler

- Uygun hız sınırlaması.
- Trafik filtreleme.
- Sayfalama.
- Sorgu süre sınırları.
- Veritabanı indeksleri.
- Önbellekleme.
- İstek ve dosya boyutu sınırları.
- Trafik ve kapasite izleme.
- Hizmet sağlayıcı korumalarının değerlendirilmesi.

Ücretsiz altyapının sınırları aşılırsa platform güvenli ve kontrollü biçimde kısıtlanabilmelidir.

14. Veritabanı ve veri bütünlüğü riskleri

Riskler

- Yetkisiz veri değişikliği.
- Yanlış veritabanı göçü.
- Veri silinmesi.
- Bozuk yedek.
- Yetkisiz dışa aktarma.
- Veritabanı hesabının ele geçirilmesi.

Önlemler

- En az ayrıcalık ilkesi.
- İşlem bütünlüğü.
- Yedekleme ve geri yükleme testleri.
- Kontrollü şema değişiklikleri.
- Kritik işlemlerde denetim kayıtları.
- Veritabanı erişim bilgilerinin gizli tutulması.
- Üretim ve test ortamlarının ayrılması.
- Düzenli veri bütünlüğü kontrolleri.

15. Tedarik zinciri ve bağımlılık güvenliği

Riskler

- Güvenlik açığı bulunan kütüphaneler.
- Ele geçirilmiş paketler.
- Bakımı bırakılmış bağımlılıklar.
- Zararlı güncellemeler.
- Güvensiz yapılandırmalar.

Önlemler

- Bağımlılıkların düzenli denetlenmesi.
- Sürüm sabitleme ve kontrollü güncelleme.
- Güvenilir paket kaynakları.
- Kullanılmayan bağımlılıkların kaldırılması.
- Güvenlik duyurularının takip edilmesi.
- Otomatik bağımlılık taraması.
- Kritik güncellemelerin test edilmesi.

16. Kurucu ve yönetici hesabı tehditleri

Kurucu hesabı platformun en kritik hesaplarından biridir.

Riskler

- Hesap ele geçirilmesi.
- Yetki kaybı.
- Kurtarma yönteminin ele geçirilmesi.
- Yönetici oturumunun kötüye kullanılması.
- Yetkisiz yetki devri.

Önlemler

- İki aşamalı doğrulama.
- Güvenli kurtarma yöntemi.
- Yönetici oturumlarının izlenmesi.
- Kritik işlemlerde yeniden doğrulama.
- Yetki değişikliklerinin kayıt altına alınması.
- Kurucu hesabı için özel güvenlik kontrolleri.
- Kurtarma planının düzenli test edilmesi.

Kurucu yetkisinin teknik olarak korunması, yalnızca arayüzde gizli bir seçenek bulunmasına dayandırılmamalıdır.

17. Bilimsel yayın ve hakemlik güvenliği

Riskler

- Hakem kimliğinin ifşa edilmesi.
- Başkasının çalışmasının izinsiz değiştirilmesi.
- Sahte kaynak ve yazar bilgileri.
- Yayın geçmişinin manipüle edilmesi.
- Yetkisiz düzeltme veya geri çekme.
- Gizli hakem raporlarının açığa çıkması.

Önlemler

- Yayın sürümlerinin korunması.
- Değişiklik geçmişi.
- Hakem raporlarına sınırlı erişim.
- Yazar ve hakem yetkilerinin ayrılması.
- Yayın kararlarının kayıt altına alınması.
- Kaynak doğrulama durumunun açık gösterilmesi.
- Yetkisiz yayın değişikliklerinin engellenmesi.

18. Yedekleme ve felaket kurtarma

Riskler

- Veri merkezi kesintisi.
- Veritabanı bozulması.
- Yanlışlıkla silme.
- Fidye yazılımı veya hesap ele geçirilmesi.
- Yedeklerin de kaybedilmesi.

Önlemler

- Düzenli yedekleme.
- Yedeklere sınırlı erişim.
- Mümkünse ayrı bir konumda yedek.
- Geri yükleme testleri.
- Yedek saklama süresinin belirlenmesi.
- Kritik olaylar için kurtarma prosedürü.
- Yedeklerin gizliliğinin ve bütünlüğünün korunması.

Yedekleme yapılması tek başına yeterli değildir; geri yükleme başarısı düzenli olarak doğrulanmalıdır.

19. Güvenlik olaylarına müdahale

Bir güvenlik olayı tespit edildiğinde:

1. Olayın kapsamı belirlenir.
2. Etkilenen sistem veya hesap sınırlandırılır.
3. Gerekli erişim bilgileri yenilenir.
4. Delil niteliğindeki kayıtlar korunur.
5. Veri ihlali olup olmadığı değerlendirilir.
6. Gerekli hukuki bildirim yükümlülükleri incelenir.
7. Sistem güvenli hâle getirilir.
8. Hizmet kontrollü biçimde yeniden açılır.
9. Olay sonrası değerlendirme yapılır.
10. Tekrarını önleyecek önlemler uygulanır.

20. Güvenlik testleri

Geliştirme sürecinde şu testler yapılmalıdır:

- Kimlik doğrulama testleri.
- Yetkilendirme testleri.
- Oturum güvenliği testleri.
- Girdi doğrulama testleri.
- XSS ve CSRF testleri.
- SQL enjeksiyonu kontrolleri.
- Dosya yükleme testleri.
- API hız sınırı testleri.
- Gizlilik ve veri erişim testleri.
- Yedekleme ve geri yükleme testleri.
- Bağımlılık güvenliği taraması.
- Mobil tarayıcı güvenlik kontrolleri.

Testler gerçek kullanıcı verileri yerine kontrollü test verileriyle yürütülmelidir.

21. Risk kayıt tablosu

Risk| Başlangıç önceliği| Temel önlem
Kurucu hesabının ele geçirilmesi| Kritik| Güçlü kimlik doğrulama ve kurtarma
Yetkisiz yönetici erişimi| Kritik| Sunucu tarafı yetki kontrolü
Özel verilerin açığa çıkması| Kritik| Erişim denetimi ve gizlilik testleri
SQL enjeksiyonu| Yüksek| Parametreli sorgular
XSS| Yüksek| Girdi temizleme ve çıktı kodlama
Hesap ele geçirme| Yüksek| Hız sınırı ve güvenli oturum
Veritabanı kaybı| Kritik| Yedekleme ve geri yükleme
Spam ve bot saldırıları| Orta| Hız sınırlaması ve izleme
Hizmet engelleme| Yüksek| Trafik koruması ve kaynak sınırları
Zararlı dosya yükleme| Yüksek| Dosya doğrulama ve tarama
Bağımlılık açığı| Yüksek| Düzenli güvenlik taraması
Hakem gizliliği ihlali| Yüksek| Rol bazlı erişim

Bu seviyeler başlangıç değerlendirmesidir. Uygulama ve test sonuçlarıyla güncellenmelidir.

22. Güvenlik sorumluluğu

Kurucu, platformun güvenlik politikasının ve önceliklerinin nihai sahibidir.

Teknik güvenlik kontrolleri, uygulamanın geliştirilmesinden ve işletilmesinden sorumlu sistemler üzerinde uygulanmalıdır.

Yetki verilen kişiler yalnızca kendi görev alanlarında işlem yapabilir.

Güvenlik olayları gizlenmemeli; etkilenen kullanıcıların hakları ve yasal bildirim yükümlülükleri gözetilmelidir.

23. Belgenin güncellenmesi

Bu tehdit modeli:

- Yeni özellik eklendiğinde.
- Yeni veri türü işlendiğinde.
- Teknoloji sağlayıcısı değiştiğinde.
- Yeni saldırı türü ortaya çıktığında.
- Güvenlik olayı yaşandığında.
- Önemli mimari değişiklik yapıldığında.

yeniden değerlendirilmelidir.

24. Son ilke

SPINOZA'da güvenlik, sonradan eklenecek bir seçenek değil, bütün mimarinin temel gerekliliğidir.

Hiçbir sistemin tamamen saldırılamaz olduğu varsayılmamalıdır. Amaç; riskleri azaltmak, saldırıları erken tespit etmek, etkilerini sınırlamak ve güvenli biçimde kurtulabilmektir.