# Konaklio · Otel Rezervasyon Sistemi

[English](README.md)

Antalya kıyısındaki (Side, Kaş, Kemer, Alanya, Manavgat, Kaleiçi) kurgusal otelleri listeleyen,
**küçük ölçekli bir otel rezervasyon platformu**nun ön yüzü. Kullanıcı otelleri filtreler,
tarih ve kişi sayısı seçer, oda müsaitliğini görür, rezervasyon formunu doldurur ve
kullanıcı panelinde rezervasyon geçmişini takip eder.

> **Web Tasarım dersi teslim projesi**: Yasin Koçak
> Görev: *Otel Rezervasyon Sistemi* (otel listeleme, tarih ve kişi seçimi, oda müsaitliği,
> rezervasyon geçmişi) + ders kitabı s. 163 "Sıra Sizde" (en az 7 sayfa, tüm çözünürlüklere
> uyumlu site + tanıtım sunumu).

![Ana sayfa, masaüstü](docs/screenshots/index-masaustu.jpg)

## Canlı site

- **GitHub:** https://github.com/yasinkocakdev/konaklio
- **Cloudflare Workers:** https://konaklio.yasinkocakdev.workers.dev

## Sayfalar

| # | Sayfa | Dosya | İçerik |
|---|---|---|---|
| 1 | Ana Sayfa | `web/index.html` | Hero, arama kutusu (konum, giriş/çıkış tarihi, kişi), öne çıkan oteller, bölgeler, nasıl çalışır, yorumlar |
| 2 | **Oteller** | `web/hotels.html` | Filtre paneli (bölge, fiyat, yıldız, müsaitlik, pansiyon), 9 otel kartı, sıralama, sayfalama |
| 3 | Otel Detay | `web/hotel-detail.html` | Carousel, olanaklar, **oda tipleri ve gece gece müsaitlik tablosu**, yorumlar, konum, SSS |
| 4 | **Oda Detay** | `web/room-detail.html` | Fotoğraf ızgarası, özellikler ve kapasite, fiyat dökümü, **Nisan 2027 müsaitlik takvimi** |
| 5 | **Rezervasyon** | `web/booking.html` | Tarih, yetişkin/çocuk sayısı, oda seçimi, misafir bilgileri, ödeme, **fiyat özeti kartı** |
| 6 | **Kullanıcı Paneli** | `web/dashboard.html` | Profil kartı, istatistikler, yaklaşan rezervasyon, **rezervasyon geçmişi tablosu** (Tamamlandı / Yaklaşan / İptal), iptal modalı |
| 7 | Hakkımızda | `web/about.html` | Hikâye, değerler, ekip |
| 8 | İletişim | `web/contact.html` | Form: isim, soyisim, e-posta, adres, telefon, öğrenim durumu (select), konu, mesaj |
| 9 | 404 | `web/404.html` | Bulunamayan sayfalar için özel hata sayfası |

### Hocanın istediği özellikler nerede?

| İstenen | Nerede |
|---|---|
| Otel listeleme | `hotels.html` (filtre + kart ızgarası), ana sayfadaki öne çıkanlar |
| Tarih ve kişi sayısı seçimi | Ana sayfa arama kutusu, Oteller üst çubuğu, Otel detay yan kartı, Rezervasyon formu (`type="date"`, `type="number"`) |
| Oda müsaitliği | Otel detayda gece gece müsaitlik tablosu, Oda detayda aylık takvim, kartlarda "Müsait / Son 2 oda / Dolu" rozetleri |
| Rezervasyon geçmişi | Kullanıcı panelinde durum rozetli geçmiş tablosu |

> **Not: dinamik kısımlar.** Bu aşamada kapsam yalnızca HTML5, CSS3 ve Bootstrap 5'tir (JavaScript yok).
> Bu yüzden müsaitlik ve rezervasyon geçmişi **statik örnek veriyle** gösterilir, formlar gerçek form
> elemanlarıyla yapılmıştır ama veri kaydetmez. **Dinamik kısımlar (gerçek müsaitlik, kayıtlı geçmiş)
> ASP.NET Core MVC + EF Core aşamasında eklenecek.**

## Kullanılan teknolojiler ve kitap konuları

Ders kitabı: *Web Tabanlı Uygulama Geliştirme 11* (MEB), s. 1–163.

