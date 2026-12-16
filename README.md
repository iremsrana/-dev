# Ege & Likya Rotaları — Seyahat ve Gezi Tanıtım Sitesi

Bu proje, **Web Teknolojileri Dönem Ödevi (Seçenek A – Bireysel Web Sitesi Geliştirme)** kapsamında **HTML5** ve **CSS3** kullanılarak hazırlanmış özgün bir seyahat ve gezi tanıtım web sitesidir.

## Hazırlayan
- **Ad Soyad:** [Adınız Soyadınız]
- **Öğrenci No:** [Öğrenci Numaranız]

## Proje Hakkında
**Ege & Likya Rotaları**, Türkiye'nin güneybatı kıyılarındaki saklı koyları, yürüyüş parkurlarını ve antik kentleri tanıtan çok sayfalı bir gezi rehberi sitesidir. Herhangi bir hazır şablon veya harici CSS kütüphanesi kullanılmadan, sıfırdan semantik HTML5 etiketleri ve modern CSS3 (Flexbox, Grid, CSS değişkenleri ve medya sorguları) ile geliştirilmiştir.

## Klasör ve Dosya Yapısı

```text
ege-likya-rotalari/
├── index.html          # Ana sayfa (karşılama alanı, öne çıkan rotalar, genel bakış)
├── rotalar.html        # Detaylı rota kartları ve karşılaştırma tablosu
├── rehber.html         # Ulaşım, konaklama, mevsim ve çanta hazırlığı rehberi
├── iletisim.html       # İletişim bilgileri ve HTML5 rota önerisi / bilgi formu
├── css/
│   └── style.css       # Tüm sayfalar için ortak CSS3 stil dosyası
├── images/
│   ├── kekova-hero.jpg # Kekova kıyıları kapak görseli
│   ├── datca-koyu.jpg  # Datça Yarımadası koy görseli
│   └── patara-antik.jpg# Patara Antik Kenti görseli
└── README.md           # Proje dokümantasyonu
```

## Kullanılan Teknolojiler ve Teknik Özellikler
- **HTML5:** Semantik yapı (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, `<form>`).
- **CSS3:** `:root` renk ve tipografi değişkenleri, Flexbox ile üst menü ve hizalama, CSS Grid ile duyarlı kart düzenleri, `@media` sorguları ile mobil uyumluluk.
- **Erişilebilirlik:** Görsellerde açıklayıcı `alt` metinleri, formlarda `<label>` eşleştirmeleri ve klavye odak (`:focus-visible`) stilleri.
