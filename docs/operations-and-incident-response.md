SPINOZA — Operasyon, Bakım ve Olay Müdahale Planı

Belge sürümü: 0.1
Durum: Taslak
Proje: SPINOZA

1. Amaç

Bu belgenin amacı SPINOZA'nın güvenilir biçimde işletilmesini, teknik bakımının yapılmasını ve beklenmeyen olaylara karşı hazırlıklı olmasını sağlamaktır.

Temel hedefler:

- Platformun erişilebilirliğini korumak.
- Veri kaybı riskini azaltmak.
- Güvenlik olaylarına hızlı müdahale etmek.
- Sistem değişikliklerini kontrollü yapmak.
- Yedekleme ve geri yükleme süreçlerini tanımlamak.
- Teknik sorunların kayıt altına alınmasını sağlamak.
- Düşük maliyetli ve sürdürülebilir işletim sağlamak.

2. Operasyon ilkeleri

SPINOZA'nın operasyonu şu ilkelere dayanacaktır:

1. Önce güvenlik, sonra hız.
2. Üretim ortamında kontrolsüz değişiklik yapılmaması.
3. Önemli işlemlerin kayıt altına alınması.
4. Yedeklerin düzenli doğrulanması.
5. Kullanıcı verilerinin korunması.
6. Kesinti ve hata durumlarında şeffaf iletişim.
7. Gereksiz hizmet ve maliyetlerden kaçınma.
8. Sağlayıcı bağımlılığını mümkün olduğunca azaltma.

3. Sistem ortamları

Platformda ortamların birbirinden ayrılması hedeflenmektedir.

Geliştirme ortamı

- Yeni özelliklerin hazırlanması.
- Kod değişiklikleri.
- Yerel veya geçici testler.
- Deneysel çalışmalar.

Test ortamı

- Otomatik testler.
- Entegrasyon testleri.
- Veritabanı migration testleri.
- Güvenlik kontrolleri.
- Performans testleri.

Üretim ortamı

- Gerçek kullanıcıların eriştiği sistem.
- Gerçek yayınlar ve hesaplar.
- Gerçek bildirimler.
- Üretim veritabanı.

Test verileri ve üretim verileri birbirinden ayrılmalıdır.

4. Dağıtım yönetimi

Her yeni sürüm kontrollü biçimde yayımlanmalıdır.

Önerilen süreç:

1. Değişiklik hazırlanır.
2. Kod gözden geçirilir.
3. Otomatik testler çalıştırılır.
4. Güvenlik kontrolleri yapılır.
5. Test ortamında doğrulama yapılır.
6. Gerekli yedekleme kontrol edilir.
7. Üretim dağıtımı gerçekleştirilir.
8. Sistem davranışı izlenir.

Kritik testler başarısızsa dağıtım yapılmamalıdır.

5. Sürüm yönetimi

Sürümler izlenebilir olmalıdır.

Önerilen sürüm biçimi:

"MAJOR.MINOR.PATCH"

Örnek:

- 0.1.0 — İlk geliştirme sürümü.
- 0.2.0 — Yeni özellikler.
- 0.2.1 — Hata düzeltmesi.
- 1.0.0 — İlk kararlı ana sürüm.

Önemli değişiklikler sürüm notlarında açıklanmalıdır.

6. Sistem izleme

Platformun temel bileşenleri düzenli olarak izlenmelidir.

İzlenecek alanlar:

- Web uygulamasının erişilebilirliği.
- API yanıt süreleri.
- HTTP hata oranları.
- Veritabanı bağlantıları.
- Veritabanı kapasitesi.
- Bellek ve işlemci kullanımı.
- Depolama kapasitesi.
- Arka plan görevleri.
- E-posta gönderimi.
- Güvenlik olayları.

İzleme sistemleri gereksiz kişisel veri toplamamalıdır.

7. Günlük kayıtları

Sistem günlükleri sorunların incelenmesini kolaylaştırmalıdır.

Kaydedilebilecek olaylar:

