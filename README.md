# BYM447 | Diyabet yatışlarında erken yeniden yatış

Çalışma birimi hastane yatışıdır. Notebook ham veri denetiminden hasta bazlı ayrım, modelleme ve bağımsız test değerlendirmesine kadar tüm adımları içerir. Analiz Python 3.10.11 ile yapıldı.

## Veri seti ve veri indirme

Proje GitHub adresi: <https://github.com/zemzemertkn/diabetes-readmission-prediction>

Proje, UCI Machine Learning Repository'de yayımlanan **Diabetes 130-US Hospitals for Years 1999–2008** veri setini kullanır: <https://doi.org/10.24432/C5230J>. Çalışmanın dayandığı makale: <https://doi.org/10.1155/2014/781670>.

Ham veriler GitHub'a yüklenmez. UCI dağıtımını indirin ve `diabetic_data.csv` ile `IDS_mapping.csv` dosyalarını `data/raw/` klasörüne yerleştirin:

```text
data/raw/diabetic_data.csv
data/raw/IDS_mapping.csv
```

İş akışı doğrulanmış Python 3.10.11 ortamında; Jupyter, pandas, NumPy, SciPy, scikit-learn, LightGBM, Matplotlib, Seaborn ve threadpoolctl kullanılarak hazırlanmıştır. Kesin paket sürümleri `requirements.txt` dosyasında sabitlenmiştir.

## Veri ön işleme ve değerlendirme

Ölüm veya hospice ile sonuçlanan yatışlar dışlanmış, `<30` yeniden yatış pozitif sınıf olarak tanımlanmış ve kimlik/hedef sütunları model girdilerinden çıkarılmıştır. Eksik, bilinmeyen ve test edilmemiş durumlar uygun yerlerde ayrı kategoriler olarak korunmuştur. Tanı aileleri, nadir kategori birleştirmesi, `log1p` dönüşümleri ile önceki ziyaret, ilaç ve laboratuvar özellikleri preprocessing pipeline içinde öğrenilmiştir.

`StratifiedGroupKFold`, gruplama anahtarı olarak `patient_nbr` kullanır. Eğitim kümesinde 79.625, bağımsız test kümesinde 19.718 yatış vardır ve iki küme arasında ortak hasta bulunmaz.

## Model karşılaştırması

Aynı hasta bazlı katlarda beş model değerlendirilmiş, temel seçim metriği olarak Average Precision (AP) kullanılmıştır:

| Model | Mean AP |
|---|---:|
| LightGBM | 0.23290 |
| Random Forest | 0.21980 |
| Logistic Regression | 0.21488 |
| Decision Tree | 0.20021 |
| DummyClassifier | 0.11460 |

Sınırlı LightGBM aramasında 160 estimators ve 15 leaves seçilmiş, çapraz doğrulama AP değeri 0,23457 olmuştur. Out-of-fold tahminlerden seçilen eşik `probability >= 0.1371614046895121` şeklindedir.

## Bağımsız test sonuçları

Nihai LightGBM pipeline'ı tam eğitim kümesinde fit edilmiş ve hasta örtüşmesi olmayan test kümesinde bir kez değerlendirilmiştir.

| Metric | Result |
|---|---:|
| Average Precision | 0.238404 |
| ROC-AUC | 0.681927 |
| Accuracy | 0.745613 |
| Balanced Accuracy | 0.624135 |
| Precision | 0.210008 |
| Recall | 0.468007 |
| F1 | 0.289921 |

Seçilen eşikte karışıklık matrisi değerleri TN 13.678, FP 3.852, FN 1.164 ve TP 1.024'tür. Bu tarihsel sonuçlar klinik kullanıma hazır bir sistem iddiası taşımaz.

## Ablation çalışması ve ek deneyler

Referans AP 0,234570 değerine göre tek değişkenli ablation sonuçları şöyledir: weight'i koruma -0,000495; mode imputation -0,003854; constant filter'ı kaldırma 0,000000; rare grouping'i kaldırma -0,000124; ordinal encoding -0,010729; `log1p` adımını kaldırma 0,000000; feature engineering'i kaldırma -0,003681. Learning curve, validation curve, model tabloları ve hata özetleri `outputs/` klasöründe bulunur.

## Kurulum

Proje kökünde PowerShell açarak çalıştırın:

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
New-Item -ItemType Directory -Force data/raw, outputs | Out-Null
```

## Notebook'un çalıştırılması

`diabetes_project.ipynb` dosyasını proje kökünden açın, `.venv` kernel'ını seçin, kernel'ı yeniden başlatın ve mevcut hücreleri sırayla çalıştırın. Tam çalıştırma birkaç dakika sürebilir ve ham verilerin yerelde bulunmasını gerektirir.

Jupyter kurulumundan sonra komut satırından çalıştırmak için:

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 diabetes_project.ipynb
```

## Proje klasör yapısı

```text
.
├── diabetes_project.ipynb
├── README.md
├── requirements.txt
├── data_dictionary.csv
├── .gitignore
└── outputs/
    ├── 17 PNG grafik
    └── 19 CSV özet/sonuç tablosu
```

## Sınırlılıklar

- Veri tarihsel bir döneme ve sınırlı sayıdaki hastaneye aittir; başka kurumlara genellenebilirliği doğrulanmamıştır.
- Yeniden yatış yalnızca kaynak sistemde kaydedilen olayları temsil eder ve nedensellik göstermez.
- Grup bazlı ayrım hasta sızıntısını azaltır; ancak hasta içi bağımlılığı ve örnekleme sınırlılıklarını tamamen ortadan kaldırmaz.
- Eksiklikler, kodlama uygulamaları, hastane iş akışı ve tarihsel tedavi kalıpları yanlılık oluşturabilir.
- Eşik eğitim out-of-fold tahminlerinden seçilmiştir; yeni bir popülasyonda yeniden kalibrasyon gerekebilir.
- Model araştırma amaçlıdır ve doğrulanmış bir klinik karar destek sistemi değildir.

Ham hasta kayıtları, kişisel tanımlayıcılar, kimlik bilgileri, erişim anahtarları veya yerel bilgisayar yolları bu depoya eklenmemelidir. Akademik raporlar, proje notları, ham veriler, yerel ortamlar, checkpoint dosyaları ve geçici dosyalar `.gitignore` tarafından dışlanır.
