# ISO/IEC 27001:2022 Projesi — Bilgi Güvenliği Yönetim Sistemi Denetimi

**Dil:** Türkçe | [English](./README.md)

## Proje Kimliği

- **Yazar:** Mehmet Yusuf Serin (Ahmet Hamza Çağrıcı ile birlikte denetçi)
- **Denetlenen kurum:** anonimleştirilmiş (gerçek isim yer tutucu ile değiştirildi)
- **Uygulama türü:** Anonimleştirilmiş bir kurum üzerinde ders kapsamında yapılan iç denetim alıştırması — akredite sertifikasyon denetimi değildir
- **Standard:** ISO/IEC 27001:2022

## Kapsam

İç denetim raporuna göre:

- **Fiziksel kapsam:** Kurumun İstanbul merkezi ofisi, sunucu odası ve açık ofis çalışma alanları
- **Organizasyonel kapsam:** Yazılım Geliştirme, Sistem ve Ağ Yönetimi, İnsan Kaynakları ve İdari İşler birimleri
- **Teknolojik kapsam:** Şirket içi sunucular, bulut hizmet sağlayıcıları (AWS, DigitalOcean), personel bilgisayarları ve ağ altyapısı
- **Hariç tutulanlar:** Ankara'daki satış irtibat ofisi, bilgi işlem altyapısı merkezi sisteme bağlı olmadığı için kapsam dışı bırakıldı

## Metodoloji

Denetim ISO 19011 (Yönetim Sistemleri Denetimi Kılavuzu) referans alınarak yürütüldü:

1. **Belge incelemesi:** Bilgi güvenliği politikası ve ilgili prosedürler; risk kaydı ve Uygulanabilirlik Bildirgesi (SoA); önceki dış denetim ve sızma testi raporları
2. **Saha gözlemi:** Fiziksel güvenlik (geçiş turnikeleri, sunucu odası girişi); mesai saatleri içinde temiz masa / temiz ekran habersiz kontrolleri
3. **Personel mülakatları:** Sistem Yöneticisi (yedekleme ve yama yönetimi), Yazılım Ekip Lideri (güvenli yazılım geliştirme), İK Uzmanı (işe giriş/çıkış güvenlik prosedürleri)

## Risk Değerlendirme Yaklaşımı

Riskler Olasılık (1–5) × Etki (1–5) = Risk Skoru şeklinde puanlandı ve risk kaydına kaydedildi. Sekiz risk kaydedildi. Seviye etiketleri kaynak RT 2 dosyasında olduğu gibi kullanılmaktadır; kaynak etiketlerde bazı puan aralıklarıyla Tutarsızlıklar bulunmaktadır (örneğin, R-003 skoru 10 ve Yüksek, R-005 skoru 12 ve Orta olarak etiketlenmiştir).

| ID | Varlık Grubu | Varlık | Tehdit | Zafiyet | Olasılık | Etki | Skor | Seviye | Karar | Sahip |
|---|---|---|---|---|---|---|---|---|---|---|
| R-001 | Donanım | Merkez Sunucu Odası | Su baskını / sel | Oda zemin katta, su sensörü yok | 3 | 5 | 15 | Yüksek | Azaltma (planla) | İdari İşler Müdürü |
| R-002 | Veri | Müşteri Veritabanı | Fidye yazılımı | Yedekler çevrimdışı değil, ağa bağlı | 4 | 5 | 20 | Kritik | Azaltma (planla) | Sistem Yöneticisi |
| R-003 | Hizmet | Bulut hizmetleri (AWS) | Hizmet kesintisi / veri kaybı | SLA kurtarma süreleri belirsiz | 2 | 5 | 10 | Yüksek | Azaltma (planla) | CTO |
| R-004 | Donanım | Personel dizüstü bilgisayarları | Çalma / kayıp | Bazı cihazlarda BitLocker disk şifrelemesi aktif değil | 3 | 3 | 9 | Orta | Azaltma | Bilgi İşlem |
| R-005 | Yazılım | Web Uygulaması | SQL Injection | SDLC'de güvenlik testi yapılmıyor | 3 | 4 | 12 | Orta | Azaltma | Yazılım Lideri |
| R-006 | İnsan | Yazılım Ekibi | Sosyal mühendislik / Oltalama (phishing) | Personel hileli mesaj saldırılarına karşı eğitimsiz olabilir | 2 | 3 | 6 | Düşük | Kabul Et | İK Müdürü |
| R-007 | Doküman | Fiziksel Arşiv | Yangın | Yangın söndürme tüpleri var, otomatik sistem yok | 1 | 5 | 5 | Düşük | Kabul Et | İdari İşler |
| R-008 | Erişim | VPN Bağlantısı | Yetkisiz erişim | Basit şifreler, 2FA yok | 4 | 3 | 12 | Orta | Azaltma | Sistem Yöneticisi |

