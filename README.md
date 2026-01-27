# 🚘 AlfhCar: AI-Powered Vehicle Recognition System

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

**AlfhCar**, derin öğrenme (Deep Learning) tabanlı, ileri seviye bir araç tanıma ve sınıflandırma sistemidir. Proje, Google'ın **InceptionV3** mimarisi üzerine kurgulanmış olup, **Transfer Learning (Aktarımlı Öğrenme)** ve **Fine-Tuning (İnce Ayar)** yöntemleriyle yüksek doğruluk oranlarını hedefler.

Kullanıcı dostu arayüzü sayesinde veri seti oluşturma, model eğitimi ve detaylı performans analizi (Confusion Matrix, Loss/Accuracy Grafikleri) işlemlerini tek bir panelden yönetebilirsiniz.

---

## 🌟 Temel Özellikler

* **🧠 Güçlü CNN Mimarisi:** GoogleLeNet (InceptionV3) tabanlı özelleştirilmiş model yapısı.
* **🔄 Transfer Learning & Fine-Tuning:** ImageNet ağırlıkları kullanılarak, son katmanların "Fine-Tuning" yöntemiyle özelleştirilmesi.
* **📊 Otomatik Raporlama:** Eğitim sonrası **Confusion Matrix** ve **Başarı Grafikleri** (Loss/Accuracy) otomatik olarak oluşturulur ve yüksek çözünürlüklü (HD) olarak kaydedilir.
* **🖥️ Modern Arayüz (GUI):** `CustomTkinter` ile geliştirilmiş, karanlık mod destekli profesyonel arayüz.
* **⚡ Optimize Performans:** `Threading` yapısı sayesinde arayüz donmadan arka planda eğitim.
* **Data Augmentation:** Veri çeşitliliğini artırmak için eğitim sırasında otomatik görüntü işleme.

---

## 🛠️ Kullanılan Teknolojiler

Bu proje endüstri standardı kütüphaneler kullanılarak geliştirilmiştir:

* **Çekirdek:** Python 3.x
* **Yapay Zeka:** TensorFlow, Keras
* **Model:** InceptionV3 (Pre-trained on ImageNet)
* **Arayüz:** CustomTkinter
* **Görüntü İşleme:** OpenCV, PIL (Pillow)
* **Veri Analizi & Görsel:** Matplotlib, Seaborn, Scikit-Learn, NumPy

---

## ⚙️ Kurulum

Projeyi çalıştırmak için aşağıdaki adımları izleyin:

1.  **Repoyu Klonlayın:**
    ```bash
    git clone [https://github.com/kullaniciadi/AlfhCar.git](https://github.com/kullaniciadi/AlfhCar.git)
    cd AlfhCar
    ```

2.  **Gerekli Kütüphaneleri Yükleyin:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Uygulamayı Başlatın:**
    ```bash
    python main.py
    ```

---

## 🚀 Nasıl Kullanılır?

1.  **Veri Seti Oluşturma:** "VERİ SETİNE EKLE" butonu ile araç fotoğraflarını yükleyin. AlfhCar, dosyaları marka/model ismine göre otomatik klasörler.
2.  **Model Eğitimi (Fine-Tuning):** "MODELİ EĞİT" butonuna basın. Sistem, InceptionV3 modelinin son bloklarını kilitleyerek veya açarak (Fine-Tuning stratejisi) eğitime başlar.
3.  **Sonuçları İnceleme:** Eğitim bitiminde "SONUÇ GRAFİKLERİ" butonuna tıklayın. Başarı grafikleri ve Confusion Matrix ekrana gelir, aynı zamanda proje klasörüne `.png` olarak kaydedilir.
4.  **Test/Tahmin:** "GÖRÜNTÜ ANALİZİ YAP" butonu ile modeli test edin.

---

## 🧠 Model Mimarisi ve Teknik Detaylar (Mühendislik Yaklaşımı)

Projede, sıfırdan eğitim yerine daha verimli olan **Transfer Learning** yöntemi tercih edilmiştir:

1.  **Base Model:** InceptionV3. İlk 250 katman dondurulmuştur (Frozen) çünkü temel öznitelikleri (kenar, köşe vb.) korumak amaçlanmıştır.
2.  **Custom Head (Sınıflandırıcı):**
    * `GlobalAveragePooling2D`: Vektörizasyon ve boyut indirgeme.
    * `Dense (1024, ReLU)`: Yüksek kapasiteli karar katmanı.
    * `Dropout (0.5)`: Overfitting (Aşırı öğrenme) önleyici katman.
    * `Dense (Softmax)`: Sınıflandırma çıktısı.
3.  **Optimizasyon:** `Adam` optimizasyon algoritması, **Learning Rate: 0.00001 (1e-5)** olarak ayarlanmıştır. Bu düşük öğrenme hızı, "Catastrophic Forgetting" (önceki bilgilerin silinmesi) riskini önleyerek hassas öğrenme sağlar.

---

## 📷 Ekran Görüntüleri

### Ana Arayüz
Programın başlangıç ekranı ve veri yükleme paneli.
![Ana Arayüz Görünümü](screenshots/ana_menu.png)

### Test Sonucu
Test sonrasında yapılan tahmin ve güven oranı.
![Analiz Grafikleri](screenshots/deneme.png)

---

## 📄 Lisans

Bu proje **MIT Lisansı** ile lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakabilirsiniz.

---

**Geliştirici:** Türker Efe Şahin  
**İletişim:** turkerefe11@gmail.com
