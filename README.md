# 🚲 Konya Mikromobilite Talep Tahmini
 
**Hava durumu ve konum özelliklerine dayalı mikromobilite talep tahmini ve operasyon destek sistemi: Konya örneği**
 
> Samsun Üniversitesi, Yazılım Mühendisliği Bölümü
> Veri Madenciliği Dersi (2025–2026) final projesi
 
---
 
## 📌 Proje hakkında
 
Paylaşımlı bisiklet ve e-scooter gibi mikromobilite sistemlerinde talep saate, güne, hava durumuna ve konuma göre büyük ölçüde değişir. Talep önceden bilinmediğinde bazı bölgelerde araç bulunamaz, bazılarında ise araçlar boşta bekler ya da şarjı biter.
 
Bu proje, Konya Büyükşehir Belediyesi'nin **2024–2025 kiralık bisiklet kayıtlarını** kullanarak şu soruyu cevaplar:
 
> **Konya'da bir konumdaki saatlik mikromobilite talebi, hava durumu ve konum özelliklerinden tahmin edilebilir mi?**
 
Elde edilen tahminler, araçların bölgelere dağıtımı ve şarj ekiplerinin yönlendirilmesi için karar desteğine dönüştürülür.
 
### Neden bisiklet verisi?
 
Türkiye'deki e-scooter operatörlerinin (Martı, BinBin vb.) yolculuk verileri kamuya açık değildir. Bu nedenle Konya bisiklet verisi, mikromobilite talebi için **vekil (proxy) veri** olarak kullanılmaktadır.
 
---
 
## 🗂️ Veri kaynakları
 
