# 📊 Telco Customer Churn Analizi ve Tahmini

**Veri Analizi Dönem Projesi**

Bu proje, telekomünikasyon sektöründeki müşterilerin hizmetten ayrılma (Churn) olasılıklarını tahmin etmeyi amaçlayan bir veri bilimi çalışmasıdır. Kaggle platformundan alınan **Telco Customer Churn** veri seti üzerinde keşifçi veri analizi (EDA), veri ön işleme ve makine öğrenmesi modelleri uygulanmıştır.

---

## 👤 Öğrenci Bilgileri

| Ad Soyad | Öğrenci No | Bölüm |
|--------|------------|-------|
| **Ahmet Feyzi Gülmez** | **21430070039** | **MEU – BST** |

---

## 📂 Proje Dosya Yapısı

```text
📦 Telco-Customer-Churn-Analysis
 ┣ 📜 WA_Fn-UseC_-Telco-Customer-Churn.csv   # Kaggle veri seti
 ┣ 📜 01_EDA_Preprocess.ipynb                # Veri keşfi ve ön işleme
 ┣ 📜 02_Modeling.ipynb                      # Makine öğrenmesi modelleri
 ┣ 📜 README.md                              # Proje dokümantasyonu
 ┗ 📜 requirements.txt                       # Gerekli Python kütüphaneleri
```

---

## 💾 Veri Seti

Bu çalışmada **Telco Customer Churn** veri seti kullanılmıştır.

- **Kaynak:** Kaggle
- **Hedef değişken (Target):** Churn
  - `Yes` → 1 (müşteri ayrıldı)
  - `No` → 0 (müşteri devam ediyor)
- **Dosya adı:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

> ⚠️ **Önemli:** Projeyi çalıştırmadan önce veri setini Kaggle'dan indirip proje ana dizinine eklediğinizden emin olun.

---

## ⚙️ Kullanılan Yöntemler

### 1️⃣ Veri Ön İşleme (`01_EDA_Preprocess.ipynb`)

Veri setini makine öğrenmesi modellerine uygun hale getirmek için aşağıdaki işlemler uygulanmıştır:

- **TotalCharges sütunu:** Sayısal tipe dönüştürülmüştür (`pd.to_numeric(errors="coerce")`)
- **Eksik değerler:** Dönüşüm sonrası oluşan NaN değerler medyan ile doldurulmuştur
- **Kategorik değişkenler:** One-Hot Encoding yöntemiyle sayısallaştırılmıştır
- **Hedef değişken:** Churn → 0 ve 1 olacak şekilde dönüştürülmüştür

Ayrıca veri seti üzerinde aşağıdaki görselleştirmeler ile keşifçi veri analizi yapılmıştır:

- Churn dağılımı (countplot)
- Tenure ile churn ilişkisi (boxplot)
- MonthlyCharges ile churn ilişkisi (boxplot)

### 2️⃣ Modelleme (`02_Modeling.ipynb`)

Aşağıdaki makine öğrenmesi algoritmaları uygulanmıştır:

| Model | Açıklama |
|-------|----------|
| **Logistic Regression** | Veriler standartlaştırılarak (Scaling) eğitilmiştir. Pipeline kullanılarak skalerleme ve model eğitimi beraber yapılmıştır. |
| **Random Forest Classifier** | Dengesiz sınıf dağılımı için `class_weight="balanced"` parametresi kullanılmıştır. 300 karar ağacı ile eğitilmiştir. |

---

## 📈 Değerlendirme

Modeller aşağıdaki metriklerle değerlendirilmiştir:

- **Accuracy (Doğruluk):** Tüm tahminlerin yüzde kaçının doğru olduğu
- **Precision:** Churn tahmini yapılan müşterilerin gerçekten churn ettiklerinin oranı
- **Recall:** Gerçekten churn eden müşterilerin kaçının doğru şekilde yakalandığı
- **F1-Score:** Precision ve Recall'ın dengeli ortalaması
- **Confusion Matrix:** Tahmin hatalarının detaylı gösterimi

Bu metrikler ile hangi modelin müşteri kaybını daha iyi tahmin ettiği analiz edilmiştir. **Özellikle Recall ve F1-Score, churn sınıfı için (1 sınıfı) daha kritiktir**, çünkü müşteri kaybı erken tahmin etmek işletme açısından çok önemlidir.

---

## 🚀 Kurulum ve Çalıştırma

Projeyi kendi bilgisayarınızda çalıştırmak için:

### 1️⃣ Gerekli kütüphaneleri yükleyin

```bash
pip install -r requirements.txt
```

### 2️⃣ Jupyter Notebook'u başlatın

```bash
jupyter notebook
```

### 3️⃣ Dosyaları sırayla çalıştırın

**Veri analizi ve temizleme:**
```
01_EDA_Preprocess.ipynb
```

**Modelleme ve sonuçlar:**
```
02_Modeling.ipynb
```

---

## 📝 Not

Bu proje, Mersin Üniversitesi – Veri Analizi dersi kapsamında dönem projesi olarak hazırlanmıştır.

**Amaç:** Ham veriden anlamlı içgörüler çıkarmak ve makine öğrenmesi ile müşteri davranışlarını tahmin etmektir.

---

## 📚 Gerekli Kütüphaneler

- pandas
- numpy
- seaborn
- matplotlib
- scikit-learn

Detaylı liste için `requirements.txt` dosyasına bakınız.
