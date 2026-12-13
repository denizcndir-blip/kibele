# Kibele web sitesi

Tek dosyalık site: `index.html` (açılış sayfası + Yeşil Uygunluk Tarayıcısı demosu). Kurulum, sunucu ya da API anahtarı gerekmez.

## GitHub Pages ile yayınlama

1. github.com'da oturum aç, sağ üstte **+ → New repository**.
2. Ad: `kibele`, **Public** seç, **Create repository**.
3. Açılan sayfada **uploading an existing file** bağlantısına tıkla, `index.html` ve `README.md` dosyalarını sürükle, **Commit changes**.
4. Depoda **Settings → Pages**. "Branch" altında `main` ve `/ (root)` seç, **Save**.
5. 1–2 dakika sonra site `https://KULLANICI-ADIN.github.io/kibele` adresinde yayında.

Güncellemek için `index.html` dosyasını aynı yoldan yeniden yükle; site birkaç dakika içinde yenilenir.

## Doldurulacak alanlar (sarı işaretli)

- "Sahadan" bölümü: `[X]`, `[Y]`, `[Z]` görüşme sayıları ve izinli alıntı.
- İletişim e-postası: `index.html` içinde `var CONTACT="iletisim@kibele.example"` satırına gerçek adres yazılacak. Form, ziyaretçinin e-posta uygulamasını hazır metinle açar.
- Ücret bölümündeki 30.000 / 50.000 / 75.000 TL taslak fiyatlardır; ekipçe netleştirilecek.
- Ekip bölümündeki Ayşe alıntısı temsilidir; gerçek hikâye gelince değiştirilecek.

## Bilinen sınırlar

- Uygunluk kuralları ve tasarruf oranları taslaktır; resmî çağrı metinleriyle doğrulanacak.
- Başvuru özeti taslağı şablonla oluşturulur. Yapay zekâ ile yazım için bir sunucu fonksiyonu (ör. Cloudflare Workers) gerekir; anahtar asla `index.html` içine konmamalı.
