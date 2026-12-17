# Phishing URL Tespiti

Bir web sitesinin phishing mi yoksa meşru mu olduğunu, siteyi hiç açmadan, yalnızca URL'den çıkarılan özniteliklerle tahmin eden bir makine öğrenmesi projesi.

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


## Demo: PHISH_SCAN arayüzü

Defterin son bölümü, yeni bir URL'yi kontrol eden bir [Gradio](https://www.gradio.app/) arayüzü açar. Ham URL'den 47 öznitelik hesaplanır (veri setindeki değerlerle %99,74 eşleşme) ve bu özniteliklerle eğitilen XGBoost modeli phishing olasılığını verir (test kümesinde Accuracy 0,9059, ROC-AUC 0,9673). Siteye bağlanılmaz; yalnızca URL metni incelenir.

**Bilinen sınırlılık:** "www" kullanmayan ve uzun, rastgele karakterli yollara sahip bazı meşru sayfalar (ör. bazı giriş sayfaları) yanlışlıkla phishing olarak işaretlenebiliyor. Bu, veri setindeki meşru URL'lerin çoğunun popüler sitelerin ana sayfalarından oluşmasından kaynaklanıyor.

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook Phishing_Tespiti.ipynb
```

Defteri baştan sona çalıştırın (Run All). Son hücre arayüzü `http://127.0.0.1:7860` adresinde açar.

