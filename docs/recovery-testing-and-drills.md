SPINOZA Yedekleme Doğrulama, Veri Kurtarma Testleri ve Felaket Tatbikatı Prosedürü

Belge sürümü: 0.1
Durum: Taslak
Belge sahibi: Reginald Rodion Özsoy
Proje: SPINOZA

1. Amaç

Bu belge, SPINOZA'nın yedeklerinin doğrulanmasını, veri kurtarma süreçlerinin test edilmesini ve olası felaket senaryolarına hazırlık yapılmasını düzenler.

Yedek alınmış olması tek başına verilerin kurtarılabileceğini kanıtlamaz. Bu nedenle yedeklerin kullanılabilirliği düzenli olarak sınanmalıdır.

2. Kapsam

Bu prosedür aşağıdaki sistemleri kapsar:

- Veritabanları.
- Kullanıcı hesapları ve profil bilgileri.
- Edebî ve bilimsel yayınlar.
- Yorumlar ve topluluk verileri.
- Özel mesajlar.
- Kullanıcı taslakları ve özel çalışma alanları.
- Yayın sürüm geçmişleri.
- Sistem yapılandırmaları.
- Gerekli dosyalar ve ekler.
- Yedekleme anahtarları ve kurtarma belgeleri.

Parolalar, erişim anahtarları ve diğer sırlar yedeklerle birlikte güvenli biçimde korunmalıdır.

3. Temel ilkeler

Kurtarma çalışmaları şu ilkelere dayanır:

- Veri bütünlüğünün korunması.
- Yedeklerin doğrulanması.
- Yetkisiz erişimin önlenmesi.
- Kurtarma işlemlerinin kayıt altına alınması.
- Gereksiz veri kopyalarının oluşturulmaması.
- Kullanıcı gizliliğinin korunması.
- Kurtarma sonrasında sistemin test edilmesi.

4. Yedek türleri

SPINOZA'nın altyapısına göre aşağıdaki yedek türleri değerlendirilebilir:

4.1. Tam yedek

Belirli bir zamandaki verilerin tamamını kapsar.

4.2. Artımlı yedek

Son yedekten sonra değişen verileri kaydeder.

4.3. Yapılandırma yedeği

Sistem ayarlarını, dağıtım yapılandırmalarını ve gerekli teknik bilgileri kapsar.

4.4. Dosya yedeği

Platformda izin verilen kullanıcı dosyalarını ve gerekli sistem dosyalarını kapsar.

Yedek kapsamı, gerçek altyapı ve veri saklama politikasıyla uyumlu olmalıdır.

5. Yedek bütünlüğü kontrolü

Yedekler yalnızca oluşturuldukları için güvenilir kabul edilmemelidir.

Kontroller mümkün olduğunda şunları içermelidir:

- Dosyanın okunabilir olması.
- Yedek boyutunun beklenen aralıkta olması.
- Kontrol toplamlarının doğrulanması.
- Veritabanı bütünlük kontrolleri.
- Eksik tablo veya kayıt kontrolü.
- Dosya ve metadata eşleşmesi.
- Şifreli yedeklerin açılabilirliğinin doğrulanması.

Başarısız doğrulama sonuçları kaydedilmeli ve incelenmelidir.

6. Kurtarma test ortamı

Kurtarma testleri mümkün olduğunca üretim ortamından ayrı bir ortamda yapılmalıdır.

Test ortamı:

- Gerçek kullanıcı hizmetlerini etkilememelidir.
- Üretim erişim anahtarlarını gereksiz yere içermemelidir.
- Özel kullanıcı verilerini korumalıdır.
- Test sonunda güvenli biçimde temizlenmelidir.
- Ağ erişimi ve yetkileri sınırlandırılmalıdır.

Gerçek kullanıcı verileri yerine anonimleştirilmiş test verileri tercih edilmelidir.

7. Kurtarma testi senaryoları

Aşağıdaki senaryolar ayrı ayrı test edilebilir:

7.1. Veritabanı kaybı

Veritabanının yedekten geri yüklenmesi ve kayıt bütünlüğünün kontrol edilmesi.

7.2. Yanlışlıkla silinen içerik

Bir yayın veya kullanıcının verisinin uygun yedekten kurtarılabilmesi.

7.3. Dosya depolama kaybı

Dosyaların ve bunlara ait kayıtların tutarlı biçimde geri yüklenmesi.

7.4. Hatalı güncelleme

Başarısız bir yazılım güncellemesinden önceki kararlı sürüme dönülmesi.

7.5. Hesap veya yetki ihlali

Ele geçirilmiş erişim bilgilerinin iptal edilmesi ve güvenli erişimin yeniden sağlanması.