| Konu | Kitap | Projede |
|---|---|---|
| Web tasarım ilkeleri, tipografi, renk düzeni, duyarlı tasarım | s. 25–40 | Ortak renk paleti, iki yazı tipi, her ekranda düzgün yerleşim |
| HTML5 belge yapısı, `meta`, `link`, `script`, yorumlar | s. 42–54 | Tüm sayfalar; `viewport` meta etiketi, Türkçe yorumlar |
| Anlamsal etiketler (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`) | s. 54, 72–76 | Tüm sayfalar |
| Başlıklar, paragraf, listeler | s. 55–65 | Tüm sayfalar |
| Tablolar | s. 66–69 | Müsaitlik tablosu, takvim, rezervasyon geçmişi |
| `img` ve `alt` | s. 77–79 | Resimlerde açıklayıcı `alt`; panel tablosundaki süs amaçlı küçük resimlerde boş `alt` |
| Bağlantılar: sayfa içi, sayfalar arası, e-posta | s. 85–90 | Otel detaydaki bölüm menüsü (`#odalar`), `mailto:`, `tel:` |
| Form elemanları (`input`, `select`, `textarea`, `fieldset`, `legend`, date/number/email/tel) | s. 91–101 | Arama, filtre, rezervasyon, iletişim, profil formları |
| Haricî CSS, seçiciler, sözde sınıf/eleman | s. 104–123 | `css/style.css`; `:hover`, `:focus-within`, `::before`, `::after` |
| Kutu modeli, konumlandırma | s. 124–136 | Kartlar, `position: sticky` yan kartlar, resim üstü etiketler |
| Renk, geçişli renk (gradient), tipografi | s. 137–141 | `:root` renk değişkenleri, hero ve CTA degradeleri |
| Medya sorguları | s. 142–145 | `style.css` 19. bölüm: 992 / 768 / 576 px |
| Bootstrap: container, grid, tablo, buton, badge, kart, collapse, navbar, form, carousel, modal | s. 146–162 | Tüm sayfalar |
| İkonlar | s. 162–163 | Bootstrap Icons (yerel dosya) |

**Teknik ayrıntılar**

- **Bootstrap 5.3.9** ve **Bootstrap Icons 1.13.2**, yerel dosya olarak `web/css` ve `web/js` içinde. CDN yok.
- **Fontlar yerel:** Fraunces (başlıklar) ve Manrope (metin), `web/fonts` içinde, Türkçe karakter desteğiyle.
- **Resimler yalnızca `web/images` içinden**; internetten bağlantı yok.
- JavaScript yazılmadı. Yalnızca Bootstrap'in kendi `bootstrap.bundle.min.js` dosyası (hamburger menü,
  açılır menü, carousel, accordion, modal, telefonda filtre paneli) kullanıldı.
- Bütün sayfalar HTML standardı kurallarıyla doğrulandı: `npx html-validate --preset standard "web/*.html"`, **0 hata**.
- Telefon (390 px), tablet (768 px) ve masaüstü (1440 px) genişliklerinde ekran görüntüsüyle kontrol edildi,
  yatay taşma yok.

### Kitap Bootstrap 4, proje Bootstrap 5

| Bootstrap 4 (kitap) | Bootstrap 5 (bu proje) |
|---|---|
| `data-toggle`, `data-target`, `data-dismiss` | `data-bs-toggle`, `data-bs-target`, `data-bs-dismiss` |
| `ml-*`, `mr-*`, `pl-*`, `pr-*` | `ms-*`, `me-*`, `ps-*`, `pe-*` (start / end) |
| `.jumbotron` | Kaldırıldı. Yerine kendi `.hero` bölümümüz var |
| `.close` | `.btn-close` |
| Font Awesome (CDN) | Bootstrap Icons (yerel dosya) |
| jQuery gerekli | jQuery yok |

## Klasör yapısı

