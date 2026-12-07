SPINOZA — Teknoloji ve Altyapı Mimarisi

Belge sürümü: 0.1
Durum: Taslak
Proje: SPINOZA
Altyapı hedefi: Sıfır bütçeyle başlangıç, büyümeye uygun mimari.

1. Amaç ve temel ilkeler

SPINOZA'nın teknik altyapısı güvenli, sürdürülebilir, taşınabilir ve ölçeklenebilir olmalıdır.

Temel ilkeler:

- Başlangıçta ücretsiz ve açık kaynaklı teknolojileri tercih etmek.
- Gereksiz altyapı maliyetlerinden kaçınmak.
- Tek bir hizmet sağlayıcısına bağımlılığı azaltmak.
- Verilerin güvenliğini ve bütünlüğünü korumak.
- Mobil cihazlardan yönetilebilir bir geliştirme süreci oluşturmak.
- 10.000+ kayıtlı kullanıcı ve 500 eşzamanlı kullanıcı hedefini gözetmek.
- Gerçek performansı ölçmeden kapasite garantisi vermemek.
- Teknoloji seçimlerini test ve maliyet değerlendirmesiyle kesinleştirmek.

2. Hedef mimari

Platform aşağıdaki temel katmanlardan oluşacaktır:

1. İstemci arayüzü.
2. Uygulama ve API katmanı.
3. Kimlik doğrulama ve yetkilendirme.
4. Veritabanı.
5. Dosya ve nesne depolama.
6. Arama altyapısı.
7. Bildirim ve arka plan görevleri.
8. Önbellek ve performans katmanı.
9. İzleme ve hata yönetimi.
10. Yedekleme ve kurtarma altyapısı.

Katmanlar birbirinden mantıksal olarak ayrılacaktır.

Bir bileşenin değiştirilmesi diğer bileşenlerin tamamının yeniden yazılmasını gerektirmemelidir.

3. Ön teknoloji adayları

Aşağıdaki teknolojiler değerlendirme adayıdır. Henüz kesin teknoloji seçimi yapılmamıştır.

Katman| Teknoloji adayı
Ön yüz| React
Programlama dili| TypeScript
Stil sistemi| Tailwind CSS
API| TypeScript tabanlı backend
Veritabanı| PostgreSQL
Kimlik doğrulama| Supabase Auth veya alternatif
Gerçek zamanlı iletişim| Supabase Realtime veya alternatif
Metin editörü| TipTap
Matematik gösterimi| KaTeX
Veri doğrulama| Zod
Birim testleri| Vitest
Uçtan uca test| Playwright
Sürüm kontrolü| Git ve GitHub

Seçim yapılmadan önce her teknolojinin ücretsiz kullanım koşulları, güvenlik özellikleri, performansı ve taşınabilirliği değerlendirilecektir.

4. Ön yüz mimarisi

Ön yüz modern, bileşen tabanlı ve duyarlı bir yapıda geliştirilecektir.

Planlanan özellikler:

- React tabanlı arayüz.
- TypeScript ile tür güvenliği.
- Yeniden kullanılabilir bileşenler.
- Merkezi tasarım sistemi.
- Türkçe ve İngilizce dil desteği.
- Açık ve koyu tema.
- Mobil uyumlu sayfa düzeni.
- Erişilebilir navigasyon.
- Form doğrulama.
- Hata ve yüklenme durumları.

Ön yüz iş mantığının tamamını kendi başına yönetmeyecektir. Yetki ve güvenlik kontrolleri sunucu tarafında uygulanacaktır.

5. Backend ve API mimarisi

Backend, istemci ile veritabanı arasındaki güvenli işlem katmanıdır.

Sorumlulukları:

- Kullanıcı işlemleri.
- Yayın oluşturma ve düzenleme.
- Moderasyon süreçleri.
- Yetki denetimi.
- Yorum ve tepkiler.
- Mesajlaşma.
- Bildirimler.
- Arama işlemleri.
- Ortak çalışma.
- Dosya erişimi.
- Yönetim işlemleri.

API tasarımında tutarlı isimlendirme ve hata biçimleri kullanılacaktır.

