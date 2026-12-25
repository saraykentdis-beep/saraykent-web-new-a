# Özel Saraykent Ağız ve Diş Sağlığı Polikliniği

Klinik web sitesi için tek sayfalık, Türkçe, mobil uyumlu HTML/CSS/JavaScript projesi.

## Dosya yapısı

```text
saraykent-klinik-github/
├── index.html          # Web sitesinin ana dosyası
├── README.md           # Proje ve yayınlama bilgileri
├── .gitignore          # Git tarafından yok sayılacak dosyalar
└── assets/
    └── README.md       # Gerçek fotoğraf ve logo ekleme notları
```

## Yerel olarak görüntüleme

1. ZIP dosyasını klasöre çıkarın.
2. `index.html` dosyasını Chrome, Edge veya Firefox ile açın.

Bu sürüm tek başına çalışır; derleme, Node.js veya paket kurulumu gerektirmez.

## GitHub'a yükleme

1. GitHub'da yeni bir repository oluşturun.
2. Bu ZIP içindeki dosyaları repository'nin kök dizinine yükleyin. `index.html` doğrudan kök dizinde bulunmalıdır.
3. Repository'de **Settings → Pages** bölümünü açın.
4. **Deploy from a branch** seçeneğini seçin; branch olarak `main`, klasör olarak `/ (root)` belirleyip kaydedin.
5. GitHub Pages yayınlama işlemi tamamlandığında verilen adres üzerinden siteyi açın.

## Yayın öncesi tamamlanması gerekenler

- Klinik logosunu ve gerçek klinik fotoğraflarını `assets/` klasörüne ekleyin; `index.html` içindeki görsel yer tutucularını gerçek dosyalarla değiştirin.
- Çalışma saatlerini ve iletişim bilgilerini klinikle teyit edin.
- Google Places / Google Business Profile fotoğrafları kullanılacaksa sunucu taraflı entegrasyon kurun. Gizli API anahtarlarını HTML veya JavaScript içine koymayın.
- Harita, yorum ve hekim bilgilerini yayından önce ilgili kaynaklardan tekrar doğrulayın.
- KVKK aydınlatma metni, çerez kullanımı ve sağlık mevzuatına uygunluk kontrollerini tamamlayın.

## Teknik notlar

- Sayfa dili Türkçedir (`lang="tr"`).
- Duyarlı tasarım ve temel erişilebilirlik işaretlemeleri içerir.
- Bu proje, harici bir framework veya derleme aracı kullanmaz.
- Gerçek olmayan fotoğraf veya hasta yorumu eklenmemiştir; doğrulanması gereken alanlar yer tutucu olarak bırakılmıştır.
