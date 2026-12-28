# H&M Müşteri Kaybı Tahmini ve Ürün Önerisi

"Python ile Veri Bilimi" dersinin final projesi. H&M'in 31,8 milyon satırlık gerçek satış verisiyle tek bir iş hikâyesinin iki sorusunu yanıtlar:

1. **Kimi kaybetmek üzereyiz?** Aktif bir müşterinin sonraki 90 günde hiç alışveriş yapmama olasılığı (churn).
2. **Onu geri kazanmak için ne önermeliyiz?** Müşteriye özel 12 ürünlük öneri listesi.

## Sonuçlar

| Problem | Yöntem | Test sonucu | Karşılaştırma |
| :--- | :--- | :--- | :--- |
| Churn tahmini | Lojistik Regresyon | ROC-AUC 0,7852, accuracy 0,7126 | Rastgele tahmin: ROC-AUC 0,5 |
| Ürün önerisi | Kendi geçmişi + yaş grubu popülerleri | Müşterilerin %11,18'inde en az 1 isabet | Genel popüler ürünler: %6,43 |

- Random Forest ve Gradient Boosting da denendi, ayarları `GridSearchCV` ile arandı. 5 katlı çapraz doğrulamada fark 0,01'den küçük olduğu için açıklaması en kolay model seçildi.
- Risk grupları gerçekte de ayrışıyor: churn oranı düşük riskte %18,0, ortada %47,9, yüksekte %76,3.

Sonuçlar, modelin görmediği daha sonraki bir dönemden gelir. Model tahmin yapar; bir kampanyanın müşteriyi geri kazandıracağını göstermez.

## Defterin içeriği

Bütün çalışma `hm_ecommerce_analysis.ipynb` dosyasındadır.

| Bölüm | Konu |
| :--- | :--- |
| 1 | Veri setini tanıma ve okuma |
| 2 | Temizleme: tekrarlar, eksikler, metinler, aykırı değerler |
| 3 | Keşifçi analiz, COVID-19 etkisi, istatistiksel testler |
| 4 | Churn tahmini, çapraz doğrulama, model ayarı ve risk grupları |
| 5 | Ürün öneri kuralları |
| 6 | Kampanya listesi |
| 7 | Sonuç ve sınırlamalar |

## Çalıştırma

1. Kaggle'daki [H&M Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations) veri setinden `transactions_train.csv`, `customers.csv` ve `articles.csv` dosyalarını `data/raw/` klasörüne koyun. Görseller kullanılmıyor.
2. Ortamı kurun (Python 3.11):

   ```
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Defteri açıp **Restart & Run All** seçin.

16 GB RAM'li bir bilgisayarda yaklaşık 6-12 dakika sürer. İlk çalıştırmada büyük CSV okunup `data/processed/satislar.parquet` olarak kaydedildiği için birkaç dakika daha ekleyin. `kampanya_listesi.csv` de aynı klasöre yazılır. `data/` klasörü depoya eklenmez.