7.6. Sağlayıcı kesintisi

Barındırma veya veritabanı sağlayıcısının hizmet verememesi durumunda uygulanacak alternatiflerin değerlendirilmesi.

8. Kurtarma hedefleri

İki temel ölçüt tanımlanır:

RPO (Recovery Point Objective): Kabul edilebilir en yüksek veri kaybı süresi.

RTO (Recovery Time Objective): Hizmetin yeniden çalışır hâle gelmesi için hedeflenen süre.

Bu değerler altyapı seçimi ve gerçek test sonuçlarıyla belirlenmelidir.

Başlangıçta herhangi bir RPO veya RTO değeri garanti edilmiş kabul edilmez.

9. Kurtarma işlemi

Bir kurtarma ihtiyacı oluştuğunda:

1. Olayın kapsamı belirlenir.
2. Etkilenen sistemler tespit edilir.
3. Gerekirse riskli erişimler durdurulur.
4. Uygun ve doğrulanmış yedek seçilir.
5. Kurtarma ortamı hazırlanır.
6. Yedek güvenli biçimde geri yüklenir.
7. Veri bütünlüğü kontrol edilir.
8. Kimlik doğrulama ve yetkilendirme test edilir.
9. Kritik kullanıcı işlevleri doğrulanır.
10. Hizmet kontrollü biçimde yeniden açılır.
11. İşlem kayıt altına alınır.

10. Felaket tatbikatları

Felaket tatbikatları, gerçek bir olay yaşanmadan önce kurtarma planlarının uygulanabilirliğini değerlendirmek için yapılır.

Tatbikatlarda:

- Veritabanı geri yükleme.
- Yedekten içerik kurtarma.
- Sağlayıcı değişikliği senaryosu.
- Yanlış yapılandırma düzeltme.
- Erişim anahtarı yenileme.
- Hizmetin yeniden başlatılması

gibi çalışmalar gerçekleştirilebilir.

Tatbikatlar üretim sistemine zarar vermeyecek şekilde planlanmalıdır.

11. Tatbikat kayıtları

Her tatbikat için mümkün olduğunda şu bilgiler kaydedilir:

- Tatbikat tarihi.
- Test edilen senaryo.
- Kullanılan yedek.
- Başlangıç ve bitiş zamanı.
- Kurtarma sonucu.
- Veri kaybı olup olmadığı.
- Tespit edilen sorunlar.
- Düzeltici faaliyetler.

Başarısız tatbikatlar gizlenmemeli; eksiklikler giderilmelidir.

12. Yedek güvenliği

Yedekler üretim verileri kadar dikkatli korunmalıdır.

- Yedekler mümkün olduğunda şifrelenmelidir.
- Erişim yetkileri sınırlandırılmalıdır.
- Yedekler herkese açık depolarda tutulmamalıdır.
- Anahtarlar yedekten ayrı ve güvenli yönetilmelidir.
- Gereksiz kopyalar silinmelidir.
- Saklama süreleri veri saklama politikasıyla uyumlu olmalıdır.

13. Üçüncü taraf sağlayıcılar

Harici yedekleme ve barındırma hizmetleri kullanılıyorsa:

- Yedekleme özellikleri doğrulanmalıdır.
- Ücretsiz plan sınırları incelenmelidir.
- Otomatik yedekleme olduğu varsayılmamalıdır.
- Sağlayıcı değişikliğinde veri dışa aktarma imkânı test edilmelidir.
- Hizmet koşullarındaki değişiklikler takip edilmelidir.

14. Test sonrası değerlendirme

Her kurtarma testi veya tatbikatından sonra:

- Başarılı işlemler belirlenir.
- Başarısız adımlar incelenir.
- Veri kaybı riskleri değerlendirilir.
- Belgeler güncellenir.
- Gerekli teknik düzeltmeler planlanır.
- Tekrar test ihtiyacı belirlenir.

15. Sorumluluk ve yetki

SPINOZA'nın kurucusu ve sahibi Reginald Rodion Özsoy, kurtarma politikasının ve tatbikat önceliklerinin belirlenmesinden sorumludur.

Teknik işlemler gerektiğinde yetkilendirilmiş kişilerce yürütülebilir.

Kurtarma işlemlerinde kullanıcı gizliliği, güvenlik ve yürürlükteki mevzuat gözetilmelidir.

16. Son ilke

Yedekleme sisteminin gerçek başarısı, verilerin gerektiğinde eksiksiz ve güvenli biçimde geri getirilebilmesiyle ölçülür.

SPINOZA, yalnızca veri saklamayı değil, veriyi güvenle kurtarabilmeyi de temel bir sorumluluk kabul eder.