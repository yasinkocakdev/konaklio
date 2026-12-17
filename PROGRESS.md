# Otel Sitesi: İlerleme

## Şu an
**⚡ TESLİM MODU — teslim bugün 15:00.** Site, README, sunum notları ve GitHub tamam.
Kalan: Cloudflare bağlantısı (Yasin) → canlı linki README'ye yaz → sunumu hazırla → prova.

| Saat | İş |
|---|---|
| 11:15–11:45 | Kurulum: klasörler, Bootstrap + Icons yerel, style.css, navbar, footer, resimler ✅ |
| 11:45–13:00 | 8 sayfa ✅ (erken bitti) |
| 13:00–13:20 | Telefon / tablet / masaüstü kontrolü, HTML doğrulama, ekran görüntüleri ✅ |
| 13:20–13:30 | README, sunum notları, GitHub'a push ✅ · Cloudflare yayını (Yasin) ⬜ |
| 13:30–14:30 | Tanıtım sunumu (`docs/sunum-notlari.md` hazır) ⬜ |
| 14:30–15:00 | Prova ⬜ |

## Yol haritası
- ✅ Kurulum (klasörler, Bootstrap 5.3.9, Bootstrap Icons 1.13.2, yerel fontlar, style.css, navbar, footer)
- ✅ index.html (hero + arama kutusu)
- ✅ hotels.html — Oteller (filtre paneli + 9 otel kartı)
- ✅ hotel-detail.html — carousel + gece gece müsaitlik tablosu
- ✅ room-detail.html — Oda Detay + Nisan 2027 müsaitlik takvimi
- ✅ booking.html — Rezervasyon formu + fiyat özeti
- ✅ dashboard.html — Kullanıcı Paneli + rezervasyon geçmişi + iptal modalı
- ✅ about.html
- ✅ contact.html (isim, soyisim, mail, adres, telefon, öğrenim durumu)
- ✅ 404.html
- ✅ Responsive kontrol (390 / 768 / 1440 px, yatay taşma yok) + HTML doğrulama (0 hata) + ekran görüntüleri
- ✅ README + docs/sunum-notlari.md + wrangler.jsonc + .vscode
- ✅ GitHub repo + push → https://github.com/yasinkocakdev/konaklio
- ⬜ Cloudflare yayını (Yasin yapar) → canlı link README'deki "Canlı site" bölümüne
- ⬜ Sunum

## Cloudflare'i bağlama (Yasin, 5 dk)
1. Cloudflare panel → Workers & Pages → Create → Import a repository → `konaklio`.
2. Build command: boş. Deploy command: `npx wrangler deploy`. Root directory: `/`.
3. Yayın bitince çıkan `https://konaklio.<hesap>.workers.dev` adresini README'de "Canlı site"
   satırına yaz, commit + push.

## Teslimden sonra
Bu site teslim modunda Claude tarafından yazıldı. Yasin'in öğrenme planı:
kitabın ilk 160 sayfası → bu sitenin kodunu satır satır okumak →
Shelfwise'ı ASP.NET Core MVC ile kendisi yazmak (6 aylık proje).

Kodu okurken başlangıç noktası: `web/css/style.css` (başındaki içindekiler listesi) ve
`web/index.html`. Her bölümün üstünde Türkçe yorum var.

## Notlar
Claude'un Yasin yokken verdiği kararlar:
- **Kitap:** Sunum notlarındaki sayfa numaraları `~/Downloads/WEB TABANLI UYGULAMA GELİŞTİRME 11`
  PDF'inin içindekiler kısmından alındı (s. 163 "Sıra Sizde" görevi de bu kitapta). PDF repoya konmadı.
- **Repo adı:** `konaklio` (public). Wrangler worker adı da `konaklio`.
- **Fotoğraflar:** Openverse'ten yalnızca CC0 / Public Domain Mark lisanslı fotoğraflar indirildi
  (atıf zorunlu değil, yine de README'de kaynak listesi var). Hepsi `web/images/` içinde.
  Bazıları Antalya'dan değil (tropik havuzlar), siteye "temsilî fotoğraf" notu düşüldü.
- **Fontlar:** Fraunces (başlık) + Manrope (metin), fontsource paketlerinden woff2 olarak `web/fonts/`'a kondu.
- **Panel kullanıcısı:** Kurgusal "Deniz Aydın" (senin adın yalnızca footer'da "Web Tasarım dersi
  projesi · Yasin Koçak" ve README'de geçiyor).
- **Tarihler:** Örnek rezervasyon 14–18 Nisan 2027 (Deluxe oda, 4 gece, toplam ₺31.816). Panelde
  "tatile 118 gün var" yazıyor: 17 Aralık 2026'ya göre hesaplandı, sabit metin.
- **Kitaptaki bileşenler:** kitap s. 155–161'deki alert, dropdown'lı menü (s. 158 Sıra Sizde) ve modal
  da gösterilsin diye navbar'a "Bölgeler" açılır menüsü, rezervasyona uyarı kutusu, panele iptal modalı eklendi.
- **404 sayfası:** Göreli linkler kullanıldığı için Cloudflare'de iç içe olmayan adreslerde
  (`/olmayan-sayfa`) sorunsuz; çok derin bir adreste (`/a/b/c`) CSS yüklenmeyebilir. Göreli link
  kuralı (CLAUDE.md) bu yüzden bozulmadı.
- **VS Code:** `.vscode/settings.json` Live Server kökünü `web/` yapıyor; `extensions.json` Live Server öneriyor.
- **Kontrol:** 9 sayfa × 3 genişlik (390 / 768 / 1440 px) ekran görüntüsüyle bakıldı, yatay taşma yok.
  Hamburger menü, açılır menü, carousel, accordion, modal ve telefondaki filtre paneli tıklanarak
  denendi, konsolda hata yok. Bütün linkler ve resim yolları kontrol edildi, kırık link yok.
- **Ortak navbar/footer:** Her sayfada aynı kod kopyalanmış durumda (JS olmadığı için mecburi).
  Menüde bir şey değişirse 9 dosyada da değiştirmek gerekir.
- **Doğrulama:** `html-validate` (standart kurallar) ile 9 sayfa 0 hata. W3C validator internet
  gerektirdiği için kullanılmadı; istersen https://validator.w3.org/ adresine dosya yükleyerek de bakabilirsin.
