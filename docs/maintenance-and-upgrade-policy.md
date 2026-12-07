SPINOZA Bakım, Güncelleme, Sürümleme ve Teknik Borç Yönetimi Politikası

Belge sürümü: 0.1
Durum: Taslak
Belge sahibi: Reginald Rodion Özsoy
Proje: SPINOZA

1. Amaç

Bu belge, SPINOZA'nın yazılım bakımını, güvenlik güncellemelerini, sürüm yönetimini ve teknik borçların kontrolünü düzenler.

Amaç, platformun güvenli, kararlı, sürdürülebilir ve geliştirilebilir kalmasını sağlamaktır.

2. Temel ilkeler

Bakım çalışmaları şu ilkelere dayanır:

- Güvenlik açıklarının öncelikli giderilmesi.
- Kullanıcı verilerinin korunması.
- Kesintilerin mümkün olduğunca azaltılması.
- Değişikliklerin test edilmesi.
- Geri dönüş planlarının hazırlanması.
- Teknik belgelerin güncel tutulması.
- Gereksiz bağımlılıkların azaltılması.
- Ücretsiz altyapı sınırlarının izlenmesi.

3. Bakım kapsamı

Bakım faaliyetleri aşağıdaki alanları kapsar:

- Ön yüz uygulaması.
- Arka uç servisleri.
- Veritabanı.
- Kimlik doğrulama ve yetkilendirme.
- API uç noktaları.
- Dosya depolama.
- Arama ve bildirim sistemleri.
- Güvenlik yapılandırmaları.
- Barındırma altyapısı.
- Bağımlılıklar ve kütüphaneler.
- Yedekleme ve izleme sistemleri.

4. Güncelleme türleri

Güncellemeler amaçlarına göre sınıflandırılır.

4.1. Güvenlik güncellemeleri

Bilinen güvenlik açıklarını gidermek için yayımlanır.

Kritik güvenlik açıkları mümkün olan en kısa sürede değerlendirilir.

4.2. Hata düzeltmeleri

Mevcut özelliklerin yanlış çalışmasını giderir.

4.3. Küçük sürüm güncellemeleri

Uyumlu yeni özellikler ve iyileştirmeler içerebilir.

4.4. Büyük sürüm güncellemeleri

API, veritabanı, kullanıcı deneyimi veya mimaride uyumsuz değişiklikler içerebilir.

Büyük değişiklikler için ayrı test ve geçiş planı hazırlanır.

5. Sürüm numaralandırması

SPINOZA için anlamsal sürümleme yaklaşımı benimsenir:

"MAJOR.MINOR.PATCH"

- MAJOR: Geriye dönük uyumsuz önemli değişiklik.
- MINOR: Geriye dönük uyumlu yeni özellik.
- PATCH: Hata veya güvenlik düzeltmesi.

Örnek:

- "1.0.0"
- "1.1.0"
- "1.1.1"
- "2.0.0"

Henüz kararlı olmayan sürümler gerektiğinde "alpha", "beta" veya "rc" gibi ön sürüm etiketleri taşıyabilir.

6. Bağımlılık yönetimi

Harici paketler ve kütüphaneler kontrollü biçimde güncellenmelidir.

- Bağımlılıkların sürümleri izlenmelidir.
- Lisans koşulları kontrol edilmelidir.
- Güvenlik açıkları takip edilmelidir.
- Kullanılmayan paketler kaldırılmalıdır.
- Güncellemeler test edilmeden üretime alınmamalıdır.
- Kilit dosyaları sürüm kontrolünde tutulmalıdır.

Güvenilir olmayan kaynaklardan paket kurulmasından kaçınılmalıdır.

7. Güncelleme öncesi kontroller

Önemli bir güncellemeden önce:

1. Değişiklik kapsamı belirlenir.
2. İlgili belgeler incelenir.
3. Güvenlik etkileri değerlendirilir.
4. Yedekleme durumu kontrol edilir.
5. Otomatik testler çalıştırılır.
6. Gerekirse staging ortamında deneme yapılır.
7. Geri dönüş yöntemi hazırlanır.

Veritabanı değişikliklerinde veri kaybı riski ayrıca incelenir.

8. Test ve doğrulama

Güncellemeler uygun testlerden geçirilmelidir.

Test kapsamı gerektiğinde:

- Birim testleri.
- Entegrasyon testleri.
- Uçtan uca testler.
- Güvenlik testleri.
- Performans testleri.
- Erişilebilirlik kontrolleri.
- Mobil ekran kontrolleri.

Test başarısız olduğunda ilgili değişiklik üretime alınmamalıdır.

9. Yayına alma