**Puanlama aralıkları (projenin kendi Etki ve Olasılık sayfasından):** Etki 1 Önemli değil … 5 Felaket; Olasılık 1 Uzak … 5 Çok Olası.

**Özet:** 1 Kritik, 2 Yüksek, 3 Orta, 2 Düşük (toplam 8).

**Temel gözlem:** Riskler tanımlanıp puanlandı ancak Risk İşleme Planı şablonu boş bulundu ve risk sahipleri atanmamış — yani riskler kağıt üzerinde belgelendi ancak gerçekten tedbir alınmadı.

## Risk Matrisi (projenin kendi risk kaydı verilerinden)

![Risk Matrisi](./assets/charts/iso_risk_matrix.png)

## Temel Denetim Bulguları

| # | Bulgu | Şiddet | Standart Referansı |
|---|---|---|---|
| 1 | Risk İşleme Planı eksik — şablon boş, risk sahibi atanmamış | Büyük | Madde 6.1.3 |
| 2 | Bulut hizmet sözleşmeleri (AWS, DigitalOcean) güvenlik ve SLA maddelerinde eksiklik (veri konumu, yedekleme sıklığı, çıkışta veri silme) | Küçük | Ek A 5.23 |
| 3 | Güvenli yazılım geliştirme testi (SAST/DAST) üretime çıkıştan önce yapılmadı | Küçük | Ek A 8.29 |
| 4 | Antivirüs güncellemeleri merkezi olarak zorunlu değil | Gözlem | Ek A 8.7 |

**Denetim sonucu:** 1 Büyük, 2 Küçük, 1 Gözlem.

![Bulguların Şiddetine Göre Dağılımı](./assets/charts/iso_findings.png)

## Önemli Kontroller (Ek-A / Maddeler)

Denetim kontrol listesi ve iç denetim raporundan:

| Kontrol | Adı | Durum | Kanıt / Notlar |
|---|---|---|---|
| 5.1 | Bilgi güvenliği politikaları | Uygulandı | Politika yayınlandı, üst yönetim onayıyla |
| 5.8 | Proje yönetiminde bilgi güvenliği | Uygulandı | Proje planlarına güvenlik adımları entegre edildi |
| 5.19–5.22 | Tedarikçi ve üçüncü taraf güvenliği | Uygulandı (kısmi) | Tedarikçi listesi var, gizlilik sözleşmeleri imzalı |
| 5.23 | Bulut hizmetleri için bilgi güvenliği | Uyumsuzluk (NC-02) | AWS/DigitalOcean sözleşmelerinde güvenlik/SLA eksikliği |
| 5.24–5.27 | Olay yönetimi | Uygulandı | Yıllık tatbakat yapıldı, müdahale planı var |
| 5.34 | Gizlilik ve kişisel verilerin korunması | Uygulandı | Aydınlatma metinleri ve veri envanteri mevcut |
| 6.1 | Güvenlik sorgulama / tarama (işe alım) | Uygulandı | Adli sicil ve referans kontrolü |
| 6.3 | Farkındalık, eğitim ve öğretim | Uygulandı | Oryantasyon eğitim kayıtları ve sınav sonuçları |
| 6.5 | Ayrılma/değişiklik sonrası sorumluluklar | Uygulandı | Ayrılan personelin yetkileri aynı günde kapatıldı |
| 7.1 | Fiziksel güvenlik sınırları | Uygulandı | Ofis girişinde kartlı geçiş ve kamera sistemi |
| 7.7 | Temiz masa ve temiz ekran | Uygulandı | Denetimde uyumlu görüldü |
| 7.14 | Ekipmanın güvenli imhası veya tekrar kullanımı | Kısmi olarak belirtildi | Eski diskler imha öncesi temizleniyor |
| 8.7 | Kötü amaçlı yazılıma karşı koruma | Gözlem (NC-04) | Antivirüs yüklü ancak güncellemeler manuel |
| 8.9 | Konfigürasyon yönetimi | Uygulandı | Sunucular standart imajlar üzerinden kuruluyor |
| 8.20 | Ağ güvenliği | Uygulandı | Güvenlik duvarı kuralları aktif, misafir ağı izole |
| 8.15 | Kayıt tutma (loglama) | Uygulandı | Sunucu ve erişim logları yasal süreyle saklanıyor |
| 8.16 | İzleme faaliyetleri | Belirtilmiş | SIEM üzerinde anomali alarmları tanımlı |
| 8.28 | Güvenli kodlama kuralları | Uygulanmadı | SAST raporu sunulmadı |
| 8.29 | Geliştirme ve kabul aşamasında güvenlik testleri | Uygulanmadı (NC-03) | SAST/DAST yapılmadı |

