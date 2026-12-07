SPINOZA — Güvenlik ve Veri Bütünlüğü Mimarisi

Belge sürümü: 0.1
Durum: Taslak
İlgili belge: "docs/database-design.md"

1. Amaç

Bu belge SPINOZA platformunun hesap güvenliğini, yönetim yetkilerini, kişisel verilerin korunmasını, içerik güvenliğini ve veri bütünlüğünü tanımlar.

Temel hedefler:

- Yetkisiz erişimi engellemek.
- Kullanıcı hesaplarını korumak.
- Kurucu yetkisini güvenli biçimde muhafaza etmek.
- Özel verilerin gizliliğini sağlamak.
- Yönetim işlemlerini denetlenebilir kılmak.
- Veri kaybı ve sistem ihlali risklerini azaltmak.

2. Yetkilendirme sistemi

2.1 Temel ilkeler

- Her işlem için sunucu tarafında yetki kontrolü yapılacaktır.
- Varsayılan yaklaşım erişimi reddetmek olacaktır.
- Kullanıcının tarayıcı veya uygulama arayüzünde gördüğü yetkiler güvenlik kanıtı sayılmayacaktır.
- İzinler merkezi bir sistem üzerinden yönetilecektir.
- Kullanıcılar kendi rollerini veya izinlerini değiştiremeyecektir.
- Yetki kontrolleri yalnızca arayüzde değil, API ve veritabanı erişim katmanında da uygulanacaktır.

2.2 Kurucu yetkisi

SPINOZA'nın kurucusu platformun en üst yöneticisidir.

Kurucunun yetkileri:

- Yönetici atamak ve görevden almak.
- Moderatör atamak ve görevden almak.
- Rol ve izinleri değiştirmek.
- Platform politikalarını belirlemek.
- Yayın ve moderasyon süreçlerine ilişkin nihai yönetim kararlarını vermek.
- Toplulukların yönetim kurallarını belirlemek.
- Platformun teknik ve operasyonel ayarlarını yönetmek.
- Diğer yönetim yetkilerini devretmek veya geri almak.

Kurucu istemediği sürece başka bir kişinin yönetim yetkisi kazanması mümkün olmayacaktır.

Alt yöneticiler kurucunun yetkilerini iptal edemeyecek, değiştiremeyecek veya kendilerine aktaramayacaktır.

2.3 Kurucu hesabının korunması

- Kurucu hesabı için çok faktörlü kimlik doğrulama zorunlu olacaktır.
- Güçlü ve benzersiz parola kullanılacaktır.
- Yeni cihaz ve şüpheli girişler denetlenecektir.
- Aktif oturumlar görüntülenebilecek ve iptal edilebilecektir.
- Hesap kurtarma süreci ayrıca güvence altına alınacaktır.
- Kurucu yetkileri sıradan bir kullanıcı rolüyle değiştirilemeyecektir.
- Kurucu hesabının ilk oluşturulması güvenli bir kurulum işlemiyle gerçekleştirilecektir.
- Kurucu hesabı için güvenli kurtarma yöntemi belirlenmeden sistem üretim ortamına açılmayacaktır.

Kurucu yetkisi, yazılımın güvenlik kontrollerini veya yürürlükteki hukuki yükümlülükleri ortadan kaldırmaz.

2.4 Yetki devri

- Yetki devri açıkça tanımlanacaktır.
- Her devredilen yetkinin kapsamı belli olacaktır.
- Süreli yetki verilebilecektir.
- Kurucu devredilmiş yetkiyi geri alabilecektir.
- Yetki atamaları kayıt altına alınacaktır.
- Topluluk yöneticiliği platform yöneticiliği anlamına gelmeyecektir.

3. Kimlik doğrulama

- Kimlik doğrulama güvenilir bir sağlayıcı üzerinden gerçekleştirilecektir.
- Harici sağlayıcı kullanıldığında parola özeti gereksiz yere SPINOZA veritabanında tutulmayacaktır.
- E-posta doğrulaması uygulanacaktır.
- Güçlü parola politikası desteklenecektir.
- Çok faktörlü kimlik doğrulama desteklenecektir.
- Oturumlar güvenli biçimde yönetilecektir.
- Hesap kurtarma bağlantıları süreli ve tek kullanımlık olacaktır.
- Kullanıcı hesabı silindiğinde ilgili erişim yetkileri iptal edilecektir.

4. Oturum ve cihaz güvenliği

- Oturum belirteçleri güvenli biçimde saklanacaktır.
- Tarayıcı tabanlı oturumlarda uygun güvenli çerez ayarları kullanılacaktır.
- Oturum süresi sınırlı olacaktır.
- Kullanıcı bütün oturumlarını sonlandırabilecektir.
- Parola veya kritik güvenlik ayarları değiştiğinde oturumların yeniden doğrulanması istenebilecektir.
- Şüpheli oturumlar için ek doğrulama uygulanabilecektir.
- Süresi dolmuş oturumlar geçersiz sayılacaktır.

