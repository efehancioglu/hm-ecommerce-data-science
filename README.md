# H&M Müşteri Kaybı Tahmini ve Ürün Önerisi

"Python ile Veri Bilimi" dersinin final projesi. H&M'in 31,8 milyon satırlık gerçek satış verisiyle tek bir iş hikâyesinin iki sorusunu yanıtlar:

1. **Kimi kaybetmek üzereyiz?** Aktif bir müşterinin sonraki 90 günde hiç alışveriş yapmama olasılığı (churn).
2. **Onu geri kazanmak için ne önermeliyiz?** Müşteriye özel 12 ürünlük öneri listesi.

## Sonuçlar

| Problem | Son model | Test sonucu | Karşılaştırma |
| :--- | :--- | :--- | :--- |
| Churn tahmini | `LGBMClassifier` | ROC-AUC 0,7907 | Lojistik regresyon: 0,7890 |
| Ürün önerisi | `LGBMRanker` | MAP@12 0,0329 | En iyi basit yöntem: 0,0251 (%30,9 artış) |

- Churn'de karmaşık model basit modeli yalnızca kıl payı geçiyor; gücün kaynağı algoritma değil, özellikler.
- Risk grupları gerçekte de ayrışıyor: churn oranı düşük riskte %15,9, ortada %45,8, yüksekte %76,6.
- Risk altındaki harcamanın en büyük payı (%46,0) orta riskli grupta.

Sonuçlar zamana göre ayrılmış test dönemlerinden gelir. Modeller tahmin yapar; bir kampanyanın müşteriyi geri kazandıracağını göstermez.

## Defterin içeriği

Bütün çalışma `hm_ecommerce_analysis.ipynb` dosyasındadır.

| Bölüm | Konu |
| :--- | :--- |
| 1 | Veri setinin hikâyesi, veri sözlüğü, bütünlük kontrolleri |
| 2 | Parquet dönüşümü, mükerrer, eksik değer, kategori, aykırı değer |
| 3 | Keşifçi analiz, COVID-19 etkisi, ısı haritası, t testi ve oran testi |
| 4 | Problem tanımı, zaman bazlı bölme, özellikler |
| 5 | Churn modelleri, değişken seçimi, risk grupları |
| 6 | Aday üretimi, negatif örnekleme, sıralama modeli |
| 7 | Risk grubuna göre öneriler, kampanya listesi, sınırlamalar |

## Çalıştırma

1. Kaggle'daki [H&M Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations) veri setinden `transactions_train.csv`, `customers.csv` ve `articles.csv` dosyalarını `data/raw/` klasörüne koyun. Görseller kullanılmıyor.
2. Ortamı kurun (Python 3.11):

   ```
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Defteri açın, sağ üstten kernel olarak bu `venv` ortamını seçin (Anaconda gibi başka bir ortamda `lightgbm` bulunmayabilir) ve **Restart & Run All** seçin.

16 GB RAM'li bir bilgisayarda çalıştırıldı. Tam çalıştırma yaklaşık 30 dakika sürer. Ara dosyalar ve `kampanya_listesi.csv`, `data/processed/` klasörüne yazılır. `data/` klasörü depoya eklenmez.
