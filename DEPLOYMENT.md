# 🚀 Deployment Guide — Cocktail Quest

## Step 1 — Host the app (pick one)

### Netlify Drop — easiest, free, done in 60 seconds
1. Go to **[netlify.com/drop](https://netlify.com/drop)**
2. Drag and drop `index.html` onto the page
3. Netlify gives you a URL like `https://jazzy-cocktail-a3f9b2.netlify.app`
4. That URL is permanent and works on any phone, anywhere

### GitHub Pages — free, good for version control
1. Push this repo to GitHub
2. Go to **Settings → Pages → Source: main branch, / (root)**
3. Your app is live at `https://yourusername.github.io/cocktail-quest`

---

## Step 2 — Get a clean URL (optional, ~$15/year)

The auto-generated Netlify URL works fine, but a clean URL like `cocktailquest.above319.com.au` looks better on print materials.

1. Buy the domain at [namecheap.com](https://namecheap.com) or [GoDaddy](https://godaddy.com)
2. In Netlify: **Site Settings → Domain Management → Add custom domain**
3. Follow Netlify's DNS instructions — takes ~20 minutes

---

## Step 3 — Generate the QR code

1. Go to **[qr-code-generator.com](https://qr-code-generator.com)** (free)
2. Paste your live URL
3. Download as PNG or SVG
4. Drop the QR code into the welcome letter PDF (replace the placeholder)

---

## Step 4 — Update the social handle in the app

Open `index.html` and search for `above319sydney` — update to your actual Instagram handle if different.

---

## Step 5 — Place QR codes in the hotel

Print the QR code and place it on:
- Welcome letter (already designed — PDF in this repo)
- Tent card on the bar at Level 14
- Key card sleeve
- Lift lobby on the way up to Level 14
- In-room compendium

---

## Guest experience from this point

```
Guest checks in
→ Finds QR code on welcome letter
→ Scans with phone camera
→ Plays Cocktail Quest (5–10 mins)
→ Earns reward based on score
→ Posts photo to Instagram tagging @above319sydney
→ Voucher code unlocks
→ Walks to Level 14 and redeems at the bar
```

---

## Updating the app

The entire app is in `index.html`. To make changes:
1. Edit `index.html` in any text editor
2. Re-upload to Netlify (drag and drop again — URL stays the same)
3. Changes are live instantly

---

## Bartender instructions

When a guest presents their voucher:
1. Ask to see the live social post (Instagram/TikTok/Facebook) tagged `@above319sydney`
2. Verify the redemption code on their screen
3. Apply the appropriate reward based on the voucher offer shown:
   - **50% Off Cocktail + Bar Snack** — apply 50% discount
   - **Free Bar Snack + 20% Off All Cocktails** — comp the snack, apply 20% to drinks
   - **Free Signature Cocktail + Free Bar Snack** — comp both
   - **2 Free Cocktails + Free Bar Snack** — comp all three (perfect score)

Each code is unique and single-use. Codes are valid tonight only.
