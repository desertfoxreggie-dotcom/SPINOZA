SPINOZA — Veritabanı Mimarisi

Belge sürümü: 0.2
Durum: Taslak
Proje: SPINOZA
Amaç: Edebiyat, bilim, araştırma ve topluluk platformunun veri altyapısını tanımlamak.

---

1. Temel mimari ilkeler

Veritabanı mimarisi aşağıdaki ilkelerle oluşturulacaktır:

- İlişkisel veritabanı kullanılacaktır.
- Ana veritabanı adayı PostgreSQL'dir.
- Mimari, mümkün olduğunca belirli bir barındırma sağlayıcısına bağımlı olmayacaktır.
- Ana kayıtların kimlikleri UUID olacaktır.
- Tarih ve saat bilgileri UTC olarak saklanacaktır.
- İlişkiler yabancı anahtarlarla korunacaktır.
- Tekrarlanan veriler mümkün olduğunca önlenecektir.
- Büyük veri listelerinde sayfalama uygulanacaktır.
- Kullanıcıların özel verileri herkese açık olmayacaktır.
- Yetkisiz veri erişimi engellenecektir.
- Yedekleme ve geri yükleme süreçleri tasarlanacaktır.

2. Kullanıcı ve yetkilendirme tabloları

2.1 users

Kullanıcıların temel hesap bilgilerini tutar.

Alanlar:

- id
- username
- email
- auth_provider
- auth_provider_user_id
- account_status
- email_verified_at
- created_at
- updated_at
- deleted_at

Notlar:

- Harici kimlik doğrulama hizmeti kullanılırsa parola özeti bu tabloda tutulmayacaktır.
- Kullanıcı adı benzersiz olacaktır.
- E-posta adresi için benzersizlik ve doğrulama kuralları uygulanacaktır.
- Silinen hesaplar için silme ve anonimleştirme politikası uygulanacaktır.

2.2 profiles

Kullanıcıların herkese veya seçtikleri kişilere gösterebildikleri profil bilgilerini tutar.

Alanlar:

- id
- user_id
- display_name
- biography
- avatar_path
- profile_visibility
- preferred_language
- created_at
- updated_at

2.3 roles

Sistem rollerini tanımlar.

Örnek roller:

- founder
- administrator
- moderator
- reviewer
- user

2.4 permissions

Sistemde yapılabilecek işlemleri tanımlar.

Örnekler:

- user.manage
- publication.review
- publication.publish
- moderation.manage
- community.manage
- system.configure
- analytics.view

2.5 role_permissions

Roller ile izinler arasındaki ilişkiyi tutar.

Alanlar:

- role_id
- permission_id

2.6 user_roles

Kullanıcılara atanmış rolleri tutar.

Alanlar:

- user_id
- role_id
- assigned_by
- assigned_at

2.7 user_permission_overrides

Belirli kullanıcılara özel izin veya kısıtlama tanımlar.

Alanlar:

- id
- user_id
- permission_id
- effect
- assigned_by
- reason
- expires_at
- created_at

Kurucu yetkisi: SPINOZA'nın kurucusu en üst yönetim yetkisine sahip olacaktır. Yönetici atama ve görevden alma yetkisi yalnızca kurucuda bulunacaktır. Alt roller kendilerini yükseltemeyecek ve kurucunun yetkilerini değiştiremeyecektir. Kurucu hesabının ilk oluşturulması ve kurtarılması özel güvenlik prosedürleriyle korunacaktır.

3. Yayın ve içerik tabloları

3.1 publications

Edebî ve bilimsel yayınların ortak temel bilgilerini tutar.

Alanlar:

- id
- publication_type
- status
- author_id
- language
- visibility
- created_at
- updated_at
- published_at
- deleted_at

Yayın türleri:

- literary
- scientific

Yayın durumları:

- draft
- submitted
- under_review
- approved
- rejected
- published
- archived
- withdrawn

3.2 publication_versions

Yayınların değişiklik geçmişini ve sürümlerini tutar.

Alanlar:

- id
- publication_id
- version_number
- content
- change_summary
- created_by
- created_at

Yayınların geçmiş sürümleri gerektiğinde incelenebilmelidir.

3.3 literary_metadata

Edebî yayınlara özgü bilgileri tutar.

Alanlar:

- publication_id
- literary_type
- genre
- subtitle
- series_id
- chapter_number

3.4 scientific_metadata

Bilimsel yayınlara özgü bilgileri tutar.

Alanlar:

- publication_id
- discipline
- subdiscipline
- abstract_tr
- abstract_en
- keywords
- methodology
- findings
- discussion
- conclusion
- funding_statement
- conflict_of_interest
- ethics_statement
- consent_statement
- data_availability
- author_contributions

Bilimsel makalelerde gerekli bölümler yayın türüne göre değişebilir.

3.5 publication_authors

Bir yayına katkıda bulunan yazarları ve yazar sıralamasını tutar.

Alanlar:

- publication_id
- user_id
- author_order
- contribution_description
- invitation_status

3.6 publication_relations

Yayınlar arasındaki ilişkileri tutar.

Örnekler:

- devamı
- önceki bölüm
- çevirisi
- düzeltmesi
- yanıtı

3.7 tags

Platform etiketlerini tutar.

Alanlar:

- id
- name_tr
- name_en
- created_at

3.8 publication_tags

Yayınlarla etiketler arasındaki ilişkiyi tutar.

Alanlar:

- publication_id
- tag_id

4. Moderasyon ve akademik değerlendirme

4.1 moderation_cases

Yayınların moderasyon başvurularını ve inceleme süreçlerini tutar.

Alanlar:

- id
- publication_id
- submitted_by
- assigned_moderator_id
- status
- decision
- decision_reason
- submitted_at
- decided_at

4.2 moderation_history

Moderasyon sürecindeki tüm önemli işlemleri kaydeder.

Alanlar:

- id
- moderation_case_id
- actor_id
- action
- details
- created_at

4.3 peer_reviews

İsteğe bağlı akademik hakem değerlendirmesi sürecini tutar.

Alanlar:

- id
- publication_id
- review_type
- status
- invited_at
- deadline_at
- completed_at

4.4 peer_review_reports

Hakem raporlarını tutar.

Alanlar:

- id
- peer_review_id
- reviewer_id
- recommendation
- report_content
- submitted_at

Hakem kimliği, rapor gizliliği ve çıkar çatışması kuralları uygulanacaktır. Akademik hakem değerlendirmesi ile platform moderasyonu birbirinden ayrı süreçler olacaktır.

5. Etkileşim tabloları

5.1 comments

Yayınlara yapılan yorumları tutar.

Alanlar:

- id
- publication_id
- user_id
- parent_comment_id
- content
- status
- created_at
- updated_at
- deleted_at

5.2 follows

Kullanıcı takip ilişkilerini tutar.

Alanlar:

- follower_id
- followed_id
- created_at

5.3 reactions

Yayın ve yorumlara verilen tepkileri tutar.

Alanlar:

- id
- user_id
- publication_id
- comment_id
- reaction_type
- created_at

Bir tepki ya bir yayına ya da bir yoruma bağlı olacaktır. İkisine birden bağlanması engellenecektir.

5.4 notifications

Bildirimleri tutar.

Alanlar:

- id
- user_id
- notification_type
- title
- content
- related_publication_id
- related_user_id
- read_at
- created_at

6. Topluluk tabloları

6.1 communities

Toplulukları tutar.

Alanlar:

- id
- name
- description
- visibility
- created_by
- created_at

6.2 community_members

Topluluk üyeliklerini tutar.

Alanlar:

- community_id
- user_id
- community_role
- joined_at

6.3 community_posts

Topluluk gönderilerini tutar.

Alanlar:

- id
- community_id
- user_id
- content
- status
- created_at
- updated_at

Topluluk yöneticiliği, platform genelindeki yönetim yetkisi sağlamaz.

7. Özel mesajlaşma tabloları

7.1 conversations

Bire bir konuşmaları tutar.

Alanlar:

- id
- created_at
- updated_at

7.2 conversation_members

Konuşmanın katılımcılarını tutar.

Alanlar:

- conversation_id
- user_id
- joined_at
- archived_at

İlk sürümde grup sohbeti bulunmayacaktır.

7.3 messages

Mesajları tutar.

Alanlar:

- id
- conversation_id
- sender_id
- content
- message_status
- created_at
- edited_at
- deleted_at

Mesaj silme, saklama ve yasal kayıt politikaları ayrıca belirlenecektir. Mesajların özel erişim kuralları olacaktır.

8. Kişisel çalışma alanı tabloları

8.1 reading_lists

Kullanıcıların okuma listelerini tutar.

Alanlar:

- id
- user_id
- name
- visibility
- created_at

8.2 reading_list_items

Okuma listelerindeki yayınları tutar.

Alanlar:

- id
- reading_list_id
- publication_id
- added_at

8.3 reading_progress

