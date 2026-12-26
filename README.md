<img src="docs/cover.png" alt="Konaklio: a hotel by the sea at dusk. If the light is on, the room is free" width="100%">

# Konaklio

The front end of a small hotel booking platform on the Mediterranean coast of Türkiye: search hotels, see which rooms are free, book, and follow your bookings.

**Live site:** https://konaklio.yasinkocakdev.workers.dev · [Türkçe README](README.tr.md)

![Konaklio home page on desktop](docs/screenshots/index-masaustu.jpg)

**Status:** the front end is finished. It is a school project; the hotels, people and prices are fictional and the site is in Turkish.

## What you can see

| Page | What is on it |
|---|---|
| Home | Search by place, dates and guests; featured hotels and regions |
| Hotels | Filters (region, price, stars, availability) and hotel cards |
| Hotel detail | Photos, room types and a **night by night availability table** |
| Room detail | Features, price breakdown and an **availability calendar** |
| Booking | Dates, guests, room choice and a price summary |
| User panel | Upcoming booking, **booking history** and a cancel dialog |
| About, Contact, 404 | |

| Hotels | Availability |
|---|---|
| ![Hotel list](docs/screenshots/hotels-masaustu.jpg) | ![Availability table](docs/screenshots/musaitlik-tablosu.jpg) |

<p>
  <img src="docs/screenshots/index-mobil.jpg" width="200" alt="Home page on a phone">
  <img src="docs/screenshots/hotels-mobil.jpg" width="200" alt="Hotel list on a phone">
  <img src="docs/screenshots/mobil-filtre.jpg" width="200" alt="Filter panel on a phone">
  <img src="docs/screenshots/dashboard-mobil.jpg" width="200" alt="User panel on a phone">
</p>

## Good to know

- HTML5, CSS and Bootstrap 5.3. No JavaScript was written; only Bootstrap's own bundle is used.
- Fonts, icons and photos are local files. The site asks no other server for anything.
- Every page passes `npx html-validate --preset standard "web/*.html"` with 0 errors.
- Checked at phone, tablet and desktop widths: no sideways scrolling.

## Limits

Availability and booking history are sample data, and the forms don't save anything. That needs a server; the plan is ASP.NET Core MVC with EF Core.

## How to run

Open `web/index.html` in a browser. There is nothing to install.

## Credits

All photos are CC0 or Public Domain. The full list with sources is in the [Turkish README](README.tr.md#görsel-kaynakları). Bootstrap and Bootstrap Icons are MIT; the Fraunces and Manrope fonts are under the SIL Open Font License 1.1.
