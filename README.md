# 🍸 Cocktail Quest — Above 319 x Vibe Hotel Darling Harbour

> A gamified cocktail trivia Progressive Web App (PWA) built for hotel guests to learn about cocktails, earn rewards, and drive revenue to the rooftop bar.

---

## 🎯 What It Does

Cocktail Quest is a guest-facing web app that lives at the intersection of hospitality, gamification and earned media. Guests scan a QR code from their welcome letter, play a cocktail trivia quiz, and earn a reward redeemable at **Above 319** — the rooftop bar at Vibe Hotel Darling Harbour, Level 14.

Every guest earns something. The bar makes money on every tier except the perfect score — and perfect scores drive social media posts.

---

## 🏆 The Game Loop

```
Guest scans QR code on welcome letter
        ↓
Picks their favourite cocktail (personalisation)
        ↓
Learns about their featured Above 319 signature cocktail
        ↓
Plays 3 rounds of trivia (15 questions total)
        ↓
Earns a tiered reward based on score
        ↓
Posts to Instagram / TikTok / Facebook (social gate)
        ↓
Voucher code unlocked → redeems at the bar
```

---

## 💰 The Revenue Model

| Score | Reward | Economics |
|-------|--------|-----------|
| 0–49% | 50% off one cocktail + snack | Guest pays ~$19 — bar earns |
| 50–74% | Free bar snack + 20% off all cocktails tonight | Loss leader drives rounds |
| 75–99% | Free signature cocktail + free bar snack | Earned reward, drives loyalty |
| 100% | 2 free cocktails + free bar snack | Best marketing spend of the week |

**The social gate:** Every free item requires a tagged post to Instagram, TikTok or Facebook before the voucher code is revealed. Every redemption = one piece of organic content in front of the guest's followers.

---

## ✨ Features

- **Personalised experience** — guests pick their favourite cocktail at the start; the game tailors questions and recommendations around their taste
- **3 rounds of questions** — beginner-friendly, mixing classic cocktail knowledge with Above 319 signature menu trivia
- **Real Above 319 photography** — all 9 venue photos embedded directly in the app
- **Tiered reward system** — every score earns something; perfect score unlocks a legendary reward
- **Social post gate** — voucher code locked until guest confirms their post is live
- **Unlock ladder** — shows guests what a better score unlocks, encouraging replay
- **PWA (Progressive Web App)** — installable on iOS and Android home screens without the App Store
- **Offline capable** — service worker caches the app for offline play
- **Single file** — entire app, all images and all logic in one self-contained HTML file

---

## 🚀 How to Deploy

### Option 1 — Netlify Drop (recommended, 60 seconds)
1. Go to [netlify.com/drop](https://netlify.com/drop)
2. Drag and drop `index.html` onto the page
3. Get a live URL instantly — share as a QR code

### Option 2 — GitHub Pages
1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Your app will be live at `https://yourusername.github.io/cocktail-quest`

### Option 3 — Any static host
The app is a single HTML file with no dependencies or build step. Upload `index.html` to any web server and it works.

---

## 📱 PWA Installation

**Android (Chrome):**
After opening the URL, a banner appears after 3 seconds — tap "Add to Home Screen" for one-tap install.

**iPhone (Safari):**
Tap the Share button → "Add to Home Screen" — the app installs like a native app with no App Store required.

---

## 🏨 About the Venue

**Above 319** is the rooftop bar at Vibe Hotel Sydney Darling Harbour, located at Level 14, 319 Sussex Street. The cocktail menu celebrates native Australian ingredients — Davidson plums, finger limes, Lemon Myrtle and Rozella hibiscus — alongside classic techniques and local spirits.

**Vibe Hotel Sydney Darling Harbour** is part of the TFE Hotels group. eClub members enjoy exclusive rates and instant rewards when booking direct at [tfehotels.com](https://www.tfehotels.com).

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML, CSS, JavaScript |
| Fonts | Google Fonts (Cormorant Garamond, DM Sans) |
| Images | Base64 encoded inline PNG/JPG |
| PWA | Service Worker via Blob URL, Web App Manifest |
| Hosting | Any static host (Netlify recommended) |
| Build tool | None — zero dependencies |

---

## 📁 Repository Structure

```
cocktail-quest/
├── index.html          # The entire app — self-contained single file
├── README.md           # This file
├── DEPLOYMENT.md       # Step-by-step deployment guide
└── docs/
    ├── GAME_DESIGN.md  # Game mechanics and revenue model detail
    └── SCREENSHOTS.md  # App screenshots and flow description
```

---

## 🎨 Design Decisions

**Single file architecture** — By embedding all images as base64 and all logic inline, the app works with zero network requests after the initial load. This is intentional for hotel Wi-Fi environments where reliability matters.

**No framework** — Vanilla JS keeps the bundle tiny, loads fast, and means any developer can read and modify the code without toolchain knowledge.

**Dark premium aesthetic** — The gold-on-black colour palette mirrors the Above 319 brand identity and creates a premium feel appropriate for a hotel rooftop bar experience.

**Beginner-friendly questions** — Questions are written for curious guests, not bartenders. Every wrong answer teaches something genuinely interesting about the drink.

---

## 📄 Licence

Built for Vibe Hotel Sydney Darling Harbour / Above 319. All venue photography and branding belongs to TFE Hotels. Game concept and code by Gabriel Polias & Claude (Anthropic).

---

*Made with curiosity, caffeine, and cocktails. 🍸*