Kullanıcının okuma ilerlemesini tutar.

Alanlar:

- id
- user_id
- publication_id
- section_reference
- progress_value
- updated_at

8.4 bookmarks

Kaydedilen yayınları tutar.

Alanlar:

- id
- user_id
- publication_id
- created_at

8.5 private_notes

Kullanıcının özel notlarını tutar.

Alanlar:

- id
- user_id
- title
- content
- created_at
- updated_at

8.6 writing_goals

Kullanıcının yazma hedeflerini tutar.

Alanlar:

- id
- user_id
- goal_type
- target_value
- current_value
- start_date
- end_date

Bu tabloların verileri varsayılan olarak özel olacaktır.

9. Güvenlik ve denetim tabloları

9.1 reports

Kullanıcı şikâyetlerini tutar.

Alanlar:

- id
- reporter_id
- reported_user_id
- publication_id
- comment_id
- reason
- description
- status
- created_at
- resolved_at

9.2 audit_logs

Önemli yönetim ve güvenlik işlemlerinin kayıtlarını tutar.

Alanlar:

- id
- actor_id
- action
- target_type
- target_id
- details
- created_at

Gizli bilgiler, parolalar, erişim anahtarları ve oturum belirteçleri denetim kayıtlarına yazılmayacaktır.

9.3 user_blocks

Kullanıcı engelleme ilişkilerini tutar.

Alanlar:

- blocker_id
- blocked_id
- created_at

9.4 user_sessions

Oturum bilgilerini tutar.

Alanlar:

- id
- user_id
- session_provider_id
- device_description
- created_at
- last_active_at
- expires_at
- revoked_at

Oturum belirteçleri düz metin olarak saklanmayacaktır. Harici kimlik doğrulama sağlayıcısı oturumları yönetiyorsa bu tablo yalnızca gerekli oturum yönetimi metaverisini tutacaktır.

10. Veri bütünlüğü kuralları

- Birincil anahtarlar UUID olacaktır.
- Yabancı anahtar ilişkileri tanımlanacaktır.
- Benzersiz olması gereken alanlara UNIQUE kısıtları eklenecektir.
- Zorunlu alanlar NOT NULL olarak tanımlanacaktır.
- Durum alanları kontrollü değerlerden oluşacaktır.
- Kullanıcı kendi yetkisini yükseltemeyecektir.
- Yayın onayı olmadan edebî ve bilimsel içerik yayımlanamayacaktır.
- Silme işlemlerinde ilişkili kayıtların korunması veya silinmesi için açık kurallar bulunacaktır.
- Kritik yönetim işlemleri denetim kayıtlarına yazılacaktır.

11. Performans ve ölçeklenebilirlik

- Sık aranan alanlara uygun indeksler eklenecektir.
- Büyük listelerde sayfalama kullanılacaktır.
- Arama sistemi veritabanından bağımsız bir bileşene dönüştürülebilecek şekilde tasarlanacaktır.
- Yoğun bildirim işlemleri arka plan görevlerine aktarılabilecektir.
- Önbellekleme gerektiğinde devreye alınacaktır.
- Veritabanı yedekleri düzenli alınacak ve geri yükleme testleri yapılacaktır.
- İlk hedef 15–20 eşzamanlı kullanıcı olsa da mimari büyümeye uygun tasarlanacaktır.
- 10.000 kayıtlı kullanıcı ve 500 eşzamanlı kullanıcı hedefi performans testleriyle doğrulanacaktır. Bu hedefler garanti değildir.

12. Henüz kesinleştirilmeyen konular

Aşağıdaki konular uygulama geliştirmeye başlamadan önce karara bağlanacaktır:

1. Kimlik doğrulama sağlayıcısı.
2. Veritabanı barındırma sağlayıcısı.
3. Dosya yükleme ve depolama altyapısı.
4. Akademik hakem seçimi ve uygunluk koşulları.
5. Mesajların saklanma ve silinme politikası.
6. Yaş doğrulama ve reşit olmayan kullanıcıların korunması.
7. Yedekleme sıklığı ve saklama süresi.
8. Arama altyapısı.
9. Veri silme, anonimleştirme ve dışa aktarma süreçleri.
10. Veritabanı yedekliliği ve felaket kurtarma planı.

---

Önemli: Bu belge mimari taslaktır. Henüz SQL tabloları oluşturulmamıştır. Veritabanının gerçek uygulaması, teknoloji seçimi ve güvenlik incelemesi tamamlandıktan sonra yapılacaktır.