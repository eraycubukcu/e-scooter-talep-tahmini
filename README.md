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
| Konum özellikleri | Bisiklet yoluna yakınlık, tramvay, üniversite ve merkeze uzaklık | [OpenStreetMap](https://www.openstreetmap.org) (`osmnx`) |
 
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
     Temizleme → istasyonların bölgelere kümelenmesi
                           ▼
   Şehir saatlik  ·  Bölge × gün  ·  İstasyon özeti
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
 
### Talep seviyeleri
 
Veride istasyon başına günde medyan **0,66 kiralama** bulunduğundan istasyon × saat düzeyi çok seyrektir (~%97 sıfır). Talep bu yüzden üç seviyede modellenir:
 
| Seviye | Tahmin edilen | Kullanım |
|---|---|---|
| **Şehir geneli saatlik** | Konya'da her saat başlayan kiralama | Saat ve hava durumu etkisi |
| **Bölge × gün** | Her bölgede günlük kiralama (istasyonlar K-Means ile bölgelere ayrılır) | Araçların bölgelere dağıtımı |
| **İstasyon özeti** | Bir istasyonun ortalama günlük kullanımı | Konum özelliklerinin etkisi, yeni konum tahmini |
 
### Test stratejisi
 
1. **Zamana göre test:** 2024 verisiyle eğitilir, 2025 tahmin edilir. Modelin geleceği ne kadar iyi tahmin ettiğini ölçer.
2. **Görülmemiş istasyon testi:** İstasyon özeti modeli bazı istasyonlarla eğitilir, eğitimde hiç görmediği istasyonlarda test edilir. Modelin **yeni bir konuma** ne kadar iyi genellendiğini ölçer.
 
### İlk bulgular (Adım 2)
 
- 104.692 kayıttan 90.389 temiz yolculuk elde edildi; 118 istasyon, 2024–2025.
- İstasyon kullanımıyla en güçlü ilişki **üniversiteye yakınlık** (Spearman −0,33). Merkeze uzaklığın etkisi yok denecek kadar az (+0,05). Konya'da bisiklet kullanımı şehir merkezi değil **kampüs ve öğrenci** odaklı.
- Bisiklet yoluna yakınlığın etkisi zayıf (−0,07).
 
### Keşifsel analiz bulguları (Adım 3)
 
- **Kullanım gezinti odaklı:** hafta sonu günlük 143, iş günü 115 kiralama; iş günü tepe saati 20:00, hafta sonu 16:00. Belirgin işe gidiş-dönüş tepesi yok.
- **Hava durumu:** talep 21–24 °C'de en yüksek (ters U); yağışlı saatlerde %34,8 düşüş (Mann-Whitney p < 0,001).
- **Okul tatili etkisi karıştırıcı:** okul tatilinde talep daha yüksek görünüyor (131'e karşı 121), ancak tatil yaza denk geldiği için etki hava durumundan ayrılamıyor.
- **Hedef değişken** sağa çarpık (2,37); log dönüşümüyle 0,21.
- **İstasyon kullanım profilleri** (K-Means, Cosine, k = 3, silhouette 0,22):
 
| Küme | Etiket | Özellik | Örnek istasyonlar |
|---|---|---|---|
| 0 | Şehir içi / mahalle | Tepe 21:00, çevrede kafe/restoran yoğun | Kültür Park, Yeni Meram Cd., Real Kavşağı |
| 1 | Gezinti (park ve yurt) | Yolculukların ~%50'si aynı istasyona dönüyor, medyan süre 31 dk | Japon Parkı, Meram Son Durak, erkek öğrenci yurdu |
| 2 | Kampüs / ulaşım | Sabah kullanım payı diğerlerinin iki katı, kampüslere yakın | NEÜ Köyçeğiz, Tramvay Kampüs Girişi, SEÜ Akkonak |
 
Kümeler yalnızca kullanım verisinden çıkarıldığı halde konum özelliklerine göre de ayrışıyor: **istasyonun nasıl kullanılacağını büyük ölçüde konumu belirliyor.**
 
### Model sonuçları (Adım 4, 2024 eğitim → 2025 test)
 
| Görev | Seçilen model | Sonuç | Not |
|---|---|---|---|
| Şehir saatlik talep | Polinomal regresyon (derece 8) | R² 0,581 (doğrusal: 0,405) | Random Forest R² 0,604 ama eğitimde 0,818 (aşırı öğrenme), yorumlanamıyor |
| Yoğun saat | Lojistik regresyon (dengeli) | F1 0,719, ROC-AUC 0,922 | Yoğun saatlerin %89'u önceden biliniyor; Naive Bayes bağımlı özellikler nedeniyle zayıf (F1 0,47) |
| Bölge × gün talep | Random Forest | R² 0,598, MAE 9,5 (taban 14,1) | Hava durumu bölge tahmininde hatayı %32 azaltıyor |
| Konumdan kullanım **hacmi** | — | R² ≈ 0 | Taban modeli geçen yok |
| Konumdan kullanım **tipi** | Lojistik regresyon | Makro F1 0,61 (taban 0,18) | **Konum, istasyonun ne kadar değil, nasıl kullanılacağını belirliyor** |
 
### Karar destek ve geriye dönük test (Adım 5)
 
Model yalnızca 2024 verisiyle eğitildi; 2025'in her günü için bölge bazlı araç planı yapıldı ve gerçek talep ile karşılaştırıldı. İki stratejide de ortalama günlük araç sayısı aynıdır (~32).
 
| | Sabit filo | Tahmine dayalı filo |
|---|---|---|
| Karşılanan talep | %81,4 | **%90,4** |
| Atıl kapasite | %35,9 | **%28,4** |
| Talebin karşılanamadığı bölge-gün | %29,6 | %26,0 |
 
**Aynı sayıda araçla** tahmine dayalı dağıtım hem daha fazla talebi karşılıyor hem de daha az aracı boşta bırakıyor.
 
## 🎯 Sonuç
 
Konya'da mikromobilite talebi hava durumu ve takvimden büyük ölçüde tahmin edilebilmektedir. Kullanım ulaşımdan çok **gezinti ve boş zaman** odaklıdır (hafta sonu talebi iş gününden ~%25 fazla, tepe saat 20:00). Talep 21–24 °C'de en yüksektir ve yağışta ~%35 düşer. Bir istasyonun **kullanım biçimi** konumundan tahmin edilebilirken **kullanım hacmi** tahmin edilememektedir. Tahmine dayalı araç dağıtımı, filo büyüklüğü değiştirilmeden karşılanan talebi %81'den %90'a çıkarmış, atıl kapasiteyi %36'dan %28'e indirmiştir.
 
**Operasyon önerileri:** araçların kampüs çevresi ve gezinti alanlarında yoğunlaştırılması; dağıtım ve şarjın akşam tepesinden önce (16:00'ya kadar) tamamlanması; yağışlı ve soğuk günlerde filonun küçültülüp bakım-şarj için kullanılması; hafta sonu ve tatillerde filonun büyütülmesi.
 
---
 
## 📁 Proje yapısı
 
```
├── notebooks/
│   ├── 01_veri_inceleme.ipynb   # Veri yükleme, dönüşüm, kalite kontrolü, hava durumu
│   ├── 02_hazirlik.ipynb        # Temizleme, bölgeleme, talep tabloları, OSM konum özellikleri
│   ├── 03_eda_kumeleme.ipynb    # EDA, hava durumu etkisi, istasyon profil kümelemesi (K-Means, hiyerarşik, DBSCAN)
│   ├── 04_modelleme.ipynb       # Regresyon (doğrusal → polinomal → kategorik + log), sınıflandırma, görülmemiş istasyon testi
│   └── 05_karar_destek.ipynb    # Hava tahmininden bölge bazlı araç, şarj ve dağıtım planı
├── requirements.txt
└── README.md
```
 
## ✅ Proje adımları
 
| Adım | Notebook | Durum |
|---|---|---|
| 1. Veri inceleme, dönüşüm, kalite kontrolü, hava durumu | `01_veri_inceleme.ipynb` | ✅ Tamamlandı |
| 2. Temizleme, bölgeleme (K-Means), talep tabloları, konum özellikleri | `02_hazirlik.ipynb` | ✅ Tamamlandı |
| 3. Keşifsel veri analizi ve istasyon kullanım profili kümelemesi | `03_eda_kumeleme.ipynb` | ✅ Tamamlandı |
| 4. Talep tahmini (regresyon), yoğun saat sınıflandırması, görülmemiş istasyon testi | `04_modelleme.ipynb` | ✅ Tamamlandı |
| 5. Karar destek: araç dağıtımı, şarj planı, uyarılar, geriye dönük test | `05_karar_destek.ipynb` | ✅ Tamamlandı |
 
---
 
## ▶️ Çalıştırma
 
### Google Colab (önerilen)
 
1. Google Drive'da `Konya_Proje` adında bir klasör açın.
2. Konya portalından indirdiğiniz 2024 ve 2025 Excel dosyalarını bu klasöre koyun.
3. Notebook'u Colab'da açın (*Dosya → Not defteri yükle*).
4. İlk hücreyi çalıştırın; Drive bağlantısı için izin verin.
5. Hücreleri sırayla çalıştırın. Üretilen dosyalar aynı Drive klasörüne kaydedilir.
 
## 🧹 Veride karşılaşılan sorunlar
 
| Sorun | Çözüm |
|---|---|
| Süre sütunu metin biçiminde | Dakikaya çevrildi; çözülemeyenler için bitiş − başlangıç farkı kullanıldı |
| Mesafe sütunu metin olarak okunuyor | Ondalık ayırıcı ve birim ifadeleri temizlenip sayıya çevrildi |
| Excel bazı mesafeleri **tarihe dönüştürmüş** (ör. `2014-02-01`) | Asıl değer kurtarılamadığı için bu kayıtlar (~%2,8) boş bırakıldı |
| Bazı mesafeler metre cinsinden girilmiş (çoğunlukla 2024 dosyası, ör. `1669`) | Hız kuralı: hızı 40 km/sa üstünde olup 1000'e bölününce 1–30 km/sa aralığına düşen ~23 bin kayıt 1000'e bölündü; kalan ~1.700 GPS hatası boş bırakıldı |
| Sahte kiralamalar (< 1 dk ve < 50 m) ve test istasyonu (`ISTEST`) | Gerçek talep olmadığı için silindi |
| Aynı istasyon kodunun farklı adlarla geçmesi (ör. `KON 2049`) | İstasyonlar ada göre değil koda göre gruplandı |
| Konum sütunlarında boş ve karışık tipli değerler | Kayıt sırasında metne çevrildi; koordinatlar regex ile ayrıştırıldı |
 
---
 
## ⚠️ Sınırlılıklar
 
- Bulgular **yalnızca Konya 2024–2025 verisi** için geçerlidir. Nüfus, altyapı ve istasyon ağı farklı şehirlere doğrudan genellenemez.
- Bisiklet verisi, e-scooter talebi için vekil olarak kullanılmaktadır; kullanıcı profili ve yolculuk davranışı farklı olabilir.
- Veride batarya bilgisi yoktur. Şarj ihtiyacı, yolculuk mesafesinden **varsayıma dayalı** olarak hesaplanır (araç başına günlük yolculuk, batarya menzili ve şarj eşiği `05_karar_destek.ipynb` içinde tek hücrede tanımlıdır).
- Yoğun günler olduğundan düşük tahmin edilmektedir; bölge-günlerin %26'sında talep karşılanamamaktadır (güvenlik payı ayarıyla dengelenebilir).
- Konum özelliklerinden yeni bir istasyonun kullanım hacmi tahmin edilemedi (soğuk başlangıç problemi); hacim ilk haftaların verisinden öğrenilmelidir.
- Hava durumu Konya merkez koordinatı için alınmıştır; ilçeler arası mikro-iklim farkları yansıtılmaz.
 
## 🔭 Gelecek çalışmalar
 
- Gerçek e-scooter operatör verisiyle modelin doğrulanması
- Başka şehirlere uygulama (o şehrin verisiyle yeniden eğitim ve doğrulama gerektirir)
- Mahalle nüfusu (TÜİK) ve eğim gibi özelliklerle kullanım hacmi tahmininin iyileştirilmesi
- Karar destek çıktılarının harita tabanlı bir web paneline (ör. Streamlit) taşınması
 