Kullanıcıdan gelen hiçbir veri doğrulanmadan güvenilir kabul edilmeyecektir.

İşlemler gerektiğinde sürüm ve yetki kontrolünden geçirilecektir.

6. Veritabanı

Ana veritabanı için PostgreSQL değerlendirilecektir.

Temel ilkeler:

- İlişkisel veri modeli.
- UUID tabanlı kimlikler.
- Açık yabancı anahtar ilişkileri.
- Benzersiz alan kısıtları.
- Gerekli veri doğrulama kuralları.
- Uygun indeksleme.
- Sayfalama.
- Tutarlı işlem yönetimi.
- Silme ve arşivleme politikaları.
- UTC zaman damgaları.

Veritabanı tasarımı sağlayıcıdan bağımsız tutulmaya çalışılacaktır.

Veritabanı şeması sürüm kontrollü migration dosyalarıyla yönetilecektir.

Üretim veritabanında doğrudan ve kontrolsüz şema değişikliği yapılmayacaktır.

7. Kimlik doğrulama

Kimlik doğrulama için yönetilen bir servis veya güvenli bir özel çözüm değerlendirilecektir.

Temel gereksinimler:

- E-posta doğrulaması.
- Güvenli oturum yönetimi.
- Güçlü parola politikası.
- İsteğe bağlı iki aşamalı doğrulama.
- Oturum sonlandırma.
- Şüpheli giriş kontrolleri.
- Hesap kurtarma.
- Yetkisiz erişim engelleme.

Harici kimlik doğrulama sağlayıcısı kullanılırsa parola özetleri ve kimlik bilgileri sağlayıcının güvenli sisteminde tutulacaktır.

Uygulama, kimlik doğrulama sağlayıcısının teknik ayrıntılarına gereksiz biçimde bağımlı olmayacaktır.

8. Yetkilendirme mimarisi

Yetkilendirme her kritik işlemde sunucu tarafında denetlenecektir.

Temel roller:

- Kurucu.
- Yetkilendirilmiş yönetici.
- Moderatör.
- Hakem.
- Topluluk yöneticisi.
- Normal kullanıcı.

Kurucu en üst platform yönetim yetkisine sahip olacaktır.

Yetki sistemi:

- Rol tabanlı izinleri desteklemelidir.
- Gerekli durumlarda kaynak bazında izin kontrolü yapmalıdır.
- Yetki devrini kayıt altına almalıdır.
- Yetki iptalini desteklemelidir.
- Kullanıcıların kendi yetkilerini yükseltmesini engellemelidir.
- Kritik işlemleri denetim kayıtlarına yazmalıdır.

Kurucu hesabının ilk oluşturulması güvenli bir başlangıç süreciyle yapılacaktır.

Kurucu hesabı normal kullanıcı kayıtlarından otomatik olarak ayrıcalık kazanmamalıdır.

9. Dosya depolama

İlk sürümde genel amaçlı dosya depolama zorunlu değildir.

Gerekli hâle gelirse nesne depolama hizmetleri değerlendirilecektir.

Planlanan dosya türleri:

- Bilimsel PDF.
- CSV.
- Kaynak kodu.
- İzin verilen araştırma verileri.

Güvenlik gereksinimleri:

- Dosya türü doğrulaması.
- Dosya boyutu sınırı.
- Güvenli dosya adları.
- Yetkili erişim.
- Zararlı dosya kontrolü.
- Gerektiğinde geçici indirme bağlantıları.
- Dosya saklama ve silme politikası.

Dosyalar doğrudan herkese açık depolarda tutulmamalıdır.

Depolama hizmeti güvenli ve ücretsiz bir çözüm sunmuyorsa dosya yükleme özelliği ertelenecektir.

10. Arama altyapısı

Başlangıçta PostgreSQL'in metin arama yetenekleri değerlendirilecektir.

Arama sistemi büyüdüğünde bağımsız arama motoru seçeneği incelenebilir.

Arama gereksinimleri:

- Türkçe ve İngilizce arama.
- Başlık araması.
- İçerik araması.
- Yazar araması.
- Etiket araması.
- Filtreleme.
- Sıralama.
- Yazım hatalarına tolerans.

