SPINOZA — Kullanıcı Rolleri, Yetkiler ve Erişim Kontrolü Matrisi

Belge sürümü: 0.1
Durum: Taslak
Proje: SPINOZA

1. Amaç

Bu belge, SPINOZA platformundaki kullanıcı rollerini, yetkileri, erişim sınırlarını ve yetkilendirme kurallarını tanımlar.

Temel amaç:

- Her kullanıcının yalnızca izin verilen işlemleri yapmasını sağlamak.
- Kurucunun platform üzerindeki nihai yönetim yetkisini korumak.
- Yetkisiz erişimi ve yetki yükseltmeyi engellemek.
- Yönetim işlemlerini denetlenebilir hâle getirmek.
- Kullanıcıların özel verilerini korumak.

2. Temel yetkilendirme ilkeleri

1. Her işlem için sunucu tarafında yetki kontrolü yapılmalıdır.
2. Arayüzde bir düğmenin gizlenmesi tek başına güvenlik önlemi değildir.
3. Kullanıcı kendi yetkisini yükseltememelidir.
4. Kullanıcı başka bir kullanıcının yetkisini değiştirememelidir.
5. Yetki kontrolleri varsayılan olarak reddetme prensibiyle çalışmalıdır.
6. Her yönetim işlemi kayıt altına alınmalıdır.
7. Bir rolün verilmesi, yalnızca o role tanımlanan yetkileri sağlamalıdır.
8. Topluluk içi yetkiler platform genelinde yetki sağlamamalıdır.
9. Yetki iptali mümkün olduğunca derhâl geçerli olmalıdır.
10. Kurucu hesabı için ayrı ve korumalı bir yetkilendirme mekanizması bulunmalıdır.

3. Kullanıcı rolleri

3.1 Kurucu — ROOT

Kurucu, platformun en üst yetkili kişisidir.

Kurucunun yetkileri:

- Platformun tüm yönetim ayarlarını değiştirmek.
- Kullanıcı rollerini yönetmek.
- Yönetici atamak ve görevden almak.
- Moderatör atamak ve görevden almak.
- Platform genelindeki moderasyon kararlarını yönetmek.
- Yayın politikalarını değiştirmek.
- Topluluk politikalarını değiştirmek.
- Platform özelliklerini etkinleştirmek veya devre dışı bırakmak.
- Kullanıcı hesaplarını kısıtlamak veya askıya almak.
- Gerekli durumlarda hesapları kapatmak.
- Yönetim kayıtlarını incelemek.
- Sistem bakım ve operasyon kararlarını vermek.
- Platformun geliştirme önceliklerini belirlemek.
- Diğer tüm platform rollerinin yetkilerini değiştirmek.

Kurucunun platform içi yönetişim yetkisi hiçbir alt yönetici, moderatör, komite veya kullanıcı tarafından geçersiz kılınamaz.

Bu yetki, yürürlükteki hukuk, kullanıcı hakları, hizmet sağlayıcı koşulları ve güvenlik yükümlülükleriyle sınırlıdır.

3.2 Yönetici — ADMIN

Kurucunun açıkça yetkilendirdiği kullanıcıdır.

Yetkileri, kurucunun kendisine verdiği kapsamla sınırlıdır.

Örnek yetkiler:

- Kullanıcı destek taleplerini yönetmek.
- Belirlenmiş kullanıcı işlemlerini gerçekleştirmek.
- İzin verilen içerik ve topluluk işlemlerini yürütmek.
- Kendisine açılmış yönetim raporlarını incelemek.
- Belirlenmiş operasyonel görevleri yerine getirmek.

Yönetici:

- Kurucu rolünü devralamaz.
- Kurucunun yetkilerini değiştiremez.
- Kendisine yeni yönetici atayamaz.
- Kurucunun erişimini kaldıramaz.
- Kurucunun nihai kararlarını geçersiz kılamaz.
- Kendisine verilmemiş yetkileri kullanamaz.

Kurucu, yöneticinin tüm yetkilerini değiştirebilir veya iptal edebilir.

3.3 Moderatör — MODERATOR

İçerik denetimi için görevlendirilmiş kullanıcıdır.

Yetkileri:

- Yayın başvurularını incelemek.
- Edebî eserleri değerlendirmek.
- Bilimsel yayın başvurularını incelemek.
- İçerik hakkında düzeltme istemek.
- İçeriği onaylamak veya reddetmek.
- Şikâyetleri incelemek.
- Yetkisi kapsamındaki içerik ihlallerine müdahale etmek.
- Moderasyon geçmişini görüntülemek.

Moderatör:

- Yönetici atayamaz.
- Başka moderatörlerin yetkilerini değiştiremez.
- Kullanıcıların özel mesajlarını keyfî biçimde okuyamaz.
- Platformun genel ayarlarını değiştiremez.
- Kurucu yetkilerini kullanamaz.
- Akademik yeterliliği bulunmadıkça hakemlik yapmış gibi gösterilemez.

3.4 Hakem — REVIEWER

Bilimsel çalışmalar için isteğe bağlı akademik değerlendirme yapan kişidir.

Yetkileri:

- Kendisine atanmış çalışmayı incelemek.
- Hakem raporu oluşturmak.
- Bilimsel yöntem ve kaynakları değerlendirmek.
- Revizyon önerileri sunmak.
- Hakemlik sürecine yanıt vermek.

Hakem:

- Platform moderatörü sayılmaz.
- Yayını doğrudan yayımlayamaz.
- Kullanıcı hesabı yönetemez.
- Başka çalışmaların gizli raporlarına erişemez.
- Kendisine atanmamış özel çalışmaları göremez.

Hakemlik ve moderasyon birbirinden bağımsız süreçlerdir.

3.5 Topluluk yöneticisi — COMMUNITY_MANAGER

Yalnızca görevlendirildiği topluluğu yönetir.

Yetkileri:

- Topluluk açıklamasını düzenlemek.
- Topluluk üyelerini yönetmek.
- Topluluk kurallarını uygulamak.
- Topluluk içi gönderileri denetlemek.
- Topluluk üyelik taleplerini değerlendirmek.

Bu rol platform genelinde yönetici veya moderatör yetkisi sağlamaz.

3.6 Üye — MEMBER

Standart kayıtlı kullanıcıdır.

Yetkileri:

- Profilini düzenlemek.
- Eser taslağı oluşturmak.
- Bilimsel çalışma taslağı oluşturmak.
- Yayın başvurusu göndermek.
- İzin verilen içeriklere yorum yapmak.
- Beğeni bırakmak.
- Kullanıcıları takip etmek.
- Okuma listeleri oluşturmak.
- Topluluklara katılmak.
- İzin verilen özel mesajlaşma özelliklerini kullanmak.

3.7 Ziyaretçi — GUEST

Kayıt olmadan platformu kullanan kişidir.

Yetkileri:

- Herkese açık sayfaları görüntülemek.
- Yayımlanmış eserleri okumak.
- Yayımlanmış bilimsel çalışmaları incelemek.
- Herkese açık profilleri görüntülemek.
- Herkese açık içerikleri aramak.

Ziyaretçi içerik yayımlayamaz, yorum yapamaz veya özel mesaj gönderemez.

4. Yetki matrisi

İşlem| Kurucu| Yönetici| Moderatör| Hakem| Topluluk yöneticisi| Üye| Ziyaretçi
Platform ayarları| Tam| Sınırlı| Hayır| Hayır| Hayır| Hayır| Hayır
Rol atama| Tam| Sınırlı| Hayır| Hayır| Hayır| Hayır| Hayır
Yönetici atama| Evet| Hayır| Hayır| Hayır| Hayır| Hayır| Hayır
Moderatör atama| Evet| Hayır| Hayır| Hayır| Hayır| Hayır| Hayır
Yayın inceleme| Tam| Verilmişse| Evet| Hayır| Sınırlı| Hayır| Hayır
Akademik hakemlik| Yönetebilir| Verilmişse| Ayrı atanırsa| Atandığı çalışma| Hayır| Hayır| Hayır
Profil düzenleme| Yönetim sınırları içinde| Sınırlı| Sınırlı| Kendi profili| Kendi profili| Kendi profili| Hayır
Eser oluşturma| Evet| Evet| Evet| Evet| Evet| Evet| Hayır
Yorum yapma| Evet| Evet| Evet| Evet| Evet| Evet| Hayır
Topluluk yönetimi| Tam| Verilmişse| Verilmişse| Hayır| Kendi topluluğu| Hayır| Hayır
Özel mesaj okuma| Hukuka ve politikaya uygun, gerekçeli süreçle| Özel yetki yoksa hayır| Hayır| Hayır| Hayır| Kendi mesajları| Hayır
Yönetim kayıtları| Tam| Verilmişse| Kendi işlemleri| Hayır| Kendi işlemleri| Hayır| Hayır

Not: Tablodaki “sınırlı” ve “verilmişse” ifadeleri, açıkça tanımlanmış ve sunucu tarafında doğrulanan izinler anlamına gelir. Hiçbir alt rol varsayılan olarak kurucu yetkisi kazanmaz.

5. Yetki modeli

Yetkilendirme yalnızca rol adına göre yapılmamalıdır.

Sistem aşağıdaki bileşenleri birlikte değerlendirmelidir:

- Kullanıcı kimliği.
- Kullanıcının rolü.
- Kendisine tanımlanmış izinler.
- İşlemin kapsamı.
- Kaynağın sahibi.
- Kaynağın gizlilik seviyesi.
- Hesabın durumu.
- İşlemin güvenlik koşulları.

Örneğin topluluk yöneticisi, yalnızca kendi topluluğunda yönetim işlemi yapabilmelidir.

6. Kurucu hesabının korunması

Kurucu hesabı platformun en kritik hesabıdır.

Zorunlu güvenlik önlemleri:

- Güçlü parola.
- Çok faktörlü kimlik doğrulama desteği.
- Güvenli oturum yönetimi.
- Kritik işlemlerde yeniden kimlik doğrulama.
- Hesap kurtarma prosedürü.
- Şüpheli giriş uyarıları.
- Yönetim işlemlerinin kayıt altına alınması.
- Kurucu rolünün normal yönetim arayüzünden değiştirilememesi.

Kurucu hesabı için ilk kurulumda güvenli bir başlangıç prosedürü oluşturulmalıdır.

Kurucu rolü, herkese açık kayıt formundan veya kullanıcı tarafından gönderilen API isteğinden verilememelidir.

7. Yetki verme ve iptal etme

- Kurucu, yönetici ve moderatör atayabilir.
- Kurucu, verilen yetkileri değiştirebilir.
- Kurucu, tüm alt rollerin yetkilerini iptal edebilir.
- Yönetici yalnızca açıkça devredilen sınırlı yetkileri kullanabilir.
- Hiçbir kullanıcı kendisine rol atayamaz.
- Yetki değişiklikleri işlem kayıtlarına yazılmalıdır.
- Yetki iptali sonrasında eski oturum ve erişim izinleri yeniden değerlendirilmelidir.

8. Özel veriye erişim

Özel mesajlar, taslaklar, kişisel notlar ve özel çalışma alanları hassas kullanıcı verileridir.

Bu verilere erişim:

- Gereklilik ilkesine dayanmalıdır.
- Açık ve belgelenmiş bir hukuki veya güvenlik gerekçesi gerektirmelidir.
- Erişim kapsamı ile sınırlandırılmalıdır.
- Yetkili işlem kaydına alınmalıdır.
- Kullanıcı gizliliğini mümkün olduğunca korumalıdır.

Kurucu rolü, kullanıcıların özel verilerine sınırsız ve gerekçesiz erişim anlamına gelmez.

9. Yetki yükseltme saldırılarına karşı koruma

Sistem aşağıdaki saldırıları engellemelidir:

- İstemci tarafındaki rol değerini değiştirme.
- API isteğiyle rol yükseltme.
- Başka kullanıcının izinlerini değiştirme.
- Nesne kimliğini değiştirerek yetkisiz kaynağa erişme.
- Oturum çalma.
- Yetkisiz yönetim endpoint'lerine erişme.
- İptal edilmiş yetkiyle işlem yapma.
- Topluluk rolünü platform rolü gibi kullanma.

Tüm kritik izin kontrolleri sunucu tarafında yapılmalıdır.

10. Yönetim kayıtları

Aşağıdaki işlemler kayıt altına alınmalıdır:

- Rol atama.
- Rol iptali.
- İzin değişikliği.
- Hesap askıya alma.
- Hesap kısıtlama.
- Yayın onayı.
- Yayın reddi.
- Moderasyon kararı.
- Platform ayarı değişikliği.
- Kritik güvenlik işlemleri.

Kayıtlar en azından işlem yapan kullanıcıyı, işlem türünü, zamanı, hedef kaynağı ve sonucu içermelidir.

Parola, erişim belirteci veya özel mesaj içeriği gibi hassas veriler yönetim kayıtlarına yazılmamalıdır.

11. Yetkilendirme testleri

Geliştirme ve test aşamasında:

- Her rol için izin testleri yapılmalıdır.
- Yetkisiz işlemlerin reddedildiği doğrulanmalıdır.
- Kurucu rolünün korunması test edilmelidir.
- Topluluk ve platform yetkileri ayrılmalıdır.
- Hesap askıya alındığında erişim kontrol edilmelidir.
- Rol iptalinin etkisi test edilmelidir.
- API seviyesinde yetki yükseltme denemeleri yapılmalıdır.

12. Son ilke

SPINOZA'da yönetim yetkisi açık, sınırlı, denetlenebilir ve güvenli olmalıdır.

Kurucu platformun nihai yönetişim yetkisine sahiptir. Diğer tüm roller yalnızca kendilerine açıkça verilmiş yetkiler kapsamında işlem yapabilir.

Kullanıcı güvenliği, gizlilik, hukuki yükümlülükler ve sistem bütünlüğü bütün roller için geçerlidir.