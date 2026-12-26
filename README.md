# 🧠 Beyin İnme Tespiti (DenseNet121)

**PyTorch** ve ImageNet ön eğitimli **DenseNet121** ile **transfer learning** kullanarak beyin BT/MR görüntülerinden ikili inme tespiti (`inme_var` / `inme_yok`).

> ⚠️ Bu proje araştırma ve eğitim amaçlıdır. Klinik olarak doğrulanmamıştır ve tıbbi tanı için kullanılamaz.

## 🛠️ Kullanılan Teknolojiler

Python · PyTorch · torchvision · scikit-learn · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## 📊 Veri Seti ve Ön İşleme

İskemi ve Kanama görüntüleri `inme_var` sınıfında birleştirilmiştir. Ayrım, her kaynak klasör kendi içinde %70 / %15 / %15 olacak şekilde yapılır (`random_state=42`).

| Kaynak sınıf | Hedef sınıf | Eğitim | Doğrulama | Test | Toplam |
|---|---|---:|---:|---:|---:|
| inme_yok | `inme_yok` | 2.625 | 563 | 563 | 3.751 |
| İskemi | `inme_var` | 1.582 | 339 | 339 | 2.260 |
| Kanama | `inme_var` | 973 | 208 | 209 | 1.390 |
| **Toplam** | | **5.180** | **1.110** | **1.111** | **7.401** |

Veri seti depoya dahil edilmemiştir.

**Ön işleme (tüm kümeler):** 224×224 boyutlandırma ve ImageNet normalizasyonu.

**Veri artırma (yalnızca eğitim):** ±15° döndürme, yatay çevirme (p=0,5), yatay/dikeyde %10'a kadar kaydırma.

## 🏗️ Model ve Eğitim Parametreleri

| Parametre | Değer |
|---|---|
| Model | DenseNet121 (`IMAGENET1K_V1`) |
| İnce ayar | Omurganın son 18 parametre tensörü ve yeni sınıflandırıcı eğitilir; kalan parametreler dondurulur |
| Sınıflandırıcı | Dropout(0.4) + Linear(2) |
| Kayıp fonksiyonu | CrossEntropyLoss |
| Optimizer | Adam (lr=1e-4, weight_decay=1e-4) |
| Batch size | 32 |
| Epoch | 10 |

## 📈 Performans ve Sonuçlar

| Metrik | Değer |
|---|---:|
| En iyi doğrulama doğruluğu | %93,06 |
| Test doğruluğu | %93 |
| Test precision / recall / F1 (macro) | 0,93 / 0,93 / 0,93 |
| Average Precision (her iki sınıf) | 0,98 |

### Sınırlılıklar

- Veri, hasta bazında değil görüntü bazında ayrılmıştır. Aynı hastanın kesitleri farklı kümelerde bulunabilir ve sonuçlar iyimser olabilir.
- Harici bir veri setiyle doğrulama yapılmamıştır.
- Rastgelelik tohumu yalnızca veri ayrımında sabittir; tekrar eğitimde sonuçlar değişebilir.

## 🖼️ Görseller

### Eğitim ve Doğrulama Grafikleri
![Doğruluk ve Kayıp](images/accuracy_loss.png)

### Test Confusion Matrix
![Confusion Matrix](images/test_confusion_matrix.png)

### Precision-Recall Eğrisi
![PR Eğrisi](images/test_pr_curve.png)

## 🚀 Kurulum ve Çalıştırma

```bash
git clone https://github.com/KULLANICI_ADI/Beyin-Inme-Tespiti-DenseNet121.git
cd Beyin-Inme-Tespiti-DenseNet121
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Veri setini şu şekilde yerleştirin:

```
data/DATA/
├── inme_yok/
├── İskemi/
└── Kanama/
```

Ardından `jupyter notebook beyinde_inme.ipynb` komutuyla dosyayı açıp hücreleri sırayla çalıştırın. İlk hücre `data/Binary_Stroke_DATA/` klasörünü her çalıştırmada silip yeniden oluşturur. GPU önerilir; ImageNet ağırlıkları ilk çalıştırmada internetten indirilir.

## 📁 Proje Yapısı

```
├── beyinde_inme.ipynb
├── images/
├── requirements.txt
├── .gitignore
└── README.md
```
