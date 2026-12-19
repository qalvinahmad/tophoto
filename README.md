<p align="center"><img src="assets/icon.png" width="110" alt="Tophoto icon"></p>

<h1 align="center">Tophoto — AI-Powered Photobooth</h1>

<p align="center">A Flutter photobooth app for events, parties and weddings. Capture single shots, photo strips or bursts, apply AI filters, run booth events with guest galleries, and print in one tap. The interface uses a bold neo-brutalist style.</p>

<p align="center"><img src="assets/promo.gif" width="720" alt="Tophoto promo"></p>

<p align="center"><b>Live demo:</b> <a href="https://tophoto-private.vercel.app">tophoto-private.vercel.app</a></p>

> This is a public showcase. The source code is kept in a private repository; see [Source code](#source-code).

## Highlights

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Features

- **Capture modes.** Single shot, a classic 4-shot strip, and burst, with a countdown timer, flash and camera switching.
- **50+ filter presets.** Black and white, sepia, bright, vintage, warm, cool and more.
- **AI effects** with Google ML Kit: face detection for beauty adjustments, and selfie segmentation for background removal and replacement.
- **Booth events.** Create events with custom branding, moderation and guest settings. Each event has its own gallery.
- **Guest sharing.** QR codes let guests download their photos, and photos can also be shared to other apps.
- **Printing.** Print strips and collages directly to physical printers.
- **Accounts.** Email sign-in and sign-up with phone verification, plus a guest mode that needs no account.
- **Offline-first.** Data is stored locally with Hive and synced to the cloud with Firebase (Auth, Firestore, Storage).
- **11 languages:** English, Indonesian, Arabic, Russian, Spanish, French, German, Portuguese, Chinese, Japanese and Hindi.

## Screenshots

<p>
<img src="assets/screenshots/01-intro.png" width="200" alt="Onboarding">
<img src="assets/screenshots/02-login.png" width="200" alt="Login">
<img src="assets/screenshots/03-home.png" width="200" alt="Home">
<img src="assets/screenshots/04-camera.png" width="200" alt="Camera">
</p>
<p>
<img src="assets/screenshots/05-events.png" width="200" alt="Events">
<img src="assets/screenshots/06-settings.png" width="200" alt="Settings">
<img src="assets/screenshots/07-printing.png" width="200" alt="Printing onboarding">
</p>

<sub>Screenshots come from the web build. The camera preview shows the browser's test feed.</sub>

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter (Dart): Android, iOS and web |
| State | Riverpod |
| Camera and AI | camera, google_mlkit_face_detection, google_mlkit_selfie_segmentation, image |
| Backend | Firebase Auth, Cloud Firestore, Firebase Storage, Analytics |
| Local storage | Hive |
| Sharing and print | qr_flutter, share_plus, printing |
| Payments | Razorpay |
| Hosting | Vercel (web build) |

## Source code

The code lives in a private repository. Access can be provided on request for hiring or review purposes.

<img src="assets/source/private-repo.png" width="720" alt="Private repository on GitHub">

## Author

**Alvin Ahmad** — [github.com/qalvinahmad](https://github.com/qalvinahmad)
