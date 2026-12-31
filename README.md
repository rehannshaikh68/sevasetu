# SevaSetu - Har kaam bharose ke saath

Verified local services marketplace for Surat. Customers see the rate before they book, check a provider's verification badges and reviews, book a slot, and pay by UPI or cash after the work.

**Live demo:** https://rehannshaikh68.github.io/sevasetu/

## What is in it

- **Categories on the home page**, each card showing the starting rate: Electrician, Plumbing, AC repair, Cleaning, Salon, Tutor, Carpenter, Painter, Appliance repair, Pest control, Packers & movers.
- **Rate card page** (`#/rates`): visiting charge and the standard rate for every common job, so the price is visible before anyone books.
- **Provider profiles** with ID / police / skill checks, reviews from completed jobs, and the standard rates for that trade.
- **Requests board**: post the job once, providers see it.
- **Bookings**: the customer books, the provider accepts, and the admin panel sees every booking at every step.
- **Payments**: the provider types their own UPI ID in the provider desk; the customer then gets a UPI QR built from that ID, or pays cash after the work. A provider with no UPI ID takes cash only. No UPI ID is hardcoded.
- **Login** offers only Customer and Provider. The admin account is not shown on the login page; sign in with it to open `#/admin`.
- **No demo data.** The site starts empty. Every account, provider, request and booking is created by whoever uses it.

## Stack

- Angular 18 (standalone components, signals, hash routing), TypeScript
- Express + MongoDB backend in `server/` for running it as a full-stack app
- `qrcode-generator` for the UPI QR

## Run it locally

```bash
npm install
npm start          # http://localhost:4200
```

The demo build keeps its data in the browser (localStorage), so it runs with no database.

## Build and publish

```bash
npm run build:pages    # static build, base href /sevasetu/
```

The published GitHub Pages copy loads `styles.css` as its own file and the app bundle from `app.b64`, because GitHub's web uploader renames uploaded files.

## Admin

`admin@sevasetu.demo` / `admin123` opens `#/admin`. Change it before showing the site to anyone.
