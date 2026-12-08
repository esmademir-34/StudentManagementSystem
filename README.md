# 🎓 Öğrenci Yönetim Sistemi

C programlama dili kullanılarak geliştirilmiş, modüler yapıya sahip konsol tabanlı bir Öğrenci Yönetim Sistemi.

## 📌 Proje Hakkında

Bu proje, öğrenci kayıtlarının düzenli ve kolay bir şekilde yönetilmesini sağlamak amacıyla geliştirilmiştir.

Öğrenci ekleme, silme, güncelleme, arama, filtreleme ve istatistiksel değerlendirme gibi temel yönetim işlemlerini gerçekleştirebilmektedir.

Proje, modüler programlama yaklaşımıyla geliştirilmiş olup öğrenci işlemleri, dosya işlemleri ve istatistik işlemleri ayrı dosyalarda düzenlenmiştir.

## ✨ Özellikler

- Öğrenci ekleme ve listeleme
- Öğrenci numarasına veya ismine göre arama
- Öğrenci bilgilerini güncelleme
- Öğrenci kaydı silme
- Bölüm ve sınıfa göre filtreleme
- Genel not ortalamasına (GNO) göre sıralama
- Öğrenci istatistiklerini görüntüleme
- Öğrenci verilerini ikili (binary) dosyada saklama
- Kayıtlı verileri dosyadan yükleme
- Öğrenci kayıtlarını CSV formatında dışa aktarma

## 🛠️ Kullanılan Teknolojiler

- C Programlama Dili
- GCC Derleyicisi
- Visual Studio Code

## 📂 Proje Dosya Yapısı

```text
StudentManagementSystem/
│
├── main.c
├── student.c
├── student.h
├── file_operations.c
├── file_operations.h
├── statistics.c
├── statistics.h
└── README.md
```

### Modüler Yapı

- **main.c:** Programın ana akışını ve menü işlemlerini yönetir.
- **student.c / student.h:** Öğrenci kayıt ve yönetim işlemlerini içerir.
- **file_operations.c / file_operations.h:** Dosyaya veri kaydetme, veri okuma ve CSV dışa aktarma işlemlerini gerçekleştirir.
- **statistics.c / statistics.h:** Öğrenci verileri üzerinden istatistiksel hesaplamaları gerçekleştirir.

## ⚙️ Kurulum ve Çalıştırma

Projeyi bilgisayarınıza indirdikten sonra GCC derleyicisiyle derleyebilirsiniz.

### 1. Derleme

```bash
gcc main.c student.c file_operations.c statistics.c -o StudentManagementSystem.exe
```

### 2. Çalıştırma

Windows:

```bash
.\StudentManagementSystem.exe
```

## 🎯 Projenin Amacı

Bu proje geliştirilirken C programlama dilinde öğrendiğim konuları uygulamaya dökmek; modüler programlama, fonksiyon kullanımı, dosya işlemleri ve veri yönetimi konularında deneyim kazanmak hedeflenmiştir.

## 📌 Proje Durumu

v1.0 – İlk sürüm tamamlandı.

---

**Geliştirici:** Esma Demir
