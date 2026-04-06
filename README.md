# File Copier — Windows için Akıllı Dosya Senkronizasyonu

**File Copier**, birden fazla klasör arasında düzenli, kontrollü ve tekrarlanabilir kopyalama işlemleri yapmak için geliştirilmiş bir masaüstü uygulamasıdır.

Özellikle proje klasörleri, yedekleme hedefleri, ağ paylaşım alanları ve periyodik dosya aktarımları gibi senaryolarda, manuel kopyalama sürecini güvenli ve yönetilebilir bir iş akışına dönüştürür.

---

## 🎯 Uygulamanın Amacı

Günlük dosya operasyonlarında en sık yaşanan problemler:

- Aynı klasörleri tekrar tekrar elle seçmek
- Hangi dosyanın ne zaman kopyalandığını takip edememek
- Gereksiz tekrar kopyalamalar nedeniyle zaman kaybetmek
- Büyük aktarım işlemlerinde görünür ilerleme ve kontrol eksikliği

**File Copier**, bu ihtiyaçları tek bir uygulamada toplar:

- İş (job) bazlı yapı ile tekrar kullanılabilir senkronizasyon tanımları
- Çoklu kaynak klasör desteği
- Hedefe **incremental/akıllı kopyalama** yaklaşımı
- Dışlama kuralları ile gereksiz içerikleri filtreleme
- Loglama, ilerleme takibi ve iptal edebilme

---

## ✨ Öne Çıkan Özellikler

- **Job tabanlı çalışma modeli**: Bir kez tanımla, tekrar çalıştır
- **Çoklu kaynak klasörleri**: Tek job içinde birden fazla klasörü yönet
- **Akıllı kopyalama**: Değişen içeriklere odaklanarak verimlilik sağla
- **Dışlama kuralları**: Belirli dosya/klasörleri kopyalama dışında bırak
- **Çalışma görünürlüğü**: İlerleme durumu, loglar ve hata izleme
- **Kullanıcı deneyimi**: Karanlık/Aydınlık tema, Türkçe/İngilizce arayüz
- **Güncelleme kontrolü**: Yeni sürümlere uygulama içinden erişim

---

## 👤 Kimler İçin Uygun?

- Sık klasör senkronizasyonu yapan geliştiriciler
- Proje çıktıları veya dokümanları düzenli yedekleyen kullanıcılar
- Operasyonel dosya transferini standartlaştırmak isteyen ekipler
- Manuel kopyalama hatalarını azaltmak isteyen herkes

---

## 📥 İndirme

Güncel sürümü aşağıdaki sayfadan indirebilirsiniz:

- [GitHub Releases](https://github.com/TheRaven815/file_copier_releases/releases)

Her sürümde:

- Çalıştırılabilir Windows paketi (`.exe`)
- O sürüme ait değişiklik notları (release notes)

bulunur.

---

## 🚀 Kurulum ve İlk Çalıştırma

1. [GitHub Releases](https://github.com/TheRaven815/file_copier_releases/releases) sayfasından en son sürümü indirin.
2. İndirilen `.exe` dosyasını çalıştırın.
3. Windows SmartScreen uyarısı görürseniz:
   - **More info**
   - **Run anyway**

> Uygulama Windows ortamı için paketlenmiştir.

---

## 🧭 Hızlı Kullanım Akışı

1. **Yeni bir job oluşturun**
   - Job adı belirleyin
   - Kaynak klasör(ler)i ekleyin
   - Hedef klasörü seçin

2. **Kuralları yapılandırın**
   - Hariç tutulacak dosya/klasörleri tanımlayın
   - Gerekirse senkronizasyon tercihlerini özelleştirin

3. **Çalıştırın ve izleyin**
   - Kopyalama işlemini başlatın
   - İlerleme ve log ekranından süreci takip edin
   - İhtiyaç halinde işlemi iptal edin

4. **Aynı job’u tekrar kullanın**
   - Tekrar eden görevler için yeniden yapılandırma gerekmez

---

## 🔄 Güncellemeler

Yeni sürümler yayınlandıkça release sayfasında paylaşılır.

- Uygulama içinden güncelleme kontrolü yapabilirsiniz
- Ya da doğrudan releases sayfasını takip ederek yeni sürümleri indirebilirsiniz

---

## 📝 Sürüm Notları

Her sürüm, ilgili değişikliklerin açıklandığı release notları ile gelir.

Öneri: Güncelleme öncesinde release notlarını inceleyerek yenilikleri ve olası davranış değişikliklerini kontrol edin.

---

## ℹ️ Dağıtım Modeli Hakkında

Bu depo, **Windows son kullanıcı dağıtımı** odaklıdır. Yayınlanan içerik, uygulamanın kullanılabilir sürümlerine hızlı erişim sağlamak üzere düzenlenmiştir.

Kullanıcı açısından odak nokta:

- En güncel ve stabil pakete hızlı erişim
- Sürüm geçmişini ve değişiklikleri tek noktadan takip edebilme
- Kurulum/çalıştırma adımlarını sade şekilde uygulayabilme
