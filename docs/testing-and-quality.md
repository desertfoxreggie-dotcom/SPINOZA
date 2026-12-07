SPINOZA — Test, Kalite Güvencesi ve Hata Yönetimi

Belge sürümü: 0.1
Durum: Taslak
Proje: SPINOZA

1. Amaç

Bu belgenin amacı SPINOZA platformunun güvenilir, güvenli, erişilebilir ve tutarlı biçimde çalışmasını sağlamaktır.

Test süreci yalnızca kodun çalışıp çalışmadığını kontrol etmeyecektir. Kullanıcı deneyimi, veri bütünlüğü, güvenlik, performans ve içerik doğruluğu da değerlendirilecektir.

Temel ilkeler:

- Hataları mümkün olduğunca erken tespit etmek.
- Kritik işlemleri otomatik testlerle korumak.
- Kullanıcı verilerinin kaybolmasını önlemek.
- Yetkisiz erişimi engellemek.
- Mobil ve masaüstü uyumluluğunu doğrulamak.
- Yayın öncesinde tekrarlanabilir test süreçleri oluşturmak.
- Her önemli değişiklikten sonra mevcut özellikleri yeniden kontrol etmek.

2. Test stratejisi

Testler aşağıdaki katmanlarda yürütülecektir:

1. Birim testleri.
2. Bileşen testleri.
3. API testleri.
4. Veritabanı testleri.
5. Entegrasyon testleri.
6. Uçtan uca testler.
7. Güvenlik testleri.
8. Performans testleri.
9. Erişilebilirlik testleri.
10. Mobil uyumluluk testleri.
11. Kullanıcı kabul testleri.

Her test türü kendi amacına uygun biçimde uygulanacaktır.

3. Birim testleri

Küçük ve bağımsız işlevlerin doğru çalıştığı doğrulanacaktır.

Örnekler:

- Tarih biçimlendirme.
- Kullanıcı adı doğrulama.
- Form doğrulama.
- Yetki hesaplama.
- Yayın durumu kontrolü.
- Puanlama ve sıralama işlemleri.
- Arama filtreleri.
- Bildirim tercihleri.
- Veri dönüştürme işlemleri.

İlk teknoloji adayı olarak Vitest değerlendirilecektir.

Kritik iş mantığı test edilmeden tamamlanmış kabul edilmeyecektir.

4. Bileşen testleri

Arayüz bileşenlerinin beklenen davranışları doğrulanacaktır.

Test edilecek bileşenler:

- Butonlar.
- Formlar.
- Giriş alanları.
- Açılır menüler.
- Modal pencereler.
- Navigasyon.
- Yayın kartları.
- Yorum alanları.
- Bildirim bileşenleri.
- Grafik görüntüleyicileri.

Kullanıcı etkileşimleri ve hata durumları test edilmelidir.

5. API testleri

Backend API uç noktaları test edilecektir.

Kontrol edilecek konular:

- Doğru istek ve yanıt biçimleri.
- Geçersiz verilerin reddedilmesi.
- Yetkisiz işlemlerin engellenmesi.
- Oturum kontrolü.
- Rol ve izin denetimi.
- Hata kodları.
- İstek sınırlandırması.
- Tekrarlanan isteklerin güvenli işlenmesi.

API testleri hem başarılı hem başarısız senaryoları kapsamalıdır.

6. Veritabanı testleri

Veritabanı bütünlüğü kritik önceliktir.

Testler:

- Yabancı anahtar ilişkileri.
- Benzersiz alanlar.
- NULL kısıtları.
- Veri türleri.
- Silme davranışları.
- Migration işlemleri.
- Transaction yönetimi.
- Eşzamanlı değişiklikler.
- Sayfalama.
- İndeks performansı.

Migration işlemleri önce test ortamında uygulanmalıdır.

Üretim veritabanında geri dönüş planı olmadan değişiklik yapılmamalıdır.