Güncellemeler kontrollü biçimde yayımlanmalıdır.

- Önce uygun test ortamında doğrulanır.
- Değişiklikler sürüm notlarına eklenir.
- Yayın zamanı ve kapsamı kaydedilir.
- Kritik özellikler sonrasında kontrol edilir.
- Sorun çıkarsa geri dönüş planı uygulanır.

Mümkün olduğunda kesintisiz veya düşük kesintili yayın yöntemleri tercih edilir.

10. Geri dönüş ve kurtarma

Bir güncelleme ciddi hata veya veri kaybı riski oluşturursa önceki kararlı sürüme dönülmesi değerlendirilir.

Geri dönüş planı:

- Önceki sürümün belirlenmesini.
- Gerekli yedeklerin kontrolünü.
- Veritabanı uyumluluğunun incelenmesini.
- Değişikliklerin güvenli biçimde geri alınmasını.
- Hizmetin doğrulanmasını

kapsamalıdır.

Veritabanı değişiklikleri her zaman basitçe geri alınamayabileceğinden ayrı kurtarma planı gerekir.

11. Teknik borç yönetimi

Teknik borçlar kayıt altına alınmalıdır.

Her kayıt mümkün olduğunca:

- Sorunun açıklamasını.
- Etkilenen modülü.
- Kullanıcıya etkisini.
- Güvenlik riskini.
- Performans etkisini.
- Geçici çözümü.
- Kalıcı çözüm önerisini.
- Önceliğini

içermelidir.

Öncelik seviyeleri

- Kritik: Güvenlik, veri kaybı veya hizmetin temel işlevini tehdit eder.
- Yüksek: Önemli özellikleri veya çok sayıda kullanıcıyı etkiler.
- Orta: Sınırlı işlev veya bakım sorunu oluşturur.
- Düşük: Küçük iyileştirme veya düzenleme ihtiyacıdır.

12. Kullanımdan kaldırılan özellikler

Bir özellik kaldırılmadan önce etkileri değerlendirilmelidir.

- Kullanıcılar mümkün olduğunda önceden bilgilendirilir.
- Veri kaybı riski incelenir.
- Alternatif yöntem sunulabilir.
- API kullanan sistemler için geçiş süreci hazırlanır.
- Gerektiğinde eski sürüm desteği belirli süre korunur.

13. Bakım kayıtları

Önemli bakım işlemleri kaydedilmelidir.

Kayıtlar şunları içerebilir:

- İşlem tarihi.
- Sürüm numarası.
- Yapılan değişiklik.
- Etkilenen bileşen.
- Test sonucu.
- Bilinen sorunlar.
- Geri dönüş bilgisi.

Bu kayıtlar gelecekteki incelemeleri kolaylaştırmalıdır.

14. Ücretsiz altyapı ve hizmet sınırları

Ücretsiz hizmet sağlayıcılarının kullanım sınırları düzenli izlenmelidir.

- Depolama kapasitesi.
- Trafik ve bant genişliği.
- İstek sayısı.
- Veritabanı kapasitesi.
- Eşzamanlı bağlantılar.
- Çalışma süresi ve duraklatma koşulları.
- Yedekleme imkânları.

Limitlerin aşılması ihtimali erken tespit edilmelidir.

Hizmet sağlayıcısının koşulları değişirse alternatifler değerlendirilir.

15. Bakım sorumluluğu

SPINOZA'nın kurucusu ve sahibi Reginald Rodion Özsoy, projenin bakım ve güncelleme politikalarını belirleme ve değiştirme yetkisine sahiptir.

Teknik görevler gerektiğinde yetkilendirilmiş kişilere devredilebilir.

Yetki devri, kurucunun nihai proje yönetimi yetkisini ortadan kaldırmaz.

16. Bakım takvimi

Bakım sıklığı projenin kullanım yoğunluğuna ve risk seviyesine göre belirlenir.

Önerilen yaklaşım:

- Güvenlik bildirimlerini düzenli takip etmek.
- Kritik güncellemeleri geciktirmemek.
- Bağımlılıkları periyodik incelemek.
- Yedekleme ve geri yükleme süreçlerini test etmek.
- Teknik borçları düzenli değerlendirmek.
- Sürüm ve bakım belgelerini güncel tutmak.

Bu takvim kesin hizmet seviyesi taahhüdü değildir.

17. Son ilke

SPINOZA yalnızca yeni özellikler ekleyerek değil, mevcut sistemin güvenli ve sürdürülebilir biçimde korunmasıyla gelişmelidir.

Her güncelleme, platformu daha güvenli ve daha kararlı hâle getirme sorumluluğu taşır.