![Kontrol Durumu (denetlenen örneklem)](./assets/charts/iso_controls.png)

## Uyumsuzluk Kayıt Defteri

| ID | Sorun | Referans | Şiddet | Durum | Sahip | İyileştirme Eylemi |
|---|---|---|---|---|---|---|
| NC-01 | Risk İşleme Planı oluşturulmadı; şablon boş | Madde 6.1.3 | Büyük | Açık | Bilgi İşlem Müdürü | Tedbir planı hazırlanacak, risk sahipleri atanacak, tarihler belirlenecek |
| NC-02 | Bulut sağlayıcı sözleşmelerinde güvenlik ve SLA maddeleri eksik | Ek A 5.23 | Küçük | Açık | Satın Alma ve IT Yönetimi | Sözleşmeler incelenecek; güvenlik, yedekleme, veri silme eklenecek |
| NC-03 | Güvenli yazılım geliştirme testi (SAST/DAST) yapılmadı | Ek A 8.29 | Küçük | Açık | Yazılım Lideri | Otomatik güvenlik taraması CI/CD'ye entegre edilecek |
| NC-04 | Antivirüs güncellemeleri merkezi olarak zorunlu değil | Ek A 8.7 | Gözlem | Açık | Sistem Yöneticisi | Merkezi otomatik güncelleme konsolu üzerinden yapılandırılacak |

Bulgu numaraları, ayrıntılı denetim bulgularına göre düzenlenmiştir.

## Teslimatlar

- Maddeler ve Ek-A kontrollerine uygunluk denetim listesi
- Risk kaydı (8 risk, Olasılık × Etki puanlaması)
- Risk İşleme Planı şablonu (boş bulundu — Büyük uyumsuzluk NC-01)
- İç denetim raporu
- Uyumsuzluk kaydı (4 madde)

## Edindiğim Deneyim

- ISO 19011 çerçevesinde bir ISO 27001 iç denetiminin nasıl planlandığını ve yürütülmesini (belge incelemesi, saha gözlemi, personel mülakatları)
- Olasılık × Etki risk matrisinin nasıl oluşturulduğunu ve yorumlandığını
- Risk belgelendirmesi ile risk tedbiri arasındaki fark — boş bir tedbir planı Büyük bir uyumsuzluktur
- Ek A:2022 kontrollerinin gerçek kurumsal kanıtlarla nasıl eşlendiğini (politika, log, sözleşme, eğitim kayıtları)
- Risk sahipliğinin ve Yönetim Gözden Geçirmesi'nin PDCA döngüsünü kapatmasındaki önemini

## Sınırlamalar

- Kaynak dosyalarda Risk İşleme Planı boş; sonrası risk puanları veya kalıntı risk değerleri yok
- Kaynaklarda nicel kanıt (örneğin denetlenen cihaz sayısı, log hacmi) bulunmuyor
- Kaynaklardaki kurum ve kişisel isimler portföyde yer tutucu ile anonimleştirildi

---