7. Kimlik doğrulama testleri

Aşağıdaki senaryolar kontrol edilecektir:

- Başarılı kayıt.
- Hatalı kayıt.
- E-posta doğrulama.
- Başarılı giriş.
- Hatalı parola.
- Oturum süresinin dolması.
- Oturum kapatma.
- Hesap kurtarma.
- Şüpheli giriş.
- İki aşamalı doğrulama.
- Başka kullanıcının hesabına erişim girişimi.

Hassas kimlik bilgileri test kayıtlarında açık biçimde tutulmayacaktır.

8. Yetkilendirme testleri

Rol ve izin sisteminin güvenilirliği ayrıca test edilecektir.

Örnek senaryolar:

- Normal kullanıcı yönetim paneline erişemez.
- Topluluk yöneticisi platform genelinde moderasyon yapamaz.
- Moderatör kendisine verilmemiş yetkileri kullanamaz.
- Kullanıcı başka bir kişinin özel taslağını göremez.
- Kullanıcı kendi yetkisini yükseltemez.
- Proje katılımcısı yalnızca izin verilen alanları düzenleyebilir.
- Kurucu yetkileri güvenli biçimde korunur.
- Yetki iptali sonrasında eski erişim kullanılamaz.

Arayüz kontrolleri tek başına yetkilendirme testi sayılmayacaktır.

9. Edebiyat modülü testleri

Test senaryoları:

- Eser oluşturma.
- Taslak kaydetme.
- Eser düzenleme.
- Yayına gönderme.
- Moderatör onayı.
- Moderatör reddi.
- Yorum yapma.
- Tepki verme.
- Eser silme talebi.
- Bölüm ekleme.
- Bölüm sıralama.
- Uzun metin görüntüleme.
- Eser dışa aktarma.

Eserlerin moderatör onayı olmadan yayımlanması engellenmelidir.

10. Bilim modülü testleri

Test senaryoları:

- Bilimsel yayın oluşturma.
- Zorunlu alan doğrulama.
- Özet görüntüleme.
- Kaynakça oluşturma.
- APA ve IEEE biçimleri.
- LaTeX ifadeleri.
- Grafik görüntüleme.
- CSV verisi işleme.
- PDF dışa aktarma.
- Etik açıklamalar.
- Moderasyon.
- Hakem değerlendirme süreci.
- Yayın sürüm geçmişi.

Matematiksel ifadelerin ve grafiklerin farklı ekran boyutlarında doğru görüntülenmesi kontrol edilecektir.

11. Ortak çalışma testleri

- Proje oluşturma.
- Katılımcı daveti.
- Daveti kabul etme.
- Daveti reddetme.
- Yetki atama.
- Yetki iptali.
- Bölüm düzenleme.
- Değişiklik geçmişi.
- Öneri kabulü.
- Öneri reddi.
- Görev atama.
- Projeden ayrılma.
- Katılımcıyı projeden çıkarma.
- Sürüm çakışması.

Katılımcıların birbirlerinin çalışmalarını izinsiz değiştirmesi engellenmelidir.

12. Arama ve bildirim testleri

Arama testleri:

- Türkçe arama.
- İngilizce arama.
- Türkçe karakterler.
- Yazım hataları.
- Kategori filtreleri.
- Tarih filtreleri.
- Sıralama.
- Özel içeriklerin gizliliği.

Bildirim testleri:

- Doğru kullanıcıya ulaşma.
- Okundu durumu.
- Okunmadı durumu.
- Bildirim tercihleri.
- E-posta tercihi.
- Tekrarlanan bildirimler.
- Bildirim bağlantıları.
- Bildirim silme.

13. Güvenlik testleri

Aşağıdaki güvenlik alanları incelenecektir:

- SQL enjeksiyonu.
- XSS.
- CSRF.
- Kimlik doğrulama açıkları.
- Yetki yükseltme.
- Oturum güvenliği.
- İstek sınırlandırması.
- Dosya yükleme güvenliği.
- Gizli anahtarların korunması.
- Hassas veri sızıntısı.
- Bağımlılık güvenlik açıkları.

Güvenlik testleri düzenli olarak tekrarlanmalıdır.

Üretim sisteminde izinsiz veya kontrolsüz saldırı simülasyonları yapılmayacaktır.

14. Performans testleri

Performans yalnızca ana sayfanın açılma hızıyla ölçülmeyecektir.

İncelenecek alanlar:

- Ana sayfa yanıt süresi.
- API yanıt süreleri.
- Arama performansı.
- Veritabanı sorguları.
- Uzun yayınların görüntülenmesi.
- Grafiklerin yüklenmesi.
- Bildirim işlemleri.
- Eşzamanlı kullanıcı yükü.

Hedefler:

- Başlangıçta 15–20 eşzamanlı kullanıcıyı desteklemek.
- Mimariyi 10.000+ kayıtlı kullanıcıya uygun tasarlamak.
- İleri aşamada 500 eşzamanlı kullanıcıyı yük testleriyle doğrulamak.

Performans hedefleri ölçülebilir test sonuçlarına dayanmalıdır.

15. Mobil ve tarayıcı testleri

Platform aşağıdaki ortam sınıflarında test edilecektir:

- Android telefonlar.
- iPhone.
- Tablet.
- Masaüstü tarayıcılar.
- Mobil tarayıcılar.

Kontroller:

- Menülerin açılması.
- Formların kullanılabilirliği.
- Metin okunabilirliği.
- Grafiklerin görüntülenmesi.
- Matematiksel ifadeler.
- Dokunmatik alanlar.
- Yatay taşma.
- Ekran boyutuna uyum.

Desteklenecek tarayıcı sürümleri ayrıca belirlenecektir.

16. Erişilebilirlik testleri

Hedef WCAG 2.2 AA'dır.

Kontroller:

- Klavye ile gezinme.
- Odak sırası.
- Renk kontrastı.
- Ekran okuyucu desteği.
- Form etiketleri.
- Hata mesajları.
- Başlık hiyerarşisi.
- Görsel alternatif metinleri.
- Yakınlaştırma.
- Hareket azaltma.

Otomatik kontrollerin yanında gerektiğinde manuel test yapılacaktır.

17. Kullanıcı kabul testleri

Gerçek kullanıcı senaryoları üzerinden platformun kullanılabilirliği değerlendirilecektir.

Örnek senaryolar:

1. Yeni kullanıcı hesap oluşturur.
2. Profilini düzenler.
3. Bir edebî eser okur.
4. Bilimsel yayın arar.
5. Bir yazarı takip eder.
6. Kendi eserini taslak olarak kaydeder.
7. Eseri moderasyona gönderir.
8. Bildirimlerini yönetir.
9. Kişisel verilerini dışa aktarır.
10. Hesap silme talebi oluşturur.

Kullanıcıların işlemleri gereksiz karmaşıklık olmadan tamamlayabilmesi hedeflenir.

18. Hata sınıflandırması

Hatalar önem derecesine göre sınıflandırılacaktır.

Kritik

- Veri kaybı.
- Yetkisiz veri erişimi.
- Hesap güvenliğinin ihlali.
- Kritik sistemin çalışmaması.
- Yayın ve moderasyon güvenliğinin bozulması.

Yüksek

- Temel özelliklerin kullanılamaması.
- Yayın oluşturma veya düzenleme hataları.
- Yetki sisteminde ciddi sorun.
- Önemli veri tutarsızlığı.

Orta

- Bazı özelliklerin yanlış çalışması.
- Görsel düzen sorunları.
- Belirli tarayıcılarda işlev kaybı.

Düşük

- Küçük görsel kusurlar.
- Önemsiz metin hataları.
- Kullanımı engellemeyen tasarım sorunları.