```
konaklio/
├── web/                     ← yayınlanan site (Cloudflare bu klasörü sunar)
│   ├── index.html           Ana sayfa
│   ├── hotels.html          Oteller
│   ├── hotel-detail.html    Otel detay
│   ├── room-detail.html     Oda detay
│   ├── booking.html         Rezervasyon
│   ├── dashboard.html       Kullanıcı paneli
│   ├── about.html           Hakkımızda
│   ├── contact.html         İletişim
│   ├── 404.html             Hata sayfası
│   ├── css/
│   │   ├── bootstrap.min.css
│   │   ├── bootstrap-icons.min.css
│   │   └── style.css        ← kendi stilimiz (yorumlu)
│   ├── js/bootstrap.bundle.min.js
│   ├── fonts/               Fraunces, Manrope, Bootstrap Icons
│   └── images/              Fotoğraflar + SVG logo
├── docs/
│   ├── screenshots/         Ekran görüntüleri
│   └── sunum-notlari.md     Tanıtım sunumu notları
├── .vscode/                 Live Server önerisi
├── wrangler.jsonc           Cloudflare Workers ayarı
└── README.md
```

## VS Code'da açma

İnternet, kurulum, `npm` ya da derleme gerekmez.

1. Projeyi indirin: `git clone https://github.com/yasinkocakdev/konaklio.git`
   ya da GitHub'da **Code → Download ZIP**, sonra ZIP'i açın.
2. VS Code'da **File → Open Folder** ile klasörü açın.
3. VS Code sağ altta **Live Server** eklentisini önerir, kurun (`ritwickdey.LiveServer`).
4. `web/index.html` dosyasına sağ tıklayın → **Open with Live Server**.

Live Server olmadan da çalışır: `web/index.html` dosyasına çift tıklamak yeterli.

## Yayın (Cloudflare Workers)

`wrangler.jsonc` siteyi `web/` klasöründen statik olarak sunar; bulunamayan adreslerde `404.html` gösterilir.
Cloudflare panelinde repo bağlanır: build komutu yok, deploy komutu `npx wrangler deploy`, kök dizin `/`.

## Ekran görüntüleri

| Oteller | Otel detay |
|---|---|
| ![Oteller](docs/screenshots/hotels-masaustu.jpg) | ![Otel detay](docs/screenshots/hotel-detail-masaustu.jpg) |
| **Oda detay** | **Rezervasyon** |
| ![Oda detay](docs/screenshots/room-detail-masaustu.jpg) | ![Rezervasyon](docs/screenshots/booking-masaustu.jpg) |
| **Kullanıcı paneli** | **Hakkımızda** |
| ![Kullanıcı paneli](docs/screenshots/dashboard-masaustu.jpg) | ![Hakkımızda](docs/screenshots/about-masaustu.jpg) |
| **İletişim** | **404** |
| ![İletişim](docs/screenshots/contact-masaustu.jpg) | ![404](docs/screenshots/404-masaustu.jpg) |

**Müsaitlik ve geçmiş**

![Müsaitlik tablosu](docs/screenshots/musaitlik-tablosu.jpg)
![Müsaitlik takvimi](docs/screenshots/musaitlik-takvimi.jpg)
![Rezervasyon geçmişi](docs/screenshots/rezervasyon-gecmisi.jpg)

**Telefon ve tablet**

| Ana sayfa | Oteller | Menü | Filtre paneli | Panel |
|---|---|---|---|---|
| ![](docs/screenshots/index-mobil.jpg) | ![](docs/screenshots/hotels-mobil.jpg) | ![](docs/screenshots/mobil-menu.jpg) | ![](docs/screenshots/mobil-filtre.jpg) | ![](docs/screenshots/dashboard-mobil.jpg) |

## Görsel kaynakları