Arama indeksinde yalnızca görüntülenmesine izin verilen içerikler bulunacaktır.

Özel içeriklerin yanlışlıkla indekslenmesi güvenlik hatası kabul edilecektir.

11. Önbellekleme ve performans

Sık kullanılan ve herkese açık veriler gerektiğinde önbelleğe alınabilecektir.

Örnekler:

- Ana sayfa içerikleri.
- Kategori listeleri.
- Popüler yayınlar.
- Genel platform ayarları.

Önbellek güvenlik kontrolünün yerine geçmeyecektir.

Kullanıcıya özel verilerde kullanıcılar arasında veri sızıntısı oluşmaması sağlanacaktır.

Önbellek geçersizleştirme kuralları açıkça tanımlanacaktır.

12. Arka plan görevleri

Uzun süren işlemler gerektiğinde arka planda yürütülecektir.

Örnekler:

- E-posta gönderimi.
- Bildirim oluşturma.
- Büyük dışa aktarma işlemleri.
- Arama indeksini güncelleme.
- İstatistik hesaplama.
- Dosya işleme.

Görevler tekrar çalıştırıldığında hatalı çift işlem oluşturmamalıdır.

Başarısız görevler izlenmeli ve güvenli biçimde yeniden denenebilmelidir.

13. Hosting ve ücretsiz altyapı değerlendirmesi

Aşağıdaki hizmetler aday olarak incelenecektir:

13.1 Cloudflare

Değerlendirilecek özellikler:

- Statik içerik dağıtımı.
- Pages veya güncel alternatifleri.
- Workers.
- D1.
- R2.
- CDN.
- Güvenlik ve trafik yönetimi.

Ücretsiz katmanın işlem, depolama ve CPU sınırları incelenecektir.

13.2 Supabase

Değerlendirilecek özellikler:

- PostgreSQL.
- Auth.
- Realtime.
- Storage.
- Yönetim araçları.

Ücretsiz planın veritabanı, kullanıcı, depolama, trafik ve eşzamanlı bağlantı sınırları kontrol edilecektir.

Ücretsiz projelerin duraklatılması, yedekleme koşulları ve hizmet sürekliliği ayrıca değerlendirilecektir.

13.3 Alternatif sağlayıcılar

Supabase veya Cloudflare uygun olmazsa alternatif ücretsiz veya düşük maliyetli sağlayıcılar incelenecektir.

Sağlayıcı seçiminde yalnızca ücretsiz başlangıç değil, gelecekteki geçiş maliyeti de dikkate alınacaktır.

13.4 Önemli kural

Ücretsiz hizmetlerin koşulları ve limitleri değişebilir.

Bu nedenle sağlayıcı seçimi yapılacağı tarihte resmî fiyatlandırma ve kullanım belgeleri yeniden kontrol edilecektir.

Hiçbir ücretsiz hizmetin kalıcı veya sınırsız olduğu varsayılmayacaktır.

14. Alan adı ve dağıtım

Başlangıçta ücretsiz alt alan adı kullanılabilir.

Özel alan adı alınması bütçe ve ihtiyaç değerlendirmesine bağlıdır.

Dağıtım süreci:

1. Kod GitHub deposunda tutulur.
2. Değişiklikler kontrol edilir.
3. Otomatik testler çalıştırılır.
4. Başarılı sürüm test ortamına alınır.
5. Kontroller tamamlanır.
6. Üretim ortamına dağıtım yapılır.

Üretim ortamına doğrudan test edilmemiş kod gönderilmemelidir.

15. Geliştirme ortamları

Üç ortam hedeflenmektedir:

Geliştirme

Yeni özelliklerin geliştirildiği ortamdır.

Test

Değişikliklerin kontrol edildiği ortamdır.

Üretim

Gerçek kullanıcıların kullandığı ortamdır.

Test verileri ile gerçek kullanıcı verileri birbirinden ayrılmalıdır.

Üretim verileri geliştirme amacıyla kontrolsüz biçimde kopyalanmamalıdır.

