# 🎯 Focus Roulette

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla%20JS-F7DF1E?logo=javascript&logoColor=black)

Rastgele bir konu çek, süreni belirle, odaklan ve öğrendiklerini not al. Klasik ve edebi bir arayüzle derinlemesine öğrenme deneyimi sunan, kurulum gerektirmeyen bir tarayıcı uygulaması.

![Focus Roulette ana ekranı](docs/screenshot.png)

## Özellikler

- 🎡 **Konu çarkı:** 342 konu arasından yavaşlayarak duran rastgele seçim
- ⏱ **Odak zamanlayıcı:** Hazır süreler (5 / 15 / 25 / 45 dk), duraklatma ve bitirme, ilerleme çubuğu
- 🔔 **Bildirim ve ses:** Süre dolunca tarayıcı bildirimi ve uyarı sesi, sekme başlığında geri sayım
- 📝 **Not defteri:** Çalışırken not al, gerçekten çalıştığın süreyle birlikte arşive kaydet
- 📚 **Arşiv:** Arama, kayıt silme, Markdown olarak dışa aktarma
- 📊 **İstatistikler:** Toplam araştırma, odak süresi ve günlük seri
- ⌨️ **Klavye kısayolları:** Esc ile pencereleri kapatma, Enter ile süreyi başlatma

## Nasıl çalışır

| Parça | Kullanılan tarayıcı özelliği |
|---|---|
| Arşiv ve istatistikler | `localStorage` |
| Süre dolunca uyarı | Notification API ve Web Audio API |
| Arşivi dışa aktarma | `Blob` ile `.md` dosyası oluşturma |
| Hareketli arka plan | Canvas 2D (`js/background.js`) |

Sunucu, veritabanı ya da harici kütüphane yoktur. Bütün veriler kullanıcının kendi tarayıcısında kalır.

## Kullanım

Kurulum gerekmez:

```bash
git clone https://github.com/gammzze/focus-roulette.git
```

Ardından `index.html` dosyasını tarayıcıda aç. Bildirimlerin çalışması için tarayıcının istediği bildirim iznini onayla.

## Proje yapısı

```text
focus-roulette/
├── index.html          # Sayfa iskeleti
├── css/style.css       # Arayüz stilleri
├── js/app.js           # Çark, zamanlayıcı, not defteri, arşiv ve istatistikler
├── js/background.js    # Hareketli arka plan
└── img/bg.jpg          # Arka plan görseli
```

## Geliştirici

**Gamze Ayar** · Kocaeli Üniversitesi, Bilişim Sistemleri Mühendisliği · [GitHub](https://github.com/gammzze)
