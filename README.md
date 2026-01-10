# Veri Analizi Dönem Projesi — Telco Customer Churn

**Öğrenci:** Ahmet Feyzi Gülmez  
**Öğrenci No:** 21430070039  
**Bölüm:** MEU – BST  

Bu proje, Kaggle üzerindeki **Telco Customer Churn** veri seti kullanılarak müşterinin hizmetten ayrılıp ayrılmayacağını (Churn) tahmin etmeyi amaçlar.  
Proje kapsamında veri keşfi (EDA), ön işleme, iki farklı makine öğrenmesi modeli ve performans değerlendirmesi yapılmıştır.

---

## Veri Seti
- Telco Customer Churn (Kaggle)
- Hedef değişken: **Churn** (Yes/No)

> Not: Veri setini Kaggle’dan indirip proje klasörüne koyunuz ya da "data" klasöründen ulaşabilirsiniz. Dosya adı:
`WA_Fn-UseC_-Telco-Customer-Churn.csv`

---

## Dosya Yapısı
- `01_EDA_Preprocess.ipynb` : Veri yükleme, EDA, eksik değer analizi, TotalCharges temizliği ve görselleştirmeler  
- `02_Modeling.ipynb` : Modelleme (Logistic Regression + Random Forest), metrikler, confusion matrix ve model karşılaştırması  

---

## Kullanılan Yöntemler
- Ön işleme:
  - `TotalCharges` sayısal tipe dönüştürülmüştür (`to_numeric(errors="coerce")`)
  - Oluşan eksikler medyan ile doldurulmuştur
  - Kategorik değişkenler one-hot encoding ile dönüştürülmüştür
- Modeller:
  - Logistic Regression (Scaled)
  - Random Forest (balanced)

---

## Değerlendirme
Kullanılan metrikler:
- Accuracy
- Precision / Recall / F1-score
- Confusion Matrix

---

## Çalıştırma
1. Gerekli paketleri kur:
   ```bash
   pip install -r requirements.txt
