SPINOZA — Teknoloji Yığını Seçimi ve Teknik Karar Kayıtları

Belge sürümü: 0.1
Durum: Taslak — Teknoloji seçimi kesinleşmemiştir
Proje: SPINOZA

1. Amaç

Bu belgenin amacı SPINOZA'nın geliştirilmesinde kullanılabilecek teknolojileri değerlendirmek, seçim ölçütlerini belirlemek ve alınan teknik kararları kayıt altına almaktır.

Hiçbir teknoloji yalnızca popüler olduğu için seçilmeyecektir. Her seçim maliyet, güvenlik, sürdürülebilirlik, performans, taşınabilirlik ve bakım kolaylığı bakımından değerlendirilecektir.

2. Temel hedefler

Teknoloji mimarisi şu hedeflere hizmet etmelidir:

- Başlangıçta sıfıra yakın bütçeyle çalışabilmek.
- Reklam, abonelik ve ücretli özelliklere ihtiyaç duymamak.
- Açık kaynaklı teknolojileri tercih etmek.
- Mobil cihazlardan geliştirilebilir ve yönetilebilir olmak.
- Türkçe ve İngilizce içerikleri desteklemek.
- Güvenli kullanıcı hesabı ve yetkilendirme sunmak.
- Bilimsel ve edebî yayınları desteklemek.
- PostgreSQL gibi taşınabilir bir ilişkisel veritabanı kullanabilmek.
- İleride 10.000'den fazla kayıtlı kullanıcıyı destekleyebilecek mimariye sahip olmak.
- 500 eşzamanlı kullanıcı hedefini gerçek yük testleriyle değerlendirebilmek.
- Tek bir hizmet sağlayıcıya gereksiz bağımlılık oluşturmamak.

3. Teknoloji seçim ölçütleri

Her aday teknoloji şu ölçütlerle değerlendirilmelidir:

1. Ücretsiz kullanım imkânı.
2. Açık kaynak lisansı.
3. Güvenlik geçmişi ve güncelleme sıklığı.
4. Belgelerin kalitesi.
5. Mobil tarayıcı desteği.
6. Performans.
7. Ölçeklenebilirlik.
8. Veri dışa aktarma ve taşıma kolaylığı.
9. Geliştirme ve bakım maliyeti.
10. Ücretsiz planın sınırları.
11. Hizmet kesintisi ve veri kaybı riskleri.
12. Projenin diğer bileşenleriyle uyumluluk.

4. Ön yüz teknolojisi

Aday: React

React, kullanıcı arayüzünün bileşenler hâlinde geliştirilmesini sağlayan bir JavaScript kütüphanesidir.

Değerlendirme:

- Büyük ekosistem.
- Geniş dokümantasyon.
- Mobil uyumlu arayüz geliştirme imkânı.
- Uzun vadeli bakım için geniş geliştirici topluluğu.

Aday: TypeScript

TypeScript, JavaScript'e tür güvenliği ekler.

Değerlendirme:

- Kod hatalarının daha erken fark edilmesi.
- Büyük projelerde daha düzenli geliştirme.
- Ön yüz ve sunucu tarafında ortak tür tanımları kullanabilme.

Aday: Tailwind CSS

Arayüz tasarımını yardımcı CSS sınıflarıyla düzenlemeyi sağlar.

Değerlendirme:

- Tutarlı tasarım sistemi.
- Tekrarlanan CSS kodunun azaltılması.
- Mobil uyumlu tasarımın kolaylaştırılması.

Ön değerlendirme: React, TypeScript ve Tailwind CSS güçlü adaylardır. Kesin seçim teknik prototip ve bakım değerlendirmesinden sonra yapılacaktır.

5. Arka uç ve API

Aday: TypeScript tabanlı sunucu

Arka uç, kullanıcı işlemlerini, yetkilendirmeyi, yayın süreçlerini, moderasyonu ve veritabanı erişimini yönetmelidir.

Temel gereksinimler:

- API üzerinden kontrollü veri erişimi.
- Sunucu tarafında yetki kontrolü.
- Girdi doğrulama.
- Hız sınırlama.
- Hata yönetimi.
- Güvenli oturum yönetimi.
- İşlem kayıtları.
- Arka plan görevleri için genişletilebilirlik.

Aday: Zod

API ve form verilerinin doğrulanmasında değerlendirilecektir.

Ön değerlendirme: TypeScript tabanlı arka uç ve Zod doğrulama kütüphanesi aday olarak korunacaktır.

6. Veritabanı

Aday: PostgreSQL

PostgreSQL, ilişkisel veri yönetimi için temel adaydır.

Gerekçeler:

- Açık kaynak.
- İlişkisel bütünlük.
- İşlem güvenilirliği.
- İndeksleme ve sorgu optimizasyonu.
- JSON veri türü desteği.
- Geniş ekosistem.
- Farklı barındırma sağlayıcılarına taşınabilme.

Veritabanı tasarımı belirli bir sağlayıcıya bağımlı olmamalıdır.

Şema değişiklikleri sürümlendirilmeli ve kontrollü veritabanı göçleriyle uygulanmalıdır.

7. Kimlik doğrulama

Aday: Supabase Auth

Supabase Auth, kullanıcı kayıt ve giriş süreçleri için değerlendirilecektir.

İncelenecek özellikler:

- E-posta doğrulama.
- Güvenli oturum yönetimi.
- Parola sıfırlama.
- İki aşamalı doğrulama seçenekleri.
- Kullanıcı yönetimi.
- API ve veritabanıyla entegrasyon.

Kimlik doğrulama sağlayıcısı kullanılsa bile SPINOZA'nın kendi rol ve yetki sistemi sunucu tarafında uygulanmalıdır.

Kimlik doğrulama sağlayıcısı, kurucu yetkisini tek başına belirlememelidir.

8. Gerçek zamanlı özellikler

Mesajlaşma, bildirimler ve bazı iş birliği özellikleri gerçek zamanlı iletişim gerektirebilir.

Değerlendirilecek seçenekler:

- Supabase Realtime.
- WebSocket tabanlı özel sunucu.
- Gerektiğinde normal API ve kısa aralıklı sorgulama.

İlk sürümde bütün özelliklerin gerçek zamanlı çalışması zorunlu değildir.

Ücretsiz bağlantı sınırları ve eşzamanlı kullanıcı kapasitesi ölçülmeden gerçek zamanlı altyapı kesinleştirilmemelidir.

9. Metin düzenleyici

Aday: TipTap

Edebî eser ve bilimsel çalışma düzenleme alanları için değerlendirilecektir.

Gereksinimler:

- Başlık ve paragraf biçimlendirme.
- Liste ve alıntı.
- Bağlantılar.
- Taslak kaydetme.
- Güvenli içerik gösterimi.
- Mobil cihazlarda rahat kullanım.
- Uzun metinlerde performans.
- İçerik dışa aktarma.

Kullanıcı tarafından girilen HTML ve zengin metin içerikleri güvenli biçimde temizlenmeli ve doğrulanmalıdır.

10. Matematiksel ifadeler ve bilimsel içerik

Aday: KaTeX

LaTeX matematik ifadelerinin web sayfasında görüntülenmesi için değerlendirilecektir.

Gereksinimler:

- Satır içi matematik.
- Blok matematik.
- Kesirler ve integraller.
- Matrisler.
- Denklem numaralandırma.
- Mobil ekranda okunabilirlik.

KaTeX ilk sürüm için adaydır. Genel amaçlı bilgisayar cebiri sistemi veya matematik hesaplama motoru olarak kabul edilmemelidir.

11. Dosya ve ek depolama

İlk sürümde metin tabanlı yayın önceliklidir.

Bilimsel çalışmalar için ileride PDF, CSV ve kod dosyaları desteklenebilir.

Dosya depolama seçilmeden önce şu konular değerlendirilmelidir:

- Ücretsiz depolama miktarı.
- Dosya indirme ve trafik sınırları.
- Dosya türü doğrulaması.
- Dosya boyutu sınırları.
- Zararlı dosya taraması.
- Yetkilendirme.
- Saklama ve silme politikası.
- Yedekleme.
- Sağlayıcıdan bağımsız dışa aktarma.

Güvenli depolama sağlanamıyorsa dosya yükleme ilk sürümden çıkarılmalıdır.

12. Barındırma ve dağıtım

Aday hizmetler:

- Cloudflare.
- Supabase.
- GitHub.
- Diğer uygun ücretsiz veya açık kaynaklı barındırma seçenekleri.

Her sağlayıcı için şu bilgiler doğrulanmalıdır:

- Ücretsiz kullanım koşulları.
- Günlük ve aylık limitler.
- Trafik ve işlem sınırları.
- Projenin uykuya alınması veya durdurulması koşulları.
- Yedekleme imkânları.
- Özel alan adı gereksinimleri.
- Veri konumu.
- Hizmet şartları.
- Ücretli plana geçiş zorunluluğu doğurabilecek durumlar.

Ücretsiz planların koşulları değişebilir. Bu nedenle geçmişte yayımlanmış limitler güncel doğrulama yapılmadan kesin kabul edilmemelidir.

13. Test altyapısı

