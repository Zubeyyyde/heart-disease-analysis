#  Kalp Hastalığı Sınıflandırması - Model Performansının İstatistiksel Değerlendirilmesi

##  Proje Özeti

Bu projede, kalp hastalığı tahmini yapan bir makine öğrenmesi modelinin performansı istatistiksel yöntemlerle değerlendirilmiştir.

Amaç, yalnızca doğruluk (accuracy) metriğine bakmak yerine, model performansının istatistiksel olarak anlamlı olup olmadığını incelemektir. Bu kapsamda olasılık dağılımları, hipotez testleri ve Merkezi Limit Teoremi kullanılmıştır.

---

##  Veri Seti

* **Adı:** Heart Disease Dataset

* **Kaynak:** UCI Machine Learning Repository / Kaggle

* **Gözlem Sayısı:** 1025

* **Özellik Sayısı:** 14 giriş değişkeni (age, sex, cp, trestbps, chol vb.)

* **Hedef Değişken:**

  * 0 → Kalp hastalığı yok
  * 1 → Kalp hastalığı var

* **Sınıf Dağılımı:**

  * Hastalık var: %51.3
  * Hastalık yok: %48.7

* **Eksik Veri:** Yok

---

##  Yöntem

###  Makine Öğrenmesi Modeli

* Logistic Regression
* Eğitim/Test bölmesi (%80 / %20)
* Özellik ölçekleme (StandardScaler)

###  Performans Metrikleri

* Accuracy
* Confusion Matrix
* Precision, Recall, F1-score

###  İstatistiksel Modelleme

* Bernoulli dağılımı (doğru/yanlış tahmin)
* Binom dağılımı (doğru tahmin sayısı)
* %95 güven aralığı
* Hipotez testi (Z-test)
* Etki büyüklüğü (Cohen’s h)
* Güç analizi

###  Merkezi Limit Teoremi (CLT)

* 5-Katlı Cross Validation
* Tekrarlı CV (5×3)
* Normallik testleri (Shapiro-Wilk, KS testi)

---

## Sonuçlar

###  Model Performansı

* **Doğruluk (Test Seti):** %80.98
* **Doğru Tahmin Sayısı:** 166 / 205

###  Confusion Matrix Yorumu

* Hasta sınıfı için recall (%91) yüksek → model hastaları iyi yakalıyor
* Precision (%76) daha düşük → bazı yanlış pozitifler mevcut

 Model, hastaları kaçırmamak üzerine daha duyarlı çalışmaktadır (tıbbi açıdan olumlu).

---

###  %95 Güven Aralığı

* **[75.6%, 86.3%]**

Bu sonuç, modelin gerçek doğruluğunun büyük olasılıkla bu aralıkta olduğunu gösterir.

---

###  Hipotez Testleri

#### Test 1: Model %80’den iyi mi?

* p-değeri = 0.3635
   İstatistiksel olarak anlamlı değil

#### Test 2: Model %75’ten iyi mi?

* p-değeri = 0.0241
   İstatistiksel olarak anlamlı

---

###  Etki Büyüklüğü

* %80 ile karşılaştırma → ihmal edilebilir fark
* %75 ile karşılaştırma → küçük etki

---

###  CLT ve Cross Validation

* Ortalama doğruluk: **%83.98 ± 0.016**
* CV sonuçları test setinden daha yüksek

Normallik testleri:

* Shapiro-Wilk (p = 0.0346) → normallik reddedilir
* KS testi → normallik kabul edilebilir

-Küçük örneklem (n=15) nedeniyle sapma beklenen bir durumdur.

---

##  Temel Çıkarımlar

* Model yaklaşık **%81 doğruluk** ile iyi performans göstermektedir.
* Ancak %80 eşiğini geçtiği istatistiksel olarak kanıtlanamamıştır.
* %75 eşiğini ise anlamlı şekilde geçmektedir.
* Cross-validation sonuçları modelin **stabil ve genellenebilir** olduğunu göstermektedir.
* Model özellikle hastalık tespitinde başarılıdır.

---

## Sonuç

Model pratik olarak güçlü bir performans göstermektedir, ancak %80 doğruluk seviyesini geçtiğine dair yeterli istatistiksel kanıt bulunmamaktadır.

Buna rağmen %75 seviyesinin üzerinde anlamlı performans göstermesi, modelin kullanılabilir olduğunu göstermektedir. Daha iyi sonuçlar için özellik mühendisliği veya farklı modeller denenebilir.

---

## Nasıl Çalıştırılır

1. Gerekli kütüphaneleri yükleyin:

```bash id="6xqzci"
pip install -r requirements.txt
```

2. Notebook’u çalıştırın:

```bash id="m5z4dl"
jupyter notebook main_analysis.ipynb
```

---

## Gereksinimler

* numpy
* pandas
* matplotlib
* seaborn
* scikit-learn
* scipy

---

## Hazırlayan

Zübeyde Bozkurt 240121020