16. GitHub ve sürüm kontrolü

GitHub proje geliştirme ve kod yönetimi için kullanılacaktır.

Temel ilkeler:

- Düzenli commit.
- Açıklayıcı commit mesajları.
- Anlamlı dosya ve klasör isimleri.
- Sürüm kontrolü.
- Kod incelemesi.
- Testlerin otomatik çalıştırılması.
- Hassas bilgilerin depoya eklenmemesi.

Ana dalda çalışan ve doğrulanmış sürüm tutulacaktır.

Büyük özellikler ayrı dallarda geliştirilebilir.

Gizli anahtarlar, parolalar, erişim tokenları ve özel kullanıcı verileri GitHub deposuna yüklenmeyecektir.

17. CI/CD ve otomasyon

GitHub Actions veya uygun bir alternatif değerlendirilecektir.

Otomatik kontroller:

- Bağımlılık kurulumu.
- Kod biçimi kontrolü.
- Tür kontrolü.
- Birim testleri.
- Derleme.
- Gerekli güvenlik kontrolleri.
- Test ortamına dağıtım.

Başarısız testler başarılı dağıtım olarak kabul edilmeyecektir.

Otomasyon sırları güvenli depo değişkenlerinde saklanacaktır.

18. Güvenlik mimarisi

Temel güvenlik önlemleri:

- HTTPS.
- Güvenli oturumlar.
- Sunucu tarafı yetki kontrolü.
- Girdi doğrulama.
- SQL enjeksiyonu koruması.
- XSS koruması.
- CSRF koruması gereken işlemlerde uygulanması.
- İstek hız sınırları.
- Güvenli parola ve hesap kurtarma.
- Gizli anahtar yönetimi.
- Güvenlik kayıtları.
- Bağımlılık güvenliği.
- Yetkisiz dosya erişimini engelleme.

Güvenlik, yalnızca arayüzde alınan önlemlerle sağlanmış sayılmayacaktır.

19. Yedekleme ve felaket kurtarma

Veritabanı ve gerekli dosyalar için yedekleme planı hazırlanacaktır.

Planın içeriği:

- Yedekleme sıklığı.
- Saklama süresi.
- Yedeklerin güvenli depolanması.
- Geri yükleme prosedürü.
- Yedek bütünlüğü kontrolü.
- Kurtarma testi.
- Hizmet kesintisi prosedürü.

Bir hizmet sağlayıcısının yedekleme özelliği sunması tek başına yeterli kabul edilmeyecektir.

Geri yükleme test edilmeden yedekleme sisteminin güvenilir olduğu varsayılmayacaktır.

20. İzleme ve hata yönetimi

Sistemin sağlığı izlenebilir olmalıdır.

Takip edilecek ölçümler:

- API yanıt süreleri.
- Hata oranları.
- Veritabanı performansı.
- Kaynak kullanımı.
- Başarısız görevler.
- Oturum ve kimlik doğrulama hataları.
- Depolama kullanımı.
- Dağıtım sonuçları.

Kayıtlara parola, erişim tokenı veya gereksiz kişisel veri yazılmayacaktır.

Kritik sorunlar yönetim tarafından fark edilebilir olmalıdır.

21. Ölçeklenebilirlik hedefleri

Mimari aşağıdaki hedefler dikkate alınarak tasarlanacaktır:

- Başlangıç: 15–20 eşzamanlı kullanıcı.
- Büyüme hedefi: 10.000+ kayıtlı kullanıcı.
- İleri kapasite hedefi: 500 eşzamanlı kullanıcı.

Bu sayılar garanti edilen kapasite değildir.

Gerçek kapasite aşağıdaki faktörlerle ölçülecektir:

- Kullanıcı başına istek sayısı.
- Veritabanı sorgu yükü.
- İçerik boyutu.
- Dosya trafiği.
- Bildirim trafiği.
- Eşzamanlı bağlantılar.
- Hosting sınırları.

Kapasite artırımı ölçüm sonuçlarına göre yapılacaktır.

22. Taşınabilirlik ve sağlayıcı bağımsızlığı

