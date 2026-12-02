 
 Cüzdanım – Kişisel Finans ve Bütçe Yönetimi

Cüzdanım, kullanıcıların günlük harcamalarını, borç ve alacaklarını, aboneliklerini ve aylık bütçelerini kolayca yönetebilmeleri için geliştirilmiş bir Flutter mobil uygulamasıdır.

Modern Glassmorphism tasarımı ve sade arayüzü sayesinde kişisel finans takibini daha kolay ve keyifli hale getirir.

 Özellikler

 Bütçe Yönetimi

* Aylık bütçe belirleme ve düzenleme
* Toplam harcama ve kalan bütçe takibi
* Harcama oranını gösteren ilerleme çubuğu

 Harcama Takibi

* Yeni harcama ekleme ve silme
* Harcamaları kategorilere ayırma
* Harcama tarihi belirleme
* Kategori bazlı harcama özeti

Desteklenen kategoriler:

* Market
* Ulaşım
* Fatura
* Eğlence
* Sağlık
* Diğer

Borç ve Alacak Yönetimi

* Borç ve alacak kaydı oluşturma
* Kişi ve tutar bilgisi ekleme
* Vade tarihi belirleme
* Ödenen borçları işaretleme
* Borç ve alacakları silme

Abonelik Takibi

* Aylık abonelik kaydı oluşturma
* Abonelik tutarlarını takip etme
* Yenilenme tarihi belirleme
* Yenilenmeye kalan günleri görüntüleme
* Yaklaşan abonelikleri ana ekranda gösterme

Finansal Özet

* Aylık toplam bütçe görünümü
* Toplam harcama hesaplama
* Abonelik giderlerini görüntüleme
* Kategori bazlı harcama dağılımı
* Yaklaşan abonelik yenilenmelerini takip etme

Tasarım

Cüzdanım, modern Glassmorphism tasarım anlayışıyla geliştirilmiştir.

* Gradient arka plan
* Buzlu cam (Blur) efektleri
* Yarı saydam kartlar
* Cupertino tarzı form ve tarih seçiciler
* Animasyonlu sekme geçişleri
* Koyu tema ve pastel renk detayları

🛠️ Kullanılan Teknolojiler

Teknoloji	Kullanım Amacı
Dart	Programlama dili
Flutter	Mobil uygulama geliştirme
Material Design	Arayüz bileşenleri
Cupertino Widgets	iOS tarzı arayüz bileşenleri
SharedPreferences	Yerel veri saklama
JSON	Veri serileştirme ve ayrıştırma

Teknik Yapı

Uygulama Flutter StatefulWidget yapısı kullanılarak geliştirilmiştir.

* UI Layer: Flutter Material ve Cupertino Widgets
* State Management: StatefulWidget ve setState
* Local Storage: SharedPreferences
* Data Serialization: JSON Encode / Decode
* Data Models: Harcama, Borc ve Abonelik sınıfları

Kullanıcı verileri cihaz üzerinde SharedPreferences aracılığıyla saklanır. Uygulama yeniden açıldığında kayıtlı bütçe, harcamalar, borçlar ve abonelikler yüklenir.

💾 Veri Saklama

Cüzdanım, kullanıcı verilerini yerel olarak saklamak için SharedPreferences kullanır.

Saklanan veriler:

* Aylık bütçe
* Harcama kayıtları
* Borç ve alacak kayıtları
* Abonelik bilgileri

Veriler JSON formatında saklanır ve uygulama yeniden başlatıldığında tekrar yüklenir.