19. Hata raporlama

Her hata kaydında mümkün olduğunca şu bilgiler bulunmalıdır:

- Hata numarası.
- Hatanın kısa başlığı.
- Açıklama.
- Etkilenen modül.
- Önem derecesi.
- Tekrarlama adımları.
- Beklenen davranış.
- Gerçekleşen davranış.
- Ortam bilgisi.
- Hata zamanı.
- Çözüm durumu.

Hata raporlarında parola, token veya gereksiz kişisel bilgiler bulunmamalıdır.

20. Düzeltme ve yeniden test

Hata düzeltme süreci:

1. Hata doğrulanır.
2. Kaynağı belirlenir.
3. Düzeltme hazırlanır.
4. İlgili testler çalıştırılır.
5. Önceden çalışan özellikler yeniden kontrol edilir.
6. Değişiklik onaylanır.
7. Dağıtım yapılır.
8. Üretim ortamı izlenir.

Kritik hatalar çözülmeden yeni sürüm yayımlanmamalıdır.

21. Otomatik test ve CI

GitHub Actions veya uygun bir alternatif değerlendirilecektir.

Her önemli değişiklikte mümkün olduğunca:

- Kod biçimi kontrolü.
- Tür kontrolü.
- Birim testleri.
- Bileşen testleri.
- API testleri.
- Derleme.
- Güvenlik kontrolleri.

çalıştırılacaktır.

Başarısız kritik testler dağıtımı engellemelidir.

22. Test verileri

Test ortamında gerçek kullanıcı verileri kullanılmamalıdır.

Test verileri:

- Sahte kullanıcı hesapları.
- Örnek edebî eserler.
- Örnek bilimsel yayınlar.
- Örnek yorumlar.
- Örnek projeler.
- Örnek bildirimler.

üzerinden oluşturulacaktır.

Test verileri gerçek kişilerin özel bilgilerini içermemelidir.

23. Yayın öncesi kontrol listesi

- [ ] Temel kayıt ve giriş testleri tamamlandı.
- [ ] Yetki sistemi test edildi.
- [ ] Edebiyat modülü test edildi.
- [ ] Bilim modülü test edildi.
- [ ] Moderasyon süreci test edildi.
- [ ] Arama testleri tamamlandı.
- [ ] Bildirimler test edildi.
- [ ] Mobil uyumluluk kontrol edildi.
- [ ] Erişilebilirlik kontrol edildi.
- [ ] Güvenlik testleri tamamlandı.
- [ ] Yedekleme ve geri yükleme denendi.
- [ ] Performans ölçümleri yapıldı.
- [ ] Kritik ve yüksek önem dereceli hatalar giderildi.
- [ ] Gizli bilgiler depoya eklenmedi.
- [ ] Üretim dağıtımı kontrol edildi.

24. Kalite ölçütleri

Platformun kalite durumu şu göstergelerle izlenecektir:

- Test başarı oranı.
- Kritik hata sayısı.
- Açık yüksek öncelikli hata sayısı.
- API hata oranı.
- Yanıt süreleri.
- Kullanıcı işlemlerinin başarı oranı.
- Güvenlik bulguları.
- Veri bütünlüğü hataları.
- Erişilebilirlik sorunları.

Tek başına yüksek test kapsamı yazılımın hatasız olduğunu kanıtlamaz.

25. Kesinleştirilecek konular

1. Otomatik test kapsamı.
2. Test ortamının sağlayıcısı.
3. Performans test araçları.
4. Güvenlik tarama araçları.
5. Hata takip yöntemi.
6. Tarayıcı destek politikası.
7. Yayın öncesi zorunlu testler.
8. Yedek geri yükleme test sıklığı.

---

Önemli: Bu belge kalite güvence taslağıdır. Gerçek test araçları ve zorunlu başarı eşikleri teknoloji seçimi ve ilk uygulama testlerinden sonra kesinleştirilecektir.