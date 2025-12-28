# Büyük Dil Modelleri ile Pazar ve Konum Analizi

Bu proje, Büyük Dil Modelleri (LLM) ve çeşitli veri kaynaklarını kullanarak belirli bir bölge için detaylı pazar analizi, rekabet durumu değerlendirmesi ve stratejik iş firi önerileri sunan bir yapay zeka asistanıdır.

## 🚀 Proje Hakkında

Uygulama, kullanıcıdan alınan ilçe/şehir bilgisini işleyerek şu adımları gerçekleştirir:
1.  **Konum Analizi**: Geopy ve Wikipedia API kullanarak bölgenin demografik ve coğrafi özelliklerini çıkarır.
2.  **Veri Toplama**: OpenStreetMap (Overpass API) üzerinden bölgedeki mevcut işletmeleri (kafe, restoran, market vb.) sayar ve rekabet yoğunluğunu belirler.
3.  **Yapay Zeka Yorumu**: Toplanan tüm verileri `Qwen/Qwen2.5-1.5B-Instruct` dil modeline besleyerek detaylı, gerekçeli iş fikirleri ve stratejiler üretir.
4.  **Finansal Tahminler**: Seçilen iş fikirleri için tahmini günlük/aylık ciro ve yatırım geri dönüş süresi (ROI) hesaplar.
5.  **Kullanıcı Arayüzü**: Sonuçları Gradio tabanlı interaktif bir web arayüzünde sunar.

## ✨ Özellikler

*   **Akıllı Konum Tespiti**: İlçe isminden koordinat ve sınırları (bbox) otomatik bulur.
*   **Gerçek Zamanlı Rekabet Verisi**: Bölgedeki kafe, restoran, fırın, spor salonu, kuaför vb. sayılarını analize dahil eder.
*   **Fail-Safe (Hata Toleranslı) Mod**: Harita API'si yanıt vermezse simülasyon modu devreye girerek tahmini verilerle analizi sürdürür.
*   **LLM Destekli Danışmanlık**: Sadece veri sunmaz, veriyi yorumlayarak "neden bu iş yapılmalı?", "hedef kitle kim?" gibi sorulara yanıt verir.
*   **Kolay Arayüz**: Kod bilmeyenler için basit metin kutusu ve buton ile çalışır.

## 🛠️ Kurulum ve Gereksinimler

Proje Google Colab üzerinde veya GPU destekli yerel bir ortamda çalıştırılmak üzere tasarlanmıştır.

### Gerekli Kütüphaneler
Aşağıdaki komut proje başında otomatik çalıştırılır, ancak manuel kurulum için:

```bash
pip install transformers accelerate bitsandbytes wikipedia-api requests gradio geopy
```

### Donanım Önerisi
*   LLM modeli (`Qwen2.5-1.5B`) için en az **T4 GPU** (Google Colab Free Tier yeterlidir) veya 8GB+ VRAM önerilir.

## 💻 Nasıl Kullanılır?

1.  **Notebook'u Açın**: `Büyük Dil Modelleri ile Embedding Tabanlı Metin Analizi.ipynb` dosyasını Jupyter Notebook veya Google Colab'da açın.
2.  **Hücreleri Çalıştırın**: Sırasıyla tüm hücreleri çalıştırarak kütüphanelerin yüklenmesini ve fonksiyonların tanımlanmasını bekleyin.
3.  **Arayüzü Başlatın**: En sondaki hücre çalıştığında bir Gradio linki (örneğin: `Running on public URL: https://...gradio.live`) verilecektir.
4.  **Analiz Yapın**: Açılan sayfada analiz etmek istediğiniz konumu (örneğin: "İstanbul Kadıköy") girin ve "Analizi Başlat" butonuna basın.

## 📊 Kullanılan Teknolojiler

*   **Python**: Ana programlama dili.
*   **Hugging Face Transformers**: LLM entegrasyonu.
*   **Overpass API**: Harita verileri.
*   **Wikipedia-API**: Bölge hakkında genel bilgi.
*   **Gradio**: Web arayüzü.

## ⚠️ Notlar

*   Harita verileri OpenStreetMap tabanlıdır, anlık değişiklikleri göstermeyebilir.
*   Finansal tahminler **yatırım tavsiyesi değildir**, genel piyasa ortalamalarına dayalı simülasyonlardır.