- Sistem başlangıcı.
- Dağıtım işlemleri.
- API hataları.
- Veritabanı hataları.
- Yetki değişiklikleri.
- Yönetici işlemleri.
- Güvenlik uyarıları.
- Kritik sistem değişiklikleri.

Parolalar, erişim tokenları, özel mesaj içerikleri ve gereksiz kişisel veriler günlüklerde tutulmamalıdır.

8. Yedekleme politikası

Veri yedekleme, platformun temel güvenlik gereksinimlerinden biridir.

Yedeklenecek veriler:

- Kullanıcı hesapları.
- Yayınlar.
- Yorumlar.
- Bilimsel çalışmalar.
- Kaynakçalar.
- İş birliği projeleri.
- Kullanıcı ayarları.
- Gerekli sistem yapılandırmaları.

Gizli anahtarlar ve erişim bilgileri yedekleme dosyalarına gelişigüzel eklenmemelidir.

9. Yedekleme sıklığı

Başlangıç için aşağıdaki hedefler değerlendirilecektir:

- Veritabanı günlük yedekleme.
- Kritik değişikliklerden önce ek yedek.
- Yapılandırma değişikliklerinden önce yedek.
- Düzenli yedek bütünlüğü kontrolü.

Gerçek yedekleme sıklığı veri değişim miktarı, sağlayıcı özellikleri ve kabul edilebilir veri kaybı süresine göre kesinleştirilmelidir.

10. Yedeklerin korunması

Yedekler:

- Yetkisiz erişime karşı korunmalıdır.
- Mümkünse şifrelenmelidir.
- Üretim ortamından bağımsız bir yerde tutulmalıdır.
- Erişim izinleri sınırlandırılmalıdır.
- Saklama süresi belirlenmelidir.
- Düzenli olarak geri yükleme testinden geçirilmelidir.

Tek bir sağlayıcıya ait tek yedek, yeterli felaket kurtarma stratejisi sayılmamalıdır.

11. Geri yükleme prosedürü

Veri kaybı veya sistem bozulması durumunda:

1. Sorunun kapsamı belirlenir.
2. Etkilenen işlemler durdurulur veya sınırlandırılır.
3. Mevcut durum korunur.
4. Uygun yedek seçilir.
5. Geri yükleme test ortamında denenir.
6. Veri bütünlüğü kontrol edilir.
7. Üretim geri yüklemesi gerçekleştirilir.
8. Kullanıcı işlemleri doğrulanır.
9. Sistem yeniden açılır.
10. Olay raporu hazırlanır.

Geri yükleme sırasında veri kaybı riski varsa kullanıcılar bilgilendirilmelidir.

12. RPO ve RTO hedefleri

Felaket kurtarma hedefleri tanımlanmalıdır.

RPO (Recovery Point Objective): Kabul edilebilir en yüksek veri kaybı süresidir.

RTO (Recovery Time Objective): Sistemin yeniden çalışır hâle gelmesi için hedeflenen süredir.

Başlangıç hedefleri:

- RPO: En fazla 24 saat.
- RTO: En fazla 24 saat.

Bu değerler ilk işletim aşamasında hedef olarak kabul edilir; gerçek sağlayıcı ve yedekleme kapasitesiyle doğrulanmalıdır.

İlerleyen aşamalarda daha kısa süreler değerlendirilebilir.

13. Kesinti yönetimi

Platforma erişim kesildiğinde:

1. Kesintinin kapsamı belirlenir.
2. Sağlayıcı durum sayfası kontrol edilir.
3. Uygulama ve veritabanı incelenir.
4. Son dağıtımlar değerlendirilir.
5. Sorun kaynağı belirlenir.
6. Güvenli çözüm uygulanır.
7. Erişim doğrulanır.
8. Gerekirse kullanıcı duyurusu yayımlanır.

Sorunun kaynağı bilinmeden rastgele üretim değişiklikleri yapılmamalıdır.

14. Güvenlik olayı müdahalesi

Olası güvenlik olayları:

- Yetkisiz hesap erişimi.
- Yönetici hesabının ele geçirilmesi.
- Veri sızıntısı.
- Şüpheli yönetici işlemleri.
- Zararlı dosya veya içerik.
- Kimlik doğrulama açığı.
- Veritabanına yetkisiz erişim.
- Gizli anahtarların açığa çıkması.

Müdahale sırası:

1. Olay tespit edilir.
2. Olayın kapsamı değerlendirilir.
3. Etkilenen erişimler sınırlandırılır.
4. Gerekirse oturumlar ve anahtarlar iptal edilir.
5. Kanıt niteliğindeki kayıtlar korunur.
6. Güvenlik açığı kapatılır.
7. Etkilenen sistemler doğrulanır.
8. Gerekli bildirimler yapılır.
9. Olay raporu hazırlanır.

15. Yönetici hesabı güvenliği

Kurucu hesabı platformun en kritik hesabıdır.

Koruma önlemleri:

- Güçlü ve benzersiz parola.
- İki aşamalı doğrulama.
- Güvenli oturum yönetimi.
- Kurtarma yöntemlerinin korunması.
- Şüpheli giriş uyarıları.
- Yönetici işlemlerinin kaydı.
- Gereksiz cihaz oturumlarının kapatılması.

Yönetici erişimi için yedek kurtarma yöntemi önceden hazırlanmalıdır.

16. Bağımlılık ve güncelleme yönetimi

Kullanılan yazılım paketleri düzenli incelenmelidir.

Kontroller:

- Güvenlik açıkları.
- Sürüm uyumluluğu.
- Güncelleme notları.
- Lisans koşulları.
- Bakımı bırakılmış paketler.
- Bilinen kötü amaçlı paketler.

Önemli güncellemeler önce test ortamında denenmelidir.

Gereksiz bağımlılıklar kullanılmamalıdır.

17. Veritabanı bakım işlemleri

Düzenli bakım kapsamında:

- Sorgu performansı incelenmelidir.
- Gereksiz indeksler değerlendirilmelidir.
- Yavaş sorgular tespit edilmelidir.
- Veritabanı kapasitesi izlenmelidir.
- Migration geçmişi korunmalıdır.
- Bağlantı sınırları kontrol edilmelidir.
- Veri bütünlüğü doğrulanmalıdır.

Üretim veritabanında doğrudan ve kontrolsüz düzenleme yapılmamalıdır.

18. Depolama yönetimi

Depolama alanı düzenli izlenmelidir.

Özellikle:

- Yayın ek dosyaları.
- Bilimsel PDF belgeleri.
- CSV dosyaları.
- Kod ekleri.
- Yedekler.
- Geçici dosyalar.

için kapasite ve saklama politikası belirlenmelidir.

Kullanıcı dosyaları erişim kontrolü olmadan herkese açık depolama alanlarında tutulmamalıdır.

19. Sağlayıcı bağımlılığı ve taşınabilirlik

Platformun tek bir hizmet sağlayıcısına aşırı bağımlı olması önlenmelidir.

Hedefler:

- Veritabanı dışa aktarma.
- Kullanıcı verilerini dışa aktarma.
- Dosyaların taşınabilmesi.
- Yapılandırmaların belgelenmesi.
- Açık standartların tercih edilmesi.
- Alternatif sağlayıcıların değerlendirilebilmesi.

Ücretsiz planların değişebileceği veya sona erebileceği hesaba katılmalıdır.

20. Maliyet ve kaynak yönetimi

SPINOZA ücretsiz ve reklamsız olma hedefini korumalıdır.

Düzenli kontrol edilecek alanlar:

- Barındırma maliyeti.
- Veritabanı kapasitesi.
- Depolama.
- Bant genişliği.
- E-posta hizmetleri.
- Yedekleme.
- İzleme hizmetleri.
- Alan adı ve diğer zorunlu giderler.

Ücretli bir hizmete geçiş zorunlu hâle gelirse kurucuya açık maliyet ve alternatif değerlendirmesi sunulmalıdır.

