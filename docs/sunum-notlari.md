# Konaklio: Tanıtım Sunumu Notları

Web Tasarım dersi · Yasin Koçak · Otel Rezervasyon Sistemi
Ders kitabı: *Web Tabanlı Uygulama Geliştirme 11* (MEB). Sayfa numaraları bu kitaba göredir.

Sunum yaklaşık 8–10 dakika. Her slayt için 2–3 cümle konuşmak yeterli. Ekran görüntüleri
`docs/screenshots/` klasöründe, slaytlara oradan eklenebilir.

---

## Slayt 1: Kapak
- **Konaklio:** Antalya kıyısındaki otelleri listeleyen küçük bir rezervasyon platformu.
- Tek bir otelin sitesi değil, Booking.com benzeri bir **platform**: 9 otel, 5 oda tipi, 7 ilçe.
- Görsel: `index-masaustu.jpg`

## Slayt 2: Görev ve kapsam
- Hocanın listesi: otel listeleme, tarih ve kişi sayısı seçimi, oda müsaitliği, rezervasyon geçmişi.
  Sayfalar: Oteller, Oda Detay, Rezervasyon, Kullanıcı Paneli.
- Kitap s. 163 "Sıra Sizde": en az 7 sayfalık, tüm çözünürlüklere uyumlu site + sunum.
  Biz **9 sayfa** yaptık.
- Kapsam: HTML5 + CSS3 + Bootstrap 5 (kitap s. 1–163). **JavaScript yazmadık.** Dinamik kısımlar
  (gerçek müsaitlik, kayıtlı geçmiş) **ASP.NET Core MVC + EF Core aşamasında eklenecek.**

## Slayt 3: Tasarım ilkeleri (kitap s. 25–40)
- **Renk düzeni (s. 30):** Akdeniz paleti: deniz yeşili (ana renk), kiremit turuncusu (butonlar), kum rengi zemin.
  Renkler `style.css` başında `:root` içinde değişken olarak tanımlı, tek yerden değişir.
- **Tipografi (s. 30, s. 140):** başlıklar için tırnaklı Fraunces, metin için Manrope. İkisi de yerel dosya, Türkçe harfler destekli.
- **Duyarlı tasarım (s. 38):** telefon, tablet ve masaüstünde ekran görüntüsüyle kontrol edildi.

---

## Sayfa sayfa

### 1. Ana Sayfa: `index.html`
- **Bootstrap:** navbar + hamburger menü ve açılır "Bölgeler" menüsü (s. 157–158), grid (s. 148), kartlar (s. 156), butonlar (s. 155).
- **CSS:** hero bölümünde arka plan resmi + **geçişli renk / gradient** (s. 138). Arama kutusu negatif margin ile hero'nun üstüne taşıyor (kutu modeli, s. 124).
- **Form:** konum (`select`), giriş/çıkış (`type="date"`), kişi (`type="number"`) (s. 92–99). "Otel ara" Oteller sayfasına gider.
- Görsel: `index-masaustu.jpg`, `index-mobil.jpg`, `acilir-menu.jpg`

### 2. Oteller: `hotels.html`
- **Bootstrap:** breadcrumb, grid ile 3–2–1 sütunlu kart ızgarası (s. 148), sayfalama, form sınıfları (s. 159).
  Telefonda filtre paneli soldan kayarak açılır (Bootstrap 5 `offcanvas-lg`).
- **HTML:** `fieldset` + `legend` ile gruplanmış checkbox, radio, range ve switch (s. 96).
- **CSS:** kart hover efekti `:hover` (sözde sınıf, s. 121) + `transform` + `transition`. Rozetler: Müsait / Son 2 oda / Dolu (badge, s. 156).
- Görsel: `hotels-masaustu.jpg`, `mobil-filtre.jpg`

### 3. Otel Detay: `hotel-detail.html`
- **Bootstrap:** carousel (slider, s. 160), accordion ile Sık Sorulanlar (açılır kapanır kutu, s. 157), progress bar ile puanlar.
- **Tablo (s. 66):** oda tipleri ve **gece gece müsaitlik tablosu**. `table-responsive` ile telefonda tablo yatay kayar, sayfa taşmaz.
- **Sayfa içi bağlantılar (s. 87):** Genel bakış / Olanaklar / Odalar / Yorumlar / Konum menüsü `#odalar` gibi id'lere gider.
- **CSS:** sağdaki fiyat kartı `position: sticky` ile kayarken yerinde kalır (pozisyon ayarları, s. 132).
- Görsel: `hotel-detail-masaustu.jpg`, `musaitlik-tablosu.jpg`

### 4. Oda Detay: `room-detail.html`
- **CSS Grid:** 1 büyük + 4 küçük fotoğraf ızgarası. Medya sorgusu ile telefonda 3 fotoğrafa iner (s. 143).
- **Müsaitlik takvimi:** HTML tablosu (s. 66). Her gün bir hücre, renkler CSS sınıflarıyla: `.free`, `.few`, `.full`, `.selected`.
- Özellikler listesi (s. 63), kapasite, fiyat dökümü kartı, "Rezervasyon yap" butonu.
- Görsel: `room-detail-masaustu.jpg`, `musaitlik-takvimi.jpg`

### 5. Rezervasyon: `booking.html`
- **Form (s. 91–101):** tarih, yetişkin / çocuk / oda sayısı (`number`, `min`, `max`), oda seçimi (radio), pansiyon (`select`), misafir bilgileri (`email`, `tel`, `autocomplete`), `textarea`, `required`.
- Dolu oda `disabled` ile seçilemez. Seçilen oda kartı `:checked + label` seçicisiyle çerçevelenir (s. 118–121).
- **Bootstrap:** uyarı kutusu / alert (s. 155), input-group, sağda yapışkan **fiyat özeti kartı**.
- Görsel: `booking-masaustu.jpg`, `booking-tablet.jpg`

### 6. Kullanıcı Paneli: `dashboard.html`
- **Bootstrap:** list-group menü, istatistik kartları, **modal** ("İptal et" onay penceresi, s. 161).
- **Rezervasyon geçmişi tablosu (s. 66):** durum rozetleri **Tamamlandı / Yaklaşan / İptal**. İptal edilen tutar `text-decoration: line-through`.
- Yaklaşan rezervasyon kartı, favoriler, profil formu (switch).
- Görsel: `dashboard-masaustu.jpg`, `rezervasyon-gecmisi.jpg`, `iptal-modal.jpg`

### 7. Hakkımızda: `about.html`
- HTML5 anlamsal etiketler: `header`, `main`, `section`, `footer` (s. 72–76). Ana sayfada kartlar `article`, yorumlar `figure` + `figcaption`.
- İki sütunlu grid (resim + metin), değer kartları, ekip kartları. `img-fluid` + `rounded-4`.
- En altta "Bu bir ders projesidir" kutusu: kurgusal veri ve ASP.NET aşaması açıklaması.

### 8. İletişim: `contact.html`
- **Hocanın istediği alanlar:** isim, soyisim, e-posta, adres, telefon, **öğrenim durumu (select)**. Ek olarak konu ve mesaj.
- `input-group` ile ikonlu alanlar, `type="reset"` ile Temizle butonu, e-posta / telefon bağlantıları (`mailto:`, `tel:`, s. 90).
- Harita, internetten çekmemek için CSS ile çizilmiş stilize bir kutu.

### 9. 404: `404.html`
- Bulunamayan adreslerde Cloudflare bu sayfayı gösterir (`wrangler.jsonc` → `"not_found_handling": "404-page"`).
- "404" yazısı `background-clip: text` ile iki renkli; dalgalar SVG ile kodla çizildi.

---

## Slayt: Responsive (duyarlı) tasarım (s. 142–145)
- Bootstrap grid sınıfları: `col-md-6 col-xl-4` → telefonda 1, tablette 2, masaüstünde 3 kart.
- Kendi medya sorgularımız (`style.css`, 19. bölüm): 992 px altında menü beyaz karta dönüşür, yapışkan kartlar normal akışa girer;
  576 px altında boşluklar ve yazılar küçülür, takvimde alt yazılar gizlenir.
- Görsel: `mobil-menu.jpg`, `index-mobil.jpg`, `hotels-mobil.jpg`

## Slayt: Kitap Bootstrap 4, biz Bootstrap 5
| Kitap (Bootstrap 4) | Proje (Bootstrap 5) |
|---|---|
| `data-toggle="collapse"` | `data-bs-toggle="collapse"` |
| `data-dismiss="modal"` | `data-bs-dismiss="modal"` |
| `ml-2`, `mr-2` | `ms-2`, `me-2` (start / end) |
| `.jumbotron` (s. 154) | Bootstrap 5'te yok → kendi `.hero` bölümümüz |
| `class="close"` | `class="btn-close"` |
| Font Awesome, internetten (s. 162) | Bootstrap Icons, yerel dosya |

## Slayt: Teknik kurallar
- Bootstrap, ikonlar, fontlar ve resimler **projenin içinde**. İnternet olmadan çalışır, CDN yok.
- Her resimde `alt` metni var. Bütün bağlantılar göreli (`hotels.html`, `images/...`).
- HTML doğrulama: 9 sayfada **0 hata** (`html-validate`, `standard` kuralları).
- VS Code: klasörü aç → `web/index.html` → *Open with Live Server*.
- Yayın: GitHub → Cloudflare Workers (statik dosyalar, `web/` klasörü).

## Slayt: Sonraki adım
- ASP.NET Core MVC + Entity Framework Core (kitap Öğrenme Birimi 6, s. 201'den sonrası):
  oteller, odalar ve rezervasyonlar veritabanına taşınacak; müsaitlik tarihlerden hesaplanacak,
  formlar gerçekten kayıt yapacak, kullanıcı girişi eklenecek.

## Olası sorular
- **"Filtreler neden çalışmıyor?"** JavaScript ve sunucu kapsam dışı. Form elemanları hazır, verinin işlenmesi ASP.NET aşamasında.
- **"Fotoğraflar gerçek otellere mi ait?"** Hayır. CC0 / kamu malı lisanslı temsilî fotoğraflar; kaynak listesi README'de.
- **"Neden Bootstrap 5?"** Güncel sürüm, jQuery gerektirmiyor. Farkları yukarıdaki tabloda.
