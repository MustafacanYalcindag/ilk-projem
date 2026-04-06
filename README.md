📚 Smart Library Management System (v1 - OOP)
🎯 Proje Amacı

Bu proje, bir kütüphane sisteminde:

Kitapları yönetmek
Üyeleri takip etmek
Ödünç alma ve iade işlemlerini gerçekleştirmek

amacıyla geliştirilmiştir.

Python dilinde Nesne Yönelimli Programlama (OOP) mantığı kullanılarak tasarlanmıştır.

🧠 Kullanılan OOP Kavramları
Class (Sınıf)
Attribute (Özellik)
Method (Metot)
Default Values (Varsayılan Değerler)
Inheritance (Kalıtım)
🏗️ Sınıflar ve Yapı
📖 book Sınıfı

Kitapları temsil eder.

Özellikler:

title → Kitap adı
outhor → Yazar adı
year → Yayın yılı
is_available → Kitap müsait mi? (Default: True)
👤 member Sınıfı

Kütüphane üyelerini temsil eder.

Özellikler:

name → Üye adı
memberid → Üye ID
elindekikitaplar → Üyenin aldığı kitaplar (liste)

Metotlar:

barrow_book(book)
→ Kitap müsaitse ödünç alır
return_book(book)
→ Kitabı iade eder
💻 digitalbook Sınıfı (Inheritance)

book sınıfından türetilmiştir.

Ek Özellik:

filesize → Dosya boyutu

Metot:

dowload()
→ Dijital kitabı indirir
⚙️ Nasıl Çalışır?
1. Kitap oluşturma
kitap1 = book("sol ayağım","mustafa yalcindag",1962)
2. Üye oluşturma
uye1 = member("mustafa",2533)
3. Kitap ödünç alma
uye1.barrow_book(kitap1)
4. Kitap iade etme
uye1.return_book(kitap1)
5. Dijital kitap kullanımı
dijitalkitap = digitalbook("gsb bilgilendirme","gsb başkanı",2025,250)
dijitalkitap.dowload()
📌 Önemli Notlar
is_available değişkeni varsayılan (default) olarak True değerine sahiptir.
Aynı kitap aynı anda birden fazla kullanıcıya verilemez.
digitalbook, book sınıfının tüm özelliklerini miras alır.

🚀 Geliştirme Fikirleri (v2 için)
Kitap arama sistemi ekleme
Gecikme (late fee) hesaplama
Veritabanı bağlantısı (SQLite)
Kullanıcı arayüzü (GUI / Web)
Admin paneli
👨‍💻 Geliştirici

Mustafa Can