Veri ve uygulama mimarisi başka sağlayıcılara taşınabilecek şekilde tasarlanacaktır.

- PostgreSQL uyumlu veri modeli.
- Standart dışa aktarma biçimleri.
- Sağlayıcıya özel kodun sınırlandırılması.
- Bağımsız iş mantığı.
- Ortam değişkenleriyle yapılandırma.
- Belgelenmiş kurulum ve dağıtım adımları.

Bir sağlayıcıdan ayrılmak kullanıcı verilerinin kaybolmasına neden olmamalıdır.

23. Mobil geliştirme iş akışı

Proje başlangıcında geliştirme süreci Android telefon ve GitHub web arayüzü üzerinden yürütülebilecektir.

Temel çalışma yöntemi:

- GitHub üzerinden dosya oluşturma.
- Dosya düzenleme.
- Commit oluşturma.
- GitHub Actions sonuçlarını kontrol etme.
- Dağıtılmış sürümü mobil tarayıcıdan test etme.

Geliştirme süreci ileride bilgisayara taşınabilecek şekilde düzenlenecektir.

Mobil geliştirme aracı kısıtları nedeniyle karmaşık işlemler gerektiğinde uygun bulut geliştirme ortamları değerlendirilecektir.

24. Maliyet politikası

İlk hedef sıfır bütçedir.

Öncelikler:

1. Açık kaynak teknolojiler.
2. Ücretsiz hosting katmanları.
3. Ücretsiz veritabanı katmanları.
4. Ücretsiz otomasyon.
5. Ücretsiz geliştirme araçları.
6. Gereksiz ücretli servislerden kaçınma.

Ücretsiz limitler aşıldığında otomatik ve kontrolsüz ücretlendirme yapılmaması için bütçe ve kullanım uyarıları değerlendirilecektir.

Gerekli bir ücretli hizmet ortaya çıkarsa kurucu onayı olmadan satın alma yapılmayacaktır.

25. İlk sürüm teknik öncelikleri

İlk sürüm için öncelik sırası:

1. Teknoloji adaylarının karşılaştırılması.
2. Ön yüz iskeleti.
3. Backend ve API temeli.
4. Veritabanı bağlantısı.
5. Kimlik doğrulama.
6. Yetki sistemi.
7. Edebiyat ve bilim yayınları.
8. Moderasyon.
9. Temel arama.
10. Temel bildirimler.
11. Güvenlik testleri.
12. Üretim dağıtımı.

Dosya depolama, gelişmiş arama ve gerçek zamanlı ortak düzenleme ilk sürümde ertelenebilir.

26. Teknik kabul kriterleri

Altyapı tamamlanmış sayılmadan önce:

- Uygulama güvenli biçimde dağıtılmalıdır.
- Veritabanı migration işlemleri test edilmelidir.
- Yetki kontrolleri doğrulanmalıdır.
- Temel API testleri geçmelidir.
- Yedek geri yükleme denenmelidir.
- Hata kayıtları incelenmelidir.
- Mobil ve masaüstü performansı ölçülmelidir.
- Güvenlik kontrolleri yapılmalıdır.
- Yük testleri uygulanmalıdır.
- Sağlayıcı limitleri belgelenmelidir.

27. Kesinleştirilecek kararlar

1. Ön yüz hosting sağlayıcısı.
2. Backend çalışma ortamı.
3. Veritabanı sağlayıcısı.
4. Kimlik doğrulama sağlayıcısı.
5. Dosya depolama sağlayıcısı.
6. E-posta gönderim hizmeti.
7. Arama altyapısı.
8. Önbellek sistemi.
9. Yedekleme sağlayıcısı.
10. Dağıtım ve otomasyon yöntemi.

Bu kararlar maliyet, güvenlik, performans ve taşınabilirlik karşılaştırması tamamlandıktan sonra verilecektir.

---

Önemli: Bu belge teknik altyapı taslağıdır. Henüz hiçbir teknoloji sağlayıcısı kesin olarak seçilmiş değildir. Kodlama başlamadan önce teknik seçenekler ve güncel ücretsiz kullanım koşulları doğrulanacaktır.