5. Kişisel verilerin korunması

5.1 Veri minimizasyonu

Yalnızca hizmetin çalışması için gerekli kişisel veriler toplanacaktır.

- Gerçek isim zorunlu olmayacaktır.
- Takma isim kullanılabilecektir.
- Telefon numarası zorunlu olmayacaktır.
- Gereksiz doğum tarihi ve kimlik bilgileri toplanmayacaktır.
- Profil görünürlüğü kullanıcı tarafından yönetilebilecektir.
- Özel notlar ve taslaklar varsayılan olarak gizli olacaktır.

5.2 Erişim sınırları

- Kullanıcılar başka kişilerin özel notlarını göremeyecektir.
- Taslaklar yalnızca yetkili kullanıcı tarafından erişilebilir olacaktır.
- Özel mesajlar herkese açık olmayacaktır.
- Yönetim erişimleri görev ve amaçla sınırlı olacaktır.
- Kişisel veriler gereksiz biçimde üçüncü taraflarla paylaşılmayacaktır.

5.3 Veri silme

- Kullanıcı hesabını silme talebinde bulunabilecektir.
- Silme öncesinde veri dışa aktarma imkânı sağlanacaktır.
- Planlanan hesap kurtarma süresi 30 gün olacaktır.
- Süre sonunda silinmesi gereken veriler silinecek veya anonimleştirilecektir.
- Yasal saklama zorunluluğu bulunan kayıtlar ilgili mevzuata uygun biçimde tutulacaktır.
- Yedeklerdeki silinmiş veriler belirlenen yedek saklama süresi sonunda temizlenecektir.

6. Özel mesaj güvenliği

- Mesajlara yalnızca konuşmanın yetkili katılımcıları erişebilecektir.
- Kullanıcılar diğer kullanıcıları engelleyebilecektir.
- Mesaj istekleri yönetilebilecektir.
- Kullanıcılar mesajlaşmayı kapatabilecektir.
- Okundu bilgisi tercihe bağlı olacaktır.
- Grup mesajlaşması ilk sürümde bulunmayacaktır.
- Reşit olmayan kullanıcıların korunmasına yönelik mesajlaşma kısıtları uygulanacaktır.
- Yetişkin kullanıcılarla reşit olmayan kullanıcılar arasında özel mesajlaşma yasaklanacaktır.
- Mesaj silme ve saklama kuralları ayrıca belirlenecektir.

7. Yayın ve moderasyon güvenliği

- Edebî eserler moderatör onayı olmadan yayımlanmayacaktır.
- Bilimsel yayınlar moderatör onayı olmadan yayımlanmayacaktır.
- Akademik hakem değerlendirmesi moderasyondan ayrı tutulacaktır.
- Moderasyon kararları gerekçeleriyle kaydedilecektir.
- Kullanıcılar kararlar hakkında itiraz edebilecektir.
- Yetkisiz kişiler moderasyon kayıtlarını değiştiremeyecektir.
- Yayın sürümleri ve önemli değişiklikler korunacaktır.
- Düzeltme, geri çekme ve yayından kaldırma işlemleri kayıt altına alınacaktır.

8. Veritabanı güvenliği

- Veritabanına doğrudan herkese açık erişim verilmeyecektir.
- Uygulama ile veritabanı arasındaki bağlantılar güvenli olacaktır.
- Veritabanı kullanıcılarına yalnızca ihtiyaç duydukları izinler verilecektir.
- SQL sorguları güvenli parametrelerle çalıştırılacaktır.
- Kullanıcı girdileri doğrulanacaktır.
- Veritabanı şeması değişiklikleri sürümlenecektir.
- Kritik ilişkiler yabancı anahtar ve kısıtlarla korunacaktır.
- Üretim verileri test ortamlarında gereksiz yere kullanılmayacaktır.

8.1 Satır düzeyinde erişim

PostgreSQL kullanılması hâlinde uygun tablolarda Row Level Security (RLS) değerlendirilecektir.

RLS politikaları en az şu alanları kapsayacaktır:

- Özel notlar.
- Taslak yayınlar.
- Özel okuma listeleri.
- Özel mesajlar.
- Kullanıcıya özel bildirimler.
- Kişisel çalışma alanı verileri.

RLS tek güvenlik katmanı olarak kabul edilmeyecek; sunucu tarafı yetki kontrolleriyle birlikte uygulanacaktır.

9. Dosya ve içerik güvenliği

