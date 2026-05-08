# 🍕 Dominos Turkey Account Checker - Premium GUI 🚀

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg?style=for-the-badge&logo=python&logoColor=white" alt="Python Version">
  <img src="https://img.shields.io/badge/UI-CustomTkinter-7B61FF.svg?style=for-the-badge" alt="UI CustomTkinter">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6.svg?style=for-the-badge&logo=windows&logoColor=white" alt="Platform Windows">
  <img src="https://img.shields.io/badge/Status-Active-2ECC71.svg?style=for-the-badge" alt="Status Active">
</p>

---

**Dominos Turkey Account Checker**, Dominos Türkiye hesaplarının durumunu kontrol etmek, bakiye (cüzdan), aktif siparişler ve geçmiş sipariş bilgilerini otomatik olarak yakalamak (capture) için tasarlanmış, son derece modern ve hızlı bir masaüstü uygulamasıdır. `CustomTkinter` kütüphanesi kullanılarak geliştirilen göz alıcı ve kullanıcı dostu arayüzü ile üst düzey bir deneyim sunar.

---

## ✨ Özellikler (Features)

*   🎨 **Premium Arayüz (Modern GUI):** Karanlık mod (Dark Mode) destekli, uyumlu renk paleti ve kart tasarımları ile göz yormayan modern tasarım.
*   ⚡ **Çoklu İş Parçacığı (Multi-threading):** Thread kaydırıcısı (slider) ile hızı anlık olarak ayarlayabilir, aynı anda onlarca hesabı kontrol edebilirsiniz.
*   📊 **Detaylı İstatistikler (Real-time Stats):** CPM (dakika başına kontrol), geçen süre, ilerleme çubuğu ve anlık başarılı/başarısız/hata sayıları.
*   🔍 **Gelişmiş Bilgi Yakalama (Full Capture):**
    *   💳 **Cüzdan Bakiyesi:** Hesapta tanımlı güncel bakiye (TL).
    *   📦 **Aktif Sipariş:** Devam eden siparişlerin sayısı ve durumu.
    *   🍕 **Son Sipariş:** Son siparişin tarihi, sipariş içeriği ve teslimat adresi (İl/İlçe).
*   📁 **Otomatik Kaydetme:**
    *   Bakiyesi olan hesaplar otomatik olarak `hits.txt` dosyasına kaydedilir.
    *   Bakiye bulunmayan ancak aktif olan diğer hesaplar `customs.txt` dosyasına kaydedilir.
*   🌈 **Gelişmiş Loglama Sekmeleri:** Loglar, Başarılı (Hits), Custom, Başarısız (Bads) ve Hata (Errors) durumları için ayrılmış renkli sekme panelleri.

---

## 📸 Ekran Görüntüsü Yapısı

Uygulama, profesyonel bir kontrol paneline (Dashboard) sahiptir:
*   **Üst Panel:** Durum göstergesi (ONLINE/OFFLINE) ve başlık alanı.
*   **İstatistik Kartları:** Hızlı veri takibi sağlayan 5 ayrı premium kart tasarımı.
*   **Kontrol Paneli:** Combo dosyasını yükleme, Thread sayısı belirleme, Başlat/Durdur butonu ve anlık CPM / Süre takibi.
*   **İçerik Sekmeleri:** İşlem detaylarını canlı takip edebileceğiniz konsol çıktıları.

---

## 🛠️ Kurulum ve Gereksinimler

Uygulamayı çalıştırmak için bilgisayarınızda **Python 3.8** veya üzeri bir sürümün yüklü olması gerekmektedir.

### 1. Depoyu Klonlayın (Clone the Repository)

```bash
git clone https://github.com/Laxarat07/DominosChecker.git
cd DominosChecker
```

### 2. Gerekli Kütüphaneleri Yükleyin (Install Dependencies)

Gerekli tüm Python paketlerini yüklemek için aşağıdaki komutu çalıştırın:

```bash
pip install requests customtkinter
```

### 3. Uygulamayı Başlatın (Run the App)

```bash
python gui_checker.py
```

---

## 📝 Kullanım Kılavuzu

1.  Uygulamayı çalıştırın.
2.  **LOAD COMBO** butonuna tıklayarak kontrol etmek istediğiniz hesap listesini içeren `.txt` dosyasını seçin. Combo dosyanızın formatı `eposta:şifre` şeklinde olmalıdır:
    ```text
    ornek@eposta.com:sifre123
    test@gmail.com:testpass456
    ```
3.  **Threads** kaydırıcısını sürükleyerek eşzamanlı çalışacak iş parçacığı sayısını (örneğin 20) belirleyin.
4.  **START** butonuna basarak kontrol işlemini başlatın.
5.  Sonuçları uygulamanın içerisindeki **HITS** ve **CUSTOMS** sekmelerinden canlı olarak izleyebilir veya proje dizininde oluşan `hits.txt` ile `customs.txt` dosyalarından inceleyebilirsiniz.

---

## ⚠️ Sorumluluk Reddi (Disclaimer)

Bu yazılım yalnızca **eğitim ve test amaçlı** geliştirilmiştir. Kullanıcıların bu araçla yapacağı işlemlerden doğacak tüm sorumluluk tamamen kendilerine aittir. Geliştirici, yazılımın kötüye kullanımından hiçbir şekilde sorumlu tutulamaz.

---

<p align="center">
  Geliştiriciye destek olmak için depoyu <b>yıldızlamayı (⭐)</b> unutmayın!
</p>