| Veri | İçerik | Kaynak |
|---|---|---|
| Kiralık bisiklet kayıtları (2024, 2025) | Yolculuk başlangıç/bitiş zamanı, süre, ücret, konum, mesafe, istasyon | [Konya Açık Veri Portalı](https://acikveri.konya.bel.tr/dataset/kiralik-bisiklet-kullanim-verileri) (CC BY 3.0) |
| Saatlik hava durumu | Sıcaklık, hissedilen sıcaklık, yağış, kar, rüzgar, nem | [Open-Meteo Historical Weather API](https://open-meteo.com) |
| Konum özellikleri *(planlanıyor)* | Bisiklet yoluna yakınlık, tramvay, üniversite ve merkeze uzaklık | [OpenStreetMap](https://www.openstreetmap.org) (`osmnx`) |
 
> ⚠️ Veri dosyaları depoya eklenmez. Excel dosyalarını portaldan indirip çalışma klasörüne koyun.
 
---
 
## 🧭 Sistem mimarisi
 
```
┌─────────────────────────┐   ┌──────────────────┐   ┌─────────────────────┐
│ Konya bisiklet kayıtları│   │ Open-Meteo hava  │   │ OpenStreetMap konum │
│      (2024–2025)        │   │     durumu       │   │     özellikleri     │
└───────────┬─────────────┘   └────────┬─────────┘   └──────────┬──────────┘
            └──────────────┬───────────┴────────────────────────┘
                           ▼
              İstasyon × saat talep tablosu
                           ▼
        ┌──────────────────────────────────────┐
        │ 1. Talep tahmin modeli (regresyon)   │
        └──────────────────┬───────────────────┘
                           ▼
        ┌──────────────────────────────────────┐
        │ 2. Karar kuralları                   │
        │    • bölgeye gereken araç sayısı     │
        │    • şarj ihtiyacı uyarısı           │
        └──────────────────┬───────────────────┘
                           ▼
        ┌──────────────────────────────────────┐
        │ 3. Harita paneli (isteğe bağlı)      │
        └──────────────────────────────────────┘
```
 
---
 
## 🔬 Yöntem ve ders konularıyla ilişkisi
 
| Ders konusu | Projedeki uygulaması |
|---|---|
| **KDD süreci** | Proje, problem tanımından yorumlamaya kadar KDD adımlarıyla yürütülür |
| **Veri türleri** | Değişkenler ölçek türüne göre ayrılır: istasyon (nominal), hava durumu kodu (ordinal), sıcaklık (interval), kiralama sayısı (ratio) |
| **Veri temizleme** | Süre dönüşümü, tarihe dönüşmüş mesafelerin ayıklanması, birim karışıklığının giderilmesi, IQR / Z-skoru ile aykırı yolculukların tespiti |
| **EDA** | Saat, gün, ay ve hava durumuna göre kullanım; istasyon popülerliği; korelasyon analizi |
| **Uzaklık ve kümeleme** | İstasyonların 24 saatlik kullanım profillerine göre K-Means / hiyerarşik kümeleme ile gruplanması, Silhouette skoru ile değerlendirme |
| **Sınıflandırma** | Saatin "yoğun / sakin" olarak sınıflandırılması: Karar Ağacı, KNN, Naive Bayes; F1 ve ROC-AUC karşılaştırması |
| **Regresyon** | İstasyon bazlı saatlik talep tahmini: doğrusal → polinomal regresyon; MAE, RMSE, R² ile değerlendirme |
 
### Test stratejisi
 
Model iki ayrı şekilde test edilir:
 
1. **Zamana göre test:** 2024 verisiyle eğitilir, 2025 tahmin edilir. Bu test, modelin geleceği ne kadar iyi tahmin ettiğini ölçer.
2. **Görülmemiş istasyon testi:** Model bazı istasyonlarla eğitilir, eğitimde hiç görmediği istasyonlarda test edilir. Bu test, modelin **yeni bir konuma** ne kadar iyi genellendiğini ölçer.
 
---
 
## 📁 Proje yapısı
 
```
├── notebooks/
│   └── 01_veri_inceleme.ipynb   # Veri yükleme, dönüşüm, kalite kontrolü, hava durumu
├── requirements.txt
└── README.md
```
 
## ✅ Proje adımları
 
| Adım | Notebook | Durum |
|---|---|---|
| 1. Veri inceleme, dönüşüm, kalite kontrolü, hava durumu | `01_veri_inceleme.ipynb` | ✅ Tamamlandı |
| 2. Temizleme, istasyon × saat tablosu, konum özellikleri | `02_hazirlik.ipynb` | ⏳ |
| 3. Keşifsel veri analizi ve istasyon kümelemesi | `03_eda_kumeleme.ipynb` | ⏳ |
| 4. Talep tahmini (regresyon) ve yoğunluk sınıflandırması | `04_modelleme.ipynb` | ⏳ |
| 5. Araç dağıtımı ve şarj ihtiyacı karar kuralları | `05_karar_destek.ipynb` | ⏳ |
 
---
 
## 🧹 Veride karşılaşılan sorunlar
 
| Sorun | Çözüm |
|---|---|
| Süre sütunu metin biçiminde | Dakikaya çevrildi; çözülemeyenler için bitiş − başlangıç farkı kullanıldı |
| Mesafe sütunu metin olarak okunuyor | Ondalık ayırıcı ve birim ifadeleri temizlenip sayıya çevrildi |
| Excel bazı mesafeleri **tarihe dönüştürmüş** (ör. `2014-02-01`) | Asıl değer kurtarılamadığı için bu kayıtlar (~%2,8) boş bırakıldı |
| Bazı mesafeler olağandışı büyük (milyonlarca "km") | Hız kontrolüyle inceleniyor: metre cinsinden mi, GPS hatası mı? |
| Konum sütunlarında boş ve karışık tipli değerler | Kayıt sırasında metne çevrildi; koordinatlar regex ile ayrıştırıldı |
 
---
 
## ⚠️ Sınırlılıklar
 
- Bulgular **yalnızca Konya 2024–2025 verisi** için geçerlidir. Nüfus, altyapı ve istasyon ağı farklı şehirlere doğrudan genellenemez.
- Bisiklet verisi, e-scooter talebi için vekil olarak kullanılmaktadır; kullanıcı profili ve yolculuk davranışı farklı olabilir.
- Veride batarya bilgisi yoktur. Şarj ihtiyacı, yolculuk mesafesinden **varsayıma dayalı** olarak hesaplanacaktır.
- Hava durumu Konya merkez koordinatı için alınmıştır; ilçeler arası mikro-iklim farkları yansıtılmaz.
 
## 🔭 Gelecek çalışmalar
 
- Gerçek e-scooter operatör verisiyle modelin doğrulanması
- Başka şehirlere uygulama (o şehrin verisiyle yeniden eğitim ve doğrulama gerektirir)
- Gerçek zamanlı hava tahmini ile canlı talep tahmini
 
---
