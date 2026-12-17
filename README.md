# Phishing URL Tespiti

Bir web sitesinin phishing mi yoksa meşru mu olduğunu, siteyi hiç açmadan, yalnızca URL'den çıkarılan özniteliklerle tahmin eden bir makine öğrenmesi projesi.

Karabük Üniversitesi Bilgisayar Mühendisliği, Yapay Zekâ dersi projesi (2026).
Hazırlayanlar: Beyza Nur Eker, Seyyide Nur Doğan

## Araştırma sorusu

Yalnızca URL'den çıkarılan özniteliklerle bir web sitesinin phishing mi yoksa meşru mu olduğu makine öğrenmesi yöntemleriyle ne kadar başarılı tahmin edilebilir?

## Veri seti

[Web Page Phishing Detection](https://doi.org/10.17632/c2gw7fy2j4.3) (Hannousse & Yahiouche, 2021), CC BY 4.0.

- 11.430 URL, 87 öznitelik, %50 phishing / %50 meşru
- Yalnızca 56 URL tabanlı öznitelik kullanıldı. Sayfa içeriği ve dış servis (WHOIS, Google index vb.) öznitelikleri bilerek dışarıda bırakıldı.
- Ön işleme: 1 tekrar eden URL silindi, sabit `nb_or` sütunu çıkarıldı → 11.429 URL, 55 öznitelik

## Yöntem

- %80 eğitim / %20 test, tabakalı bölme (`random_state = 42`)
- Modeller: Logistic Regression, Decision Tree, Random Forest, XGBoost
- Hiperparametre ayarı: `GridSearchCV`, 5 katlı tabakalı çapraz doğrulama, F1 skoruna göre
- Metrikler: Accuracy, Precision, Recall, F1, ROC-AUC

## Sonuçlar (test kümesi, 2.286 URL)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0,8482 | 0,8685 | 0,8206 | 0,8439 | 0,9367 |
| Decision Tree | 0,8705 | 0,8731 | 0,8670 | 0,8701 | 0,9250 |
| Random Forest | 0,9116 | 0,9074 | 0,9169 | 0,9121 | 0,9696 |
| **XGBoost** | **0,9195** | **0,9188** | **0,9204** | **0,9196** | **0,9740** |

Aynı veri setinde yalnızca URL öznitelikleriyle raporlanan sonuç %91,03'tür (Random Forest, Hannousse & Yahiouche, 2021).

> XGBoost sonuçları kütüphane sürümüne göre küçük farklılıklar gösterebilir (yaklaşık ±0,5 puan). Bu tablo XGBoost 3.4.1 ve scikit-learn 1.9.1 ile elde edilmiştir.

Bütün grafikler ve tablolar `ciktilar/` klasöründe.

## Demo: PHISH_SCAN arayüzü

Defterin son bölümü, yeni bir URL'yi kontrol eden bir [Gradio](https://www.gradio.app/) arayüzü açar. Ham URL'den 47 öznitelik hesaplanır (veri setindeki değerlerle %99,74 eşleşme) ve bu özniteliklerle eğitilen XGBoost modeli phishing olasılığını verir (test kümesinde Accuracy 0,9059, ROC-AUC 0,9673). Siteye bağlanılmaz; yalnızca URL metni incelenir.

**Bilinen sınırlılık:** "www" kullanmayan ve uzun, rastgele karakterli yollara sahip bazı meşru sayfalar (ör. bazı giriş sayfaları) yanlışlıkla phishing olarak işaretlenebiliyor. Bu, veri setindeki meşru URL'lerin çoğunun popüler sitelerin ana sayfalarından oluşmasından kaynaklanıyor.

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook Phishing_Tespiti.ipynb
```

Defteri baştan sona çalıştırın (Run All). Son hücre arayüzü `http://127.0.0.1:7860` adresinde açar.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `Phishing_Tespiti.ipynb` | Veri analizi, model eğitimi, değerlendirme ve demo arayüzü |
| `dataset_phishing.csv` | Veri seti |
| `requirements.txt` | Gerekli Python kütüphaneleri |
| `ciktilar/` | Grafikler (PNG) ve tablolar (CSV) |

## Kaynak

Hannousse, A., & Yahiouche, S. (2021). Towards benchmark datasets for machine learning based website phishing detection: An experimental study. *Engineering Applications of Artificial Intelligence, 104*, 104347. https://doi.org/10.1016/j.engappai.2021.104347
