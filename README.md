## ❤️ Heart Disease Prediction

Bu proje, bireylerin **kalp hastalığına sahip olup olmadığını tahmin etmek**
amacıyla geliştirilmiş bir **Makine Öğrenmesi (Machine Learning)** çalışmasıdır.

Proje kapsamında temel veri analizi, veri temizleme, sınıflandırma modeli eğitme
ve **farklı makine öğrenmesi algoritmalarının karşılaştırılması** yapılmıştır.
Yapay zekâya yeni başlayanlar için örnek bir **orta seviye başlangıç projesidir**.

---

## 📊 Kullanılan Veri Seti

* **Kaynak:** UCI Machine Learning Repository – Heart Disease Dataset
* **Dosya:** `heart.csv`
* **Problem Türü:** Classification (Sınıflandırma)
* **Hedef Değişken:** `target`

  * `0` → Kalp hastalığı yok
  * `1` → Kalp hastalığı var

---

## 🧾 Veri Seti Özellikleri

Kullanılan başlıca sütunlar:

* `age` → Yaş
* `sex` → Cinsiyet (0: Kadın, 1: Erkek)
* `cp` → Göğüs ağrısı tipi
* `trestbps` → Dinlenme tansiyonu
* `chol` → Kolesterol
* `fbs` → Açlık kan şekeri
* `restecg` → Dinlenme EKG sonucu
* `thalach` → Maksimum kalp atış hızı
* `exang` → Egzersiz kaynaklı göğüs ağrısı
* `oldpeak` → ST depresyonu
* `slope` → ST eğimi
* `ca` → Büyük damar sayısı
* `thal` → Talasemi durumu

---

## 🧹 Veri Ön İşleme (Data Preprocessing)

Projede aşağıdaki veri ön işleme adımları uygulanmıştır:

* Veri seti incelendi 
* Eksik veriler kontrol edildi
* Gerekli sütunlar seçildi
* Özellikler (`x`) ve hedef değişken (`y`) ayrıldı
* Veri **Train / Test** olarak bölündü
* Model performansını artırmak için farklı algoritmalar denendi

---

## 🧠 Kullanılan Modeller

Projede aşağıdaki makine öğrenmesi algoritmaları kullanılmıştır:

* **Logistic Regression**
* **Decision Tree (Karar Ağacı)**
* **Random Forest**

Tüm modeller `scikit-learn` kütüphanesi kullanılarak eğitilmiştir.

---

## 📈 Model Başarımı

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | %86      |
| Decision Tree       | %75      |
| Random Forest       | %87      |

📌 **En yüksek doğruluk Random Forest modeli ile elde edilmiştir.**

---

## 🌳 Model İnceleme 

* Decision Tree modeli kullanılarak **özelliklerin karar mekanizmasına etkisi** incelenmiştir
* Random Forest ile **en etkili özellikler (feature importance)** analiz edilmiştir
* Bu sayede kalp hastalığını en çok etkileyen faktörler gözlemlenmiştir

---

## 🛠 Kullanılan Teknolojiler

* Python
* Google Colab
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

## 🚀 Nasıl Çalıştırılır?

1. Projeyi klonlayın:

   ```bash
   git clone https://github.com/ravzanurchuhaci/heart-disease-prediction.git
   ```

2. Google Colab veya Jupyter Notebook üzerinde `heart_disease.ipynb` dosyasını açın

3. Tüm hücreleri sırayla çalıştırın

---

## 🎯 Projenin Amacı

* Makine öğrenmesinin temel çalışma mantığını öğrenmek
* Gerçek bir sağlık verisi üzerinde model eğitmek
* Farklı sınıflandırma algoritmalarını karşılaştırmak
* Model yorumlama (feature importance, karar ağaçları) pratiği kazanmak
