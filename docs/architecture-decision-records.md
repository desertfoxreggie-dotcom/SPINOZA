SPINOZA Mimari Karar Kayıtları ve Değişiklik Yönetimi Standardı

Belge sürümü: 0.1
Durum: Taslak
Belge sahibi: Reginald Rodion Özsoy
Proje: SPINOZA

1. Amaç

Bu belge, SPINOZA'nın teknik mimarisini etkileyen kararların nasıl alınacağını, kaydedileceğini, değerlendirileceğini ve gerektiğinde değiştirileceğini tanımlar.

Amaç; teknik kararların izlenebilir, gerekçeli, sürdürülebilir ve proje hedefleriyle uyumlu olmasını sağlamaktır.

2. Temel ilkeler

Mimari kararlar şu ilkelere dayanır:

- Güvenlik.
- Gizlilik.
- Bakım kolaylığı.
- Ölçeklenebilirlik.
- Performans.
- Erişilebilirlik.
- Taşınabilirlik.
- Düşük işletme maliyeti.
- Açık standartlar.
- Gereksiz teknik karmaşıklıktan kaçınma.

Bir teknoloji yalnızca popüler olduğu için seçilmemelidir.

3. Mimari Karar Kaydı (ADR)

Önemli teknik kararlar ayrı bir Mimari Karar Kaydı (ADR) olarak belgelenebilir.

Her ADR mümkün olduğunca şu alanları içermelidir:

1. Karar numarası.
2. Başlık.
3. Tarih.
4. Durum.
5. Bağlam ve ihtiyaç.
6. Değerlendirilen seçenekler.
7. Seçilen çözüm.
8. Seçim gerekçesi.
9. Beklenen avantajlar.
10. Bilinen dezavantajlar ve riskler.
11. Güvenlik ve gizlilik etkileri.
12. Alternatiflere göre değerlendirme.
13. İlgili belgeler ve kararlar.

4. ADR durumları

Her karar aşağıdaki durumlardan biriyle işaretlenebilir:

- Önerildi: Değerlendirme için sunulmuştur.
- Kabul edildi: Uygulanmasına karar verilmiştir.
- Reddedildi: Değerlendirilmiş ancak seçilmemiştir.
- Değiştirildi: Daha yeni bir kararla değiştirilmiştir.
- Geçersiz: Artık uygulanabilir değildir.
- Deneme: Sınırlı kapsamda test edilmektedir.

Taslak veya öneri durumundaki kararlar kesinleşmiş teknik standart gibi sunulmamalıdır.

5. Karar numaralandırması

ADR kayıtları benzersiz numaralara sahip olmalıdır.

Önerilen dosya düzeni:

"docs/adr/0001-example-decision.md"

Numaralar sıralı ilerler ve eski kayıtların numaraları yeniden kullanılmaz.

6. Karar kapsamı

ADR gerektirebilecek karar örnekleri:

- Programlama dili seçimi.
- Ön yüz ve arka yüz mimarisi.
- Veritabanı teknolojisi.
- Kimlik doğrulama sistemi.
- Barındırma sağlayıcısı.
- Dosya depolama sistemi.
- API tasarımı.
- Güvenlik mimarisi.
- Arama altyapısı.
- Önbellekleme yöntemi.
- Yedekleme stratejisi.
- Üçüncü taraf hizmet entegrasyonları.
- Veri taşıma ve geçiş yöntemleri.

Küçük ve geçici kod düzenlemeleri için ADR zorunlu değildir.

7. Seçeneklerin değerlendirilmesi

Alternatifler mümkün olduğunda şu ölçütlere göre karşılaştırılır:

- Toplam maliyet.
- Ücretsiz katman sınırları.
- Lisans koşulları.
- Güvenlik seviyesi.
- Gizlilik ve veri konumu.
- Performans.
- Ölçeklenebilirlik.
- Sağlayıcı bağımlılığı.
- Bakım gereksinimi.
- Geliştirici deneyimi.
- Yedekleme ve kurtarma imkânları.
- Taşınabilirlik.

Karar yalnızca kısa vadeli kolaylığa göre verilmemelidir.

8. Karar değişikliği

Bir mimari kararın değiştirilmesi gerektiğinde:

1. Mevcut karar belirlenir.
2. Değişiklik ihtiyacı açıklanır.
3. Yeni seçenekler değerlendirilir.
4. Güvenlik ve veri geçişi etkileri incelenir.
5. Yeni ADR oluşturulur.
6. Eski ADR'nin durumu güncellenir.
7. İlgili teknik belgeler güncellenir.
8. Gerekli testler tamamlanır.

Eski karar kayıtları silinmek yerine tarihçe olarak korunur.

9. Teknik değişikliklerin güvenliği

Mimari değişiklikler uygulanmadan önce olası riskler değerlendirilmelidir.

Özellikle:

- Kimlik doğrulama değişiklikleri.
- Yetkilendirme değişiklikleri.
- Veritabanı şeması değişiklikleri.
- Kişisel veri işleme değişiklikleri.
- Dosya depolama değişiklikleri.
- Güvenlik duvarı ve erişim politikaları.

gerektiğinde ayrı test ve geri dönüş planı gerektirir.

10. Veritabanı değişiklikleri

Veritabanı şemasında yapılan önemli değişiklikler sürümlendirilmelidir.

- Şema değişiklikleri migration dosyalarıyla yönetilmelidir.
- Üretim verileri üzerinde kontrolsüz değişiklik yapılmamalıdır.
- Geriye dönük uyumluluk değerlendirilmelidir.
- Veri kaybı riski incelenmelidir.
- Geri yükleme ve kurtarma yöntemleri test edilmelidir.

11. Üçüncü taraf hizmet kararları

Harici hizmet veya kütüphane seçilirken:

- Lisans koşulları incelenir.
- Veri işleme şartları değerlendirilir.
- Ücretsiz planın sınırları belirlenir.
- Hizmet kesintisi ihtimali dikkate alınır.
- Alternatif sağlayıcıya geçiş imkânı değerlendirilir.
- Gizli anahtarlar güvenli biçimde yönetilir.

Üçüncü taraf hizmetlerin sürekli ücretsiz veya kesintisiz olacağı varsayılmamalıdır.

12. Teknik borç

Hızlı geliştirme nedeniyle oluşan teknik borçlar kaydedilmelidir.

Her kayıt mümkün olduğunda:

- Sorunu.
- Etkilenen modülü.
- Güvenlik veya performans riskini.
- Geçici çözümü.
- Kalıcı çözüm önerisini.
- Önceliği

belirtmelidir.

Güvenlik açığı oluşturan teknik borçlar yüksek öncelikle ele alınır.

13. Mimari inceleme

Mimari belgeler belirli aralıklarla veya önemli bir değişiklikten sonra gözden geçirilmelidir.

İncelemede:

- Belgelerin güncelliği.
- Gerçek uygulamayla uyumluluk.
- Kullanılmayan kararlar.
- Yeni güvenlik riskleri.
- Sağlayıcı değişiklikleri.
- Performans sonuçları.
- Maliyet değişiklikleri

değerlendirilir.

14. Karar yetkisi

SPINOZA'nın kurucusu ve sahibi Reginald Rodion Özsoy, projenin mimari yönünü belirleme, teknik kararları onaylama, değiştirme veya iptal etme yetkisine sahiptir.

Teknik öneriler, test sonuçları ve uzman görüşleri karar sürecine katkı sağlayabilir; ancak proje içindeki nihai karar yetkisi kurucudadır.

Bu yetki, yürürlükteki mevzuatın ve kullanılan hizmetlerin bağlayıcı koşullarının dışına çıkma hakkı vermez.

15. Önerilen klasör yapısı

docs/
└── adr/
    ├── README.md
    ├── 0001-frontend-architecture.md
    ├── 0002-backend-architecture.md
    ├── 0003-database-technology.md
    └── 0004-authentication-provider.md

Yukarıdaki dosya adları örnektir. İlgili kararlar gerçekten alındığında oluşturulmalıdır.

16. Son ilke

SPINOZA'nın teknik mimarisi rastgele tercihlerle değil, belgelenmiş gerekçeler ve ölçülebilir sonuçlarla geliştirilmelidir.

Her önemli teknik kararın nedeni, etkisi ve gerektiğinde geri dönüş yolu bilinmelidir.