21. Olay sınıflandırması

Kritik olay

- Büyük veri kaybı.
- Hassas veri sızıntısı.
- Yönetici hesabının ele geçirilmesi.
- Platformun tamamen erişilemez olması.

Yüksek önem

- Ana modüllerin çalışmaması.
- Yetki sisteminin bozulması.
- Veritabanında ciddi sorun.
- Uzun süreli kesinti.

Orta önem

- Bazı özelliklerin çalışmaması.
- Performans düşüşü.
- Bildirim veya arama sorunları.

Düşük önem

- Küçük görsel hatalar.
- Kullanımı engellemeyen arayüz sorunları.
- Önemsiz teknik uyarılar.

22. Olay kayıtları ve raporlama

Her önemli olay için aşağıdaki bilgiler kaydedilmelidir:

- Olay numarası.
- Başlangıç zamanı.
- Tespit zamanı.
- Etkilenen sistem.
- Olay sınıfı.
- Olayın açıklaması.
- Etkilenen kullanıcılar.
- Uygulanan önlemler.
- Veri kaybı olup olmadığı.
- Çözüm zamanı.
- Tekrarını önleme planı.

Raporlarda gereksiz kişisel bilgiler bulunmamalıdır.

23. Kurucu operasyon sorumluluğu

Başlangıç aşamasında platformun teknik ve idari operasyonları kurucu tarafından yürütülecektir.

Kurucu:

- Dağıtımları kontrol eder.
- Yedekleme durumunu inceler.
- Kritik hataları takip eder.
- Güvenlik uyarılarını değerlendirir.
- Sağlayıcı hizmetlerini yönetir.
- Kullanıcı duyurularını yayımlar.
- Acil durum kararlarını verir.

İleride yetki devri yapılırsa verilen izinler sınırlandırılabilir ve geri alınabilir.

24. Kullanıcı iletişimi

Kesinti veya güvenlik olayı kullanıcıları etkiliyorsa uygun bir duyuru hazırlanmalıdır.

Duyuruda:

- Etkilenen özellikler.
- Sorunun genel açıklaması.
- Kullanıcının yapması gerekenler.
- Güncel durum.
- Çözüm süreci.

açıklanmalıdır.

Güvenlik nedeniyle paylaşılmaması gereken teknik ayrıntılar yayımlanmamalıdır.

25. Operasyon kontrol listesi

Günlük

- [ ] Kritik sistem uyarılarını kontrol et.
- [ ] Uygulama erişimini kontrol et.
- [ ] Kritik hata kayıtlarını incele.
- [ ] Güvenlik bildirimlerini değerlendir.

Haftalık

- [ ] Yedekleme durumunu kontrol et.
- [ ] Depolama kapasitesini incele.
- [ ] Hata kayıtlarını değerlendir.
- [ ] Bağımlılık güncellemelerini incele.

Aylık

- [ ] Geri yükleme testi yap.
- [ ] Erişim izinlerini gözden geçir.
- [ ] Yönetici güvenliğini kontrol et.
- [ ] Maliyet ve kaynak kullanımını incele.
- [ ] Operasyon belgelerini güncelle.

Bu sıklıklar başlangıç planıdır; otomasyon ve gerçek sistem kapasitesine göre yeniden düzenlenebilir.

26. Kesinleştirilecek konular

1. Gerçek barındırma sağlayıcısı.
2. Yedekleme hizmeti.
3. İzleme sistemi.
4. Olay bildirimi yöntemi.
5. Geri yükleme otomasyonu.
6. RPO ve RTO değerleri.
7. Günlük kayıtlarının saklama süresi.
8. Üretim dağıtım yöntemi.
9. Ücretsiz hizmet sınırları.
10. Felaket kurtarma tatbikatı sıklığı.

---

Önemli: Bu belge operasyon taslağıdır. Gerçek altyapı seçildikten sonra sağlayıcı özellikleri, güvenlik imkânları ve maliyetler doğrultusunda kesinleştirilecektir.