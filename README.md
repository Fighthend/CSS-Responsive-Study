# 📱 CSS Responsive Design & Media Queries Laboratory

Bu proje, bir web sayfasının farklı cihaz ekranlarına (Mobil, Tablet, Masaüstü) nasıl uyum sağladığını ve içeriğin bu boyutlara göre nasıl yönetildiğini öğrenmek için hazırladığım teknik bir çalışmadır.

## 🚀 Proje Amacı ve Kazanımlar

Bu çalışmada "Mobile-First" ve "Responsive Design" prensiplerini uygulayarak şu yetkinlikleri pekiştirdim:

* **Breakpoints (Kırılma Noktaları):** Cihaz genişliklerine göre (480px, 768px, 1024px, 1200px) özel CSS blokları oluşturma.
* **Display Control:** Farklı ekran boyutlarında belirli öğeleri gizleme (`display: none`) veya görünür kılma (`display: block`) mantığı.
* **Viewport Meta Tag:** Mobil cihazlarda tarayıcı ölçeklendirmesinin doğru çalışması için gerekli yapılandırma.
* **Logical Operators in CSS:** `min-width` ve `max-width` kullanarak hassas aralık belirleme (örneğin: 769px ile 1024px arası).

## 📊 Test Edilen Ekran Aralıkları

| Cihaz Türü | Genişlik Aralığı | Uygulanan Değişiklik |
| :--- | :--- | :--- |
| **Mobile** | 0px - 480px | `.mobile` sınıfı aktifleşir. |
| **Tablet** | 481px - 768px | `.tablet` sınıfı aktifleşir. |
| **Laptop** | 769px - 1024px | `.laptopdesktop` sınıfı aktifleşir. |
| **Desktop** | 1025px - 1199px | `.desktop` sınıfı aktifleşir. |
| **Large Screen** | 1200px + | `.large-screen` sınıfı aktifleşir. |

## 🛠️ Teknik Detaylar
Projeyi incelerken her satırda bulunan **açıklama satırları (comments)** sayesinde, hangi CSS kuralının hangi amaçla yazıldığını adım adım takip edebilirsiniz.