İlk sürümde genel amaçlı dosya yükleme özelliği zorunlu değildir.

Dosya yükleme etkinleştirilirse:

- Dosya türü kontrol edilecektir.
- Dosya boyutu sınırlandırılacaktır.
- Dosya adları güvenli biçimde işlenecektir.
- Zararlı dosyalar için tarama uygulanacaktır.
- Dosyalar doğrudan çalıştırılabilir içerik olarak sunulmayacaktır.
- Özel dosyalara erişim yetkilendirilecektir.
- Yüklenen dosyalar uygulama kodundan ayrı depolanacaktır.

10. Denetim kayıtları

Aşağıdaki işlemler denetim kayıtlarına alınacaktır:

- Yönetici atanması ve görevden alınması.
- Rol ve izin değişiklikleri.
- Kurucu hesabıyla gerçekleştirilen kritik işlemler.
- Moderasyon kararları.
- Yayın silme ve geri çekme işlemleri.
- Güvenlik ayarı değişiklikleri.
- Hesap kurtarma işlemleri.
- Şüpheli erişim girişimleri.

Denetim kayıtları:

- Yetkisiz kullanıcılar tarafından değiştirilemeyecektir.
- Gereksiz kişisel veri içermeyecektir.
- Parola ve erişim belirteci içermeyecektir.
- Saklama süresi ve erişim politikasıyla yönetilecektir.

11. Saldırı ve kötüye kullanım önlemleri

Aşağıdaki tehditlere karşı önlem uygulanacaktır:

- Brute-force parola denemeleri.
- Oturum ele geçirme.
- Kimlik doğrulama atlatma.
- Yetki yükseltme.
- SQL injection.
- Cross-Site Scripting (XSS).
- Cross-Site Request Forgery (CSRF).
- Spam ve otomatik hesap oluşturma.
- API kötüye kullanımı.
- Hizmet engelleme girişimleri.
- Zararlı dosya yükleme.
- Hesap taklidi ve sahte yayınlar.

Koruma yöntemleri:

- Hız sınırlandırma (rate limiting).
- Girdi doğrulama.
- Güvenli oturum yönetimi.
- Güvenlik başlıkları.
- Yetki kontrolü.
- Gerektiğinde CAPTCHA veya ek doğrulama.
- Güvenlik güncellemeleri.
- Düzenli güvenlik testleri.

12. Yedekleme ve felaket kurtarma

- Veritabanı yedekleri düzenli alınacaktır.
- Yedeklere erişim sınırlandırılacaktır.
- Yedekler güvenli biçimde saklanacaktır.
- Geri yükleme testleri yapılacaktır.
- Yedekleme sıklığı kullanım hacmine göre belirlenecektir.
- Kritik veriler için kurtarma hedefleri belirlenecektir.
- Yedekleme sağlayıcısının ücretsiz plan sınırları dikkate alınacaktır.

13. Güvenlik ihlali müdahalesi

Bir güvenlik ihlali tespit edildiğinde:

1. Olayın kapsamı belirlenecektir.
2. Etkilenen oturumlar ve erişim anahtarları iptal edilecektir.
3. Yetkisiz erişim sınırlandırılacaktır.
4. İlgili kayıtlar korunacaktır.
5. Veri kaybı ve kullanıcı etkisi değerlendirilecektir.
6. Gerekli kullanıcı ve yetkili kurum bildirimleri yürürlükteki mevzuata göre yapılacaktır.
7. Açıklar giderilecek ve tekrar test edilecektir.

14. Güvenlik testleri

Üretim ortamına geçmeden önce:

- Kimlik doğrulama testleri.
- Yetki yükseltme testleri.
- Kullanıcılar arası veri erişim testleri.
- RLS testleri.
- API güvenlik testleri.
- Oturum güvenliği testleri.
- Yedekten geri yükleme testleri.
- Mobil cihaz uyumluluk testleri yapılacaktır.

15. Kesinleştirilecek konular

1. Kimlik doğrulama sağlayıcısı.
2. Çok faktörlü doğrulama yöntemi.
3. Kurucu hesabı kurtarma prosedürü.
4. Yasal veri saklama süreleri.
5. Mesajların saklanma ve silinme politikası.
6. Güvenlik olaylarının bildirim prosedürü.
7. Yedekleme sıklığı ve saklama süresi.
8. Dosya tarama ve depolama sağlayıcısı.
9. Reşit olmayan kullanıcılar için uygulanacak mevzuata uygun koruma mekanizmaları.

---

Önemli: Bu belge bir güvenlik taslağıdır. Kuralların gerçek sistemde uygulanması, teknoloji seçimi, kod incelemesi ve güvenlik testleri tamamlandıktan sonra gerçekleştirilecektir.