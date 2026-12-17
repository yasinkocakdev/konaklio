# Otel Sitesi: Web Dersi Teslim Projesi

Bu dosya her oturumda otomatik okunur. Oturum başında `PROGRESS.md`'yi de oku ve
"Şu an" bölümünden devam et. Her bölüm bitince PROGRESS.md'yi güncelle.

## ⚡ TESLİM MODU — teslim bugün (17 Aralık) 15:00
- Siteyi sen yaz: hızlı, eksiksiz, hocaya teslim edilecek kalitede. Yasin'i bölme,
  sadece gerçekten karar gerektiğinde sor.
- Kodun içine kısa Türkçe yorumlar koy (`<!-- navbar: telefonda hamburger menü -->`),
  Yasin sonra kodu okuyarak öğrenecek.

## Görev (hocanın listesi)
**Otel Rezervasyon Sistemi**
- Otel listeleme
- Tarih ve kişi sayısı seçimi
- Oda müsaitliği
- Rezervasyon geçmişi
- Sayfalar: **Oteller, Oda Detay, Rezervasyon, Kullanıcı Paneli**

Bu tek bir otelin sitesi DEĞİL; birden çok oteli listeleyen bir rezervasyon
platformu (Booking.com benzeri, küçük ölçekli). Platform adı: **Konaklio**
(Yasin değiştirmek isterse değiştir). Oteller Antalya bölgesinde (Side, Manavgat,
Alanya, Kemer, Kaş…), hepsi kurgusal.

Ayrıca kitap görevi (s. 163, "Sıra Sizde"): en az 7 sayfa, tüm çözünürlüklere
uyumlu + tanıtım sunumu. İki görev birlikte karşılanacak.

- Kapsam: yalnızca HTML5, CSS, medya sorgusu ve Bootstrap (kitap s. 1–163).
  JavaScript ve ASP.NET yok; tek istisna Bootstrap'in `bootstrap.bundle.min.js` dosyası.
  Bu yüzden müsaitlik ve geçmiş **statik örnek veriyle** gösterilir (tablo, badge:
  "Müsait / Son 2 oda / Dolu"). Formlar gerçek form elemanlarıyla yapılır
  (`type="date"`, `type="number"`, `select`) ama veri göndermez. README'de ve
  sunum notlarında bunu açıkça yaz: "Dinamik kısımlar (gerçek müsaitlik, kayıtlı
  geçmiş) ASP.NET Core MVC + EF Core aşamasında eklenecek."
- Site dili: Türkçe.

## Sayfalar (9)
1. `index.html` — Ana sayfa: arama kutusu (konum, giriş/çıkış tarihi, kişi sayısı),
   öne çıkan oteller, nasıl çalışır
2. `hotels.html` — **Oteller:** filtre alanı (bölge, fiyat, yıldız) + otel card grid
3. `hotel-detail.html` — Otel detayı: carousel, olanaklar, **oda tipleri ve müsaitlik tablosu**
4. `room-detail.html` — **Oda Detay:** resimler, özellikler, kapasite, fiyat, müsaitlik
   takvimi (tablo), "Rezervasyon yap"
5. `booking.html` — **Rezervasyon:** tarih, kişi sayısı (yetişkin/çocuk), oda, misafir
   bilgileri, fiyat özeti kartı
6. `dashboard.html` — **Kullanıcı Paneli:** profil kartı, yaklaşan rezervasyon,
   **rezervasyon geçmişi tablosu** (durum badge'leri: Tamamlandı / Yaklaşan / İptal)
7. `about.html` — Hakkımızda
8. `contact.html` — İletişim formu: isim, soyisim, mail, adres, telefon, öğrenim durumu (select)
9. `404.html`

## Teknik kurallar
- **Bootstrap 5 yerel dosya** (`web/css`, `web/js`), **Bootstrap Icons yerel**. CDN yok.
- **Resimler sadece `web/images/` içinden**, internet linki yok (hocanın kuralı).
  Gerekirse resimleri kendin üret (SVG çizimler) ya da açık lisanslı görselleri indirip
  klasöre koy. Her `img` için `alt` zorunlu.
- Kitap Bootstrap 4 anlatıyor, biz 5 kullanıyoruz (`data-bs-toggle`, `ms-/me-`,
  `jumbotron` yok vb.). Sunum notlarında farkı belirt.
- Tutarlı tasarım: ortak navbar ve footer, `css/style.css` içinde renk değişkenleri.
- Tüm sayfalar telefon / tablet / masaüstünde düzgün. HTML doğrulama hatası olmasın.
- Tüm linkler göreli. Dosya adları küçük harf.

## Yayın: Cloudflare Workers (static assets)
- Repo köküne `wrangler.jsonc`: name `otel-sitesi` (ya da repo adı), güncel
  `compatibility_date`, `assets.directory: "./web"`, `assets.not_found_handling: "404-page"`.
- Yasin Cloudflare'de repoyu kendisi bağlar (build command yok, deploy command
  `npx wrangler deploy`, root `/`).

## Hoca kodu VS Code'da açabilmeli
- Proje tamamen kendi içinde çalışmalı: internet, build, npm, kurulum yok.
  Repo indirilip VS Code'da açılınca `web/index.html` Live Server ile (ya da çift
  tıklayınca) aynen çalışmalı.
- Bütün HTML, CSS, Bootstrap ve ikon dosyaları repo içinde, okunur halde.
  Kendi kodumuz minify edilmez, düzgün girintili ve yorumlu olur.
- `.vscode/extensions.json` → Live Server (`ritwickdey.LiveServer`) önerisi.
- README'de "VS Code'da açma" bölümü: `git clone` ya da GitHub'dan "Download ZIP" →
  klasörü VS Code'da aç → `web/index.html` → "Open with Live Server".
- `docs/kitap.pdf` gibi büyük ve gereksiz dosyalar repoya girmez.

## Teslim paketi
- Profesyonel `README.md`: proje amacı, sayfalar, teknolojiler ve kitap konuları,
  klasör yapısı, nasıl açılır, ekran görüntüleri (`docs/screenshots/`), "Canlı site" bölümü.
- `docs/sunum-notlari.md`: her sayfa için 2–3 satır (hangi Bootstrap bileşeni ve CSS
  konusu, kitapta hangi sayfa). Sunumu buradan hazırlayacağız.
- Git: `git init`, `.gitignore`, anlamlı commit'ler, ardından
  `gh repo create <repo-adı> --public --source=. --push`.