Bütün fotoğraflar [Openverse](https://openverse.org) ya da [Wikimedia Commons](https://commons.wikimedia.org) üzerinden bulunmuş, **CC0** ya da **Public Domain Mark**
lisanslı (atıf zorunlu değil, yine de kaynak gösterilmiştir). Otel adları, kişiler, fiyatlar ve
yorumlar kurgusaldır; fotoğraflar temsilîdir. Logo ve 404 çizimi SVG olarak elle çizildi.

<details>
<summary>Fotoğraf listesi</summary>

| Dosya | Kaynak | Fotoğrafçı | Lisans |
|---|---|---|---|
| `hero-havuz.jpg` | [rawpixel](https://www.rawpixel.com/image/6031481/photo-image-public-domain-tropical-beach) | — | CC0 |
| `paylasim.jpg` (`hero-havuz.jpg` kırpımı) | [rawpixel](https://www.rawpixel.com/image/6031481/photo-image-public-domain-tropical-beach) | — | CC0 |
| `otel-lavanta-koyu.jpg` | [flickr](https://www.flickr.com/photos/132371669@N04/18417041079) | Ministry of East African Affairs, Commerce & Tourism | Public Domain Mark |
| `paylasim-lavanta.jpg` (`otel-lavanta-koyu.jpg` kırpımı) | [flickr](https://www.flickr.com/photos/132371669@N04/18417041079) | Ministry of East African Affairs, Commerce & Tourism | Public Domain Mark |
| `otel-mavi-liman.jpg` | [flickr](https://www.flickr.com/photos/92947007@N03/49216715618) | Luc Coekaerts from Tessenderlo | CC0 |
| `otel-zeytin-bahcesi.jpg` | [flickr](https://www.flickr.com/photos/127378006@N08/17054506125) | hueriversideresort | CC0 |
| `otel-kumsal.jpg` | [stocksnap](https://stocksnap.io/photo/beach-greece-WJD2JVGVRD) | Andrzej | CC0 |
| `otel-beyaz-kule.jpg` | [flickr](https://www.flickr.com/photos/132740829@N02/20914639722) | makeitkenya | Public Domain Mark |
| `otel-narenciye.jpg` | [flickr](https://www.flickr.com/photos/132740829@N02/20301115424) | makeitkenya | Public Domain Mark |
| `otel-kaleici-konak.jpg` | [flickr](https://www.flickr.com/photos/98552965@N05/21064840859) | josbert.lonnee | Public Domain Mark |
| `otel-camlik-bungalov.jpg` | [flickr](https://www.flickr.com/photos/127378006@N08/17053693841) | hueriversideresort | CC0 |
| `detay-havuz-1.jpg` | [flickr](https://www.flickr.com/photos/127378006@N08/16847098157) | hueriversideresort | CC0 |
| `detay-havuz-2.jpg` | [flickr](https://www.flickr.com/photos/127378006@N08/16868294079) | hueriversideresort | CC0 |
| `detay-bahce.jpg` | [flickr](https://www.flickr.com/photos/88123769@N02/14723942459) | Bernard Spragg | CC0 |
| `deniz-teras.jpg` | [stocksnap](https://stocksnap.io/photo/patio-chairs-2941B634A6) | Skitter Photo | CC0 |
| `kas-sokak.jpg` | [flickr](https://www.flickr.com/photos/92947007@N03/49217200586) | Luc Coekaerts from Tessenderlo | CC0 |
| `kas-koy.jpg` | [flickr](https://www.flickr.com/photos/92947007@N03/49217200481) | Luc Coekaerts from Tessenderlo | CC0 |
| `sahil.jpg` | [stocksnap](https://stocksnap.io/photo/beach-sand-ES9MSURD76) | Alexandre Perotto | CC0 |
| `oda-deluxe.jpg` | [wikimedia](https://commons.wikimedia.org/wiki/File:Bed_in_hotel_room_2.jpg) | Kurt Kaiser | CC0 |
| `oda-teras.jpg` | [wikimedia](https://commons.wikimedia.org/wiki/File:Chadwick_Arboretum_(31124068706).jpg) | dankeck | CC0 |
| `oda-standart.jpg` | [stocksnap](https://stocksnap.io/photo/modern-room-ORRHZ1VULX) | World Travel Adventures | CC0 |
| `oda-banyo.jpg` | [wikimedia](https://commons.wikimedia.org/wiki/File:Phoenix_bathroom_Residence_Inn_Marriott_hotel_with_towels_and_shower.JPG) | Tomwsulcer | CC0 |
| `oda-aile.jpg` | [flickr](https://www.flickr.com/photos/137050026@N05/22558458118) | wegodi | Public Domain Mark |
| `oda-suit.jpg` | [wikimedia](https://commons.wikimedia.org/wiki/File:MC_%E6%BE%B3%E9%96%80_Macau_Cotai_%E4%B8%8A%E8%92%B2%E4%BA%AC_Grand_Lisboa_Palace_%E9%85%92%E5%BA%97_hotel_room_bed_n_pillows_November_2024_R12S_08.jpg) | JohnLEE Brothers | CC0 |
| `oda-klasik.jpg` | [flickr](https://www.flickr.com/photos/80223459@N05/17157015782) | YellowstoneNPS | Public Domain Mark |

</details>

## Lisanslar

- Bootstrap ve Bootstrap Icons: MIT
- Fraunces ve Manrope fontları: SIL Open Font License 1.1
