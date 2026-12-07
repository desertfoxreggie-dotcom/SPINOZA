SPINOZA — Yedekleme, Felaket Kurtarma ve İş Sürekliliği Planı

Belge sürümü: 0.1
Durum: Taslak
Proje: SPINOZA

1. Amaç

Bu belge, SPINOZA'nın verilerini ve hizmet sürekliliğini korumak için uygulanacak yedekleme, kurtarma ve kesinti yönetimi ilkelerini tanımlar.

Temel amaçlar:

- Veri kaybı riskini azaltmak.
- Kritik hizmetlerin kesinti süresini sınırlamak.
- Veritabanını güvenilir biçimde yedeklemek.
- Güvenlik olaylarından sonra sistemi kurtarabilmek.
- Platformun tek kişilik yönetim yapısında da sürdürülebilir olmasını sağlamak.

2. Korunacak varlıklar

Öncelikli korunacak veriler:

1. Kullanıcı hesapları ve profil bilgileri.
2. Edebî eserler.
3. Bilimsel yayınlar.
4. Yayın sürümleri ve değişiklik geçmişi.
5. Yorumlar ve topluluk verileri.
6. Moderasyon kararları.
7. Akademik hakemlik kayıtları.
8. Kullanıcı gizlilik tercihleri.
9. Platform ayarları.
10. Yönetim ve güvenlik kayıtları.
11. Dosyalar ve ekler.
12. Veritabanı şeması ve uygulama yapılandırmaları.

Parolalar ve erişim belirteçleri gibi hassas bilgiler yedeklerde de korunmalıdır.

3. Yedekleme ilkeleri

Yedekleme aşağıdaki ilkelere dayanmalıdır:

- Düzenli olmalıdır.
- Otomatikleştirilmelidir.
- Başarılı olup olmadığı kontrol edilmelidir.
- Geri yükleme testleri yapılmalıdır.
- Ana sistemden bağımsız bir kopya bulunmalıdır.
- Erişim yetkileri sınırlandırılmalıdır.
- Yedekler şifrelenmelidir.
- Saklama süreleri tanımlanmalıdır.

Yedek alınmış olması, verinin geri yüklenebileceği anlamına gelmez. Geri yükleme düzenli olarak test edilmelidir.

4. Yedekleme türleri

4.1 Veritabanı yedekleri

Veritabanı için:

- Düzenli tam yedekleme.
- Uygun altyapı destekliyorsa artımlı yedekleme.
- İşlem günlükleri veya zaman noktasına geri dönüş desteği.
- Yedek bütünlüğü kontrolü.

uygulanmalıdır.

4.2 Dosya yedekleri

Platformda dosya yükleme özelliği etkinleştirilirse:

- Dosyalar ayrı yedeklenmelidir.
- Dosya ve veritabanı ilişkileri korunmalıdır.
- Dosya kimlikleri ve erişim izinleri saklanmalıdır.
- Silinmiş dosyaların yedeklerdeki durumu tanımlanmalıdır.

4.3 Yapılandırma yedekleri

Aşağıdaki bilgiler güvenli biçimde korunmalıdır:

- Uygulama yapılandırmaları.
- Veritabanı şeması.
- Dağıtım ayarları.
- Güvenlik politikaları.
- Gerekli altyapı tanımları.

Gizli anahtarlar ve parolalar herkese açık GitHub deposuna konulmamalıdır.

5. Yedekleme sıklığı

Başlangıç için hedeflenen yedekleme takvimi:

Veri türü| Hedef sıklık
Veritabanı| Günlük
Kritik veritabanı değişiklikleri| Altyapı destekliyorsa daha sık
Kullanıcı dosyaları| Günlük
Yapılandırmalar| Her önemli değişiklikte
Güvenlik kayıtları| Düzenli ve ayrı saklama
Tam sistem yedeği| Haftalık veya uygun aralıklarla

Bu takvim, kullanılacak sağlayıcının ücretsiz planı ve teknik imkânları incelendikten sonra kesinleştirilmelidir.

6. Yedek saklama politikası

Yedekler için başlangıçta aşağıdaki saklama modeli değerlendirilecektir:

- Günlük yedekler: 7 gün.
- Haftalık yedekler: 4 hafta.
- Aylık yedekler: 3 ay.

Saklama süreleri depolama kapasitesi, maliyet, hukuki yükümlülükler ve veri koruma gereksinimlerine göre kesinleştirilecektir.

Gereksiz kişisel veri saklanmamalıdır.

7. Yedek güvenliği

Yedekleme altyapısı:

- Şifreleme kullanmalıdır.
- Ayrı erişim yetkileriyle korunmalıdır.
- Herkese açık erişime kapalı olmalıdır.
- Yedeklerin değiştirilmesine karşı koruma sağlamalıdır.
- Erişim işlemlerini kaydetmelidir.
- Güvenli anahtar yönetimine sahip olmalıdır.

Yedekleme anahtarları yedeklenen sistemle aynı tek erişim noktasına bağlı bırakılmamalıdır.

8. Kurtarma hedefleri

İlk aşamada aşağıdaki hedefler benimsenmektedir:

RPO — Kabul edilebilir veri kaybı süresi: En fazla 24 saat.

RTO — Hedeflenen hizmete dönüş süresi: Kritik hizmetler için 24 saat.

Bu değerler hedef niteliğindedir; gerçekçi olup olmadıkları seçilecek sağlayıcı, yedekleme sistemi ve kurtarma testleriyle doğrulanmalıdır.

Ücretsiz altyapı sağlayıcıları bu süreleri garanti etmeyebilir.

9. Felaket senaryoları

Aşağıdaki olaylar için kurtarma prosedürü hazırlanmalıdır:

- Veritabanının bozulması.
- Yanlışlıkla veri silinmesi.
- Sunucu veya barındırma sağlayıcısının çalışmaması.
- Hesap ele geçirilmesi.
- Fidye yazılımı veya zararlı yazılım saldırısı.
- Hatalı yazılım güncellemesi.
- Alan adı veya DNS sorunu.
- Depolama alanının dolması.
- Yönetim hesabının kaybedilmesi.
- Dış servis kesintisi.

Her senaryo için sorumluluk, ilk müdahale, kurtarma yöntemi ve doğrulama adımları belirlenmelidir.

10. Olay müdahale sırası

Büyük bir kesinti veya veri kaybında:

1. Olayın kapsamı belirlenir.
2. Etkilenen hizmetler güvenli hâle getirilir.
3. Gerekirse riskli erişimler geçici olarak kapatılır.
4. Son sağlam yedek belirlenir.
5. Kurtarma ortamı hazırlanır.
6. Yedek kontrollü biçimde geri yüklenir.
7. Veri bütünlüğü doğrulanır.
8. Yetkilendirme ve güvenlik kontrolleri yapılır.
9. Hizmet kademeli olarak açılır.
10. Olay raporu hazırlanır.

Güvenlik ihlali şüphesi varsa olayın kaynağı anlaşılmadan temiz olduğu doğrulanmamış yedekler kullanılmamalıdır.

11. Kurtarma testleri

Yedeklerin kullanılabilirliğini doğrulamak için:

- Düzenli geri yükleme testleri yapılmalıdır.
- Testler mümkün olduğunca üretim ortamından ayrı yürütülmelidir.
- Veritabanı ilişkileri kontrol edilmelidir.
- Dosya bağlantıları doğrulanmalıdır.
- Kullanıcı hesapları ve yayın sürümleri kontrol edilmelidir.
- Test sonuçları kaydedilmelidir.

Başlangıç hedefi üç ayda bir kurtarma testi yapmaktır.

12. İş sürekliliği

Platform kesinti yaşadığında kullanıcıların doğru bilgilendirilmesi gerekir.

Gerekli mekanizmalar:

- Hizmet durumu duyurusu.
- Bakım bildirimi.
- Kesinti açıklaması.
- Tahmini dönüş zamanı, yalnızca güvenilir biçimde biliniyorsa.
- Hizmet geri geldiğinde bilgilendirme.
- Veri kaybı yaşanmışsa şeffaf açıklama.

Kullanıcılara doğrulanmamış bilgi verilmemelidir.

13. Yönetim hesabının kurtarılması

Kurucu hesabı kritik öneme sahiptir.

Bu nedenle:

- Güvenli hesap kurtarma yöntemi hazırlanmalıdır.
- Kurtarma kodları güvenli yerde saklanmalıdır.
- Çok faktörlü kimlik doğrulama yedek yöntemi bulunmalıdır.
- Kurtarma bilgileri herkese açık depoda tutulmamalıdır.
- Hesap kurtarma işlemleri kayıt altına alınmalıdır.

Kurucu hesabının kaybedilmesi durumunda kullanılacak prosedür önceden test edilmelidir.

14. Sağlayıcı bağımlılığı ve taşınabilirlik

SPINOZA'nın tek bir barındırma sağlayıcısına bağımlılığı azaltılmalıdır.

Bunun için:

- Veritabanı dışa aktarma yöntemi belgelenmelidir.
- Standart veri biçimleri tercih edilmelidir.
- Uygulama yapılandırmaları ayrıştırılmalıdır.
- Dosyaların toplu dışa aktarımı desteklenmelidir.
- Alternatif sağlayıcıya geçiş planı hazırlanmalıdır.

Ücretsiz planların değişebileceği ve hizmetlerin durdurulabileceği hesaba katılmalıdır.

15. Tek kişilik operasyon modeli

Kurucu, başlangıçta operasyonların ana sorumlusudur.

Bu nedenle:

- Kurtarma adımları açık ve anlaşılır yazılmalıdır.
- Kritik işlemler kontrol listeleriyle yürütülmelidir.
- Acil erişim bilgileri güvenli biçimde saklanmalıdır.
- Otomatik yedekleme tercih edilmelidir.
- Manuel müdahale ihtiyacı azaltılmalıdır.
- Kurtarma işlemleri için önceden hazırlanmış prosedürler bulunmalıdır.

Kurucunun erişemediği bir durumda sistemin tamamen kurtarılamaz hâle gelmesini önlemek için güvenli hesap kurtarma seçenekleri değerlendirilmelidir.

16. İlk sürüm gereksinimleri

İlk sürüm yayınlanmadan önce:

- Otomatik veritabanı yedekleme yöntemi belirlenmelidir.
- Yedek saklama yeri tanımlanmalıdır.
- Yedek erişim izinleri sınırlandırılmalıdır.
- En az bir başarılı geri yükleme testi yapılmalıdır.
- Kritik yapılandırmalar korunmalıdır.
- Kurtarma adımları belgelenmelidir.
- Sağlayıcının yedekleme ve geri yükleme koşulları incelenmelidir.

17. Gözden geçirme

Bu belge:

- Altyapı sağlayıcısı değiştiğinde.
- Veritabanı mimarisi değiştiğinde.
- Yeni veri türleri eklendiğinde.
- Büyük bir kesinti yaşandığında.
- Kurtarma testinde sorun çıktığında.

yeniden değerlendirilmelidir.

18. Son ilke

SPINOZA için yedekleme, isteğe bağlı bir kolaylık değil, temel bir güvenlik ve sürdürülebilirlik gereksinimidir.

Bir sistemin güvenilirliği yalnızca sorunsuz çalışmasıyla değil, arıza yaşandığında verilerini koruyabilmesi ve yeniden çalışır hâle gelebilmesiyle ölçülür.