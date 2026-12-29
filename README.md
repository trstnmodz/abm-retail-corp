# ABM SukiCard v6.0.0 Website (Vercel)

One site, four views (all in `index.html`):
- `/`               dark-only landing page with live 3D tilt & zero-shadow flip card preview
- `/#downloadapk`   Android APK download & iPhone Safari install (Add to Home Screen) guide
- `/#websukicard`   Web SukiCard PWA matching the Flutter/Dart v6.0.0 app (3D tilt + glare, zero-shadow flip, full-screen barcode boost, seasonal themes, music disc, ads, announcements)
- `/#admin`         owner admin dashboard (PIN required): Members, Announcements, Ads, Stats, Card style (with live 3D preview), App update

`api/sukicard.js` forwards requests to the Supabase Edge Function (`sukicard`). Set `SUKICARD_URL` or `SUPABASE_KEY` in Vercel environment variables only if they change.

Deploy: push to GitHub; Vercel redeploys automatically.