Değerlendirilecek araçlar:

- Vitest: Birim ve bileşen testleri.
- Playwright: Uçtan uca tarayıcı testleri.
- API entegrasyon testleri.
- Güvenlik testleri.
- Mobil ekran testleri.
- Yük testleri.

Testler yalnızca geliştirme aşamasında değil, önemli sürüm güncellemelerinde de çalıştırılmalıdır.

14. Sürüm kontrolü ve kaynak kodu

Aday: Git ve GitHub

Git kaynak kodu sürüm kontrolü için kullanılacaktır.

GitHub:

- Kaynak kodu depolama.
- Teknik belgeler.
- Değişiklik geçmişi.
- Hata ve görev takibi.
- Kod inceleme.
- Otomatik test süreçleri.

için değerlendirilecektir.

Gizli anahtarlar, parola bilgileri, kullanıcı verileri ve sunucu sırları açık depoya kesinlikle eklenmemelidir.

15. İzleme ve hata yönetimi

Platformun işletiminde şu bilgiler izlenmelidir:

- Sunucu hata oranları.
- API yanıt süreleri.
- Veritabanı bağlantı durumu.
- İşlem başarısızlıkları.
- Depolama kullanımı.
- Trafik ve kapasite.
- Güvenlik olayları.
- Yedekleme durumu.

İzleme sistemi gereksiz kişisel veri toplamamalıdır.

16. Taşınabilirlik ve sağlayıcı bağımlılığı

SPINOZA'nın veritabanı ve temel uygulama mantığı belirli bir barındırma sağlayıcısına kilitlenmemelidir.

Bu amaçla:

- PostgreSQL uyumlu şema tercih edilmelidir.
- Veritabanı dışa aktarma yöntemi bulunmalıdır.
- Dosyalar taşınabilir biçimlerde saklanmalıdır.
- Sağlayıcıya özel işlevler soyutlanmalıdır.
- Ortam ayarları koddan ayrılmalıdır.
- Kurulum ve taşıma belgeleri tutulmalıdır.

Bir sağlayıcıdan diğerine geçişin maliyeti önceden değerlendirilmelidir.

17. Maliyet politikası

SPINOZA'nın temel hizmetleri ücretsiz olmalıdır.

Teknoloji seçiminde:

- Ücretli özelliklere zorunlu bağımlılık oluşturulmamalıdır.
- Ücretsiz plan sınırları belgelenmelidir.
- Kullanım artışı durumunda maliyet senaryoları hazırlanmalıdır.
- Kullanıcı verileri ücretli plana geçiş baskısı yaratacak biçimde kilitlenmemelidir.
- Reklam veya kullanıcı verisi satışı gelir modeli olarak kullanılmamalıdır.

Ücretsiz altyapının yetersiz kaldığı durumda hizmet güvenliği ve veri bütünlüğü, yeni özellik eklemekten önce gelir.

18. Kesinleştirilmemiş kararlar

Aşağıdaki kararlar araştırma ve test sonrasında verilecektir:

- Ön yüz çatısı ve proje yapısı.
- Arka uç çalışma ortamı.
- API mimarisi.
- Kimlik doğrulama sağlayıcısı.
- Barındırma sağlayıcısı.
- Dosya depolama sağlayıcısı.
- Gerçek zamanlı iletişim yöntemi.
- Yedekleme çözümü.
- E-posta gönderim hizmeti.
- İzleme ve hata raporlama çözümü.

Her karar için alternatifler, avantajlar, dezavantajlar, maliyetler ve gerekçe kaydedilmelidir.

19. Teknik karar kayıt biçimi

Her önemli teknik karar şu şablonla belgelenmelidir:

Karar numarası: ADR-XXX

Başlık: Kararın kısa adı

Durum: Önerildi / Kabul edildi / Reddedildi / Değiştirildi

Tarih: Karar tarihi

Bağlam: Kararın neden gerektiği

Alternatifler: Değerlendirilen seçenekler

Karar: Seçilen yaklaşım

Gerekçe: Seçim nedeni

Sonuçlar: Avantajlar, dezavantajlar ve riskler

İlgili belgeler: Etkilenen mimari belgeler

20. Son ilke

SPINOZA için teknoloji seçimi, kısa vadeli kolaylıktan çok uzun vadeli güvenlik, sürdürülebilirlik, taşınabilirlik ve bakım kolaylığı esas alınarak yapılacaktır.

Hiçbir teknoloji seçimi değiştirilemez kabul edilmez. Daha güvenli, ekonomik ve sürdürülebilir bir seçenek ortaya çıktığında teknik kararlar yeniden değerlendirilebilir.