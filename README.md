# KARAKAR Güvenlik | DVR / NVR HDD Hesaplama Aracı

[KARAKAR Güvenlik](https://www.karakarguvenlik.com.tr) için hazırlanan bu arayüz, DVR ve NVR tabanlı güvenlik kamera sistemlerinde yaklaşık HDD kapasitesi hesaplamak amacıyla geliştirilmiştir.

Kamera sayısı, çözünürlük, sıkıştırma türü, FPS, günlük kayıt süresi ve saklama günü gibi değişkenleri kullanır. Buna göre önerilen depolama kapasitesini TB ve GB cinsinden sunar.

## Proje Amacı

Güvenlik sistemleri tekliflerinde en kritik başlıklardan biri kayıt depolama planlamasıdır.

Eksik kapasite seçimi kayıt kaybına neden olabilir. Gereğinden büyük kapasite seçimi ise maliyeti artırır. Bu proje, ön keşif ve teklif hazırlık süreçlerinde hızlı, anlaşılır ve kurumsal bir hesaplama deneyimi sunmak için oluşturulmuştur.

## Öne Çıkan Özellikler

- DVR ve NVR sistem seçimi
- Kamera sayısına göre hesaplama
- 1080p, 4 MP, 5 MP ve 4K çözünürlük profilleri
- H.264, H.265 ve H.265+ desteği
- FPS tabanlı bitrate yaklaşımı
- Günlük kayıt süresi belirleme
- Saklama günü tanımlama
- Güvenlik payı ekleme
- Yaklaşık toplam HDD ihtiyacı üretme
- Standart disk kapasitesine göre öneri sunma
- Kurumsal KARAKAR Güvenlik arayüzü

## Kullanım Senaryosu

Bu araç aşağıdaki süreçlerde kullanılabilir:

- Güvenlik kamera sistemi teklif hazırlığı
- DVR / NVR keşif planlaması
- Müşteri ön bilgilendirme sunumları
- Depolama ihtiyacı ön analizi
- Satış ekibi için hızlı kapasite tahmini

## Nasıl Çalışır

Sistem yaklaşık bitrate mantığıyla hesaplama yapar.

Hesaplama sürecinde şu veriler dikkate alınır:

1. Kamera başına tahmini bitrate
2. Günlük kayıt süresi
3. Toplam kamera adedi
4. Saklama süresi
5. Ek güvenlik payı

Bu yapı sayesinde, sahaya çıkmadan önce yaklaşık disk ihtiyacı çıkarılabilir.

## Kullanılan Teknolojiler

- HTML5
- CSS3
- Vanilla JavaScript

Ek kütüphane kullanılmadan hazırlanmıştır. Bu sayede hızlı açılır, kolay düzenlenir ve farklı projelere rahat uyarlanır.

## Dosya Yapısı

```bash
project/
│
├── index.html
└── README.md
