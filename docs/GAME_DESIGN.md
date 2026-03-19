# 🎮 Game Design — Cocktail Quest

## Concept

Cocktail Quest sits at the intersection of three things hotels care about:

1. **Revenue** — every guest who plays walks up to the bar
2. **Education** — guests learn about the menu before they order
3. **Earned media** — every redemption generates a tagged social post

The game is never punishing. Every score earns a reward. The question is only *how good* the reward is — which creates genuine motivation to play again and score better.

---

## Player Journey

### Screen 1 — Splash
Sets expectations. Shows the prize (free cocktail), the tier ladder, and a single call to action. No friction.

### Screen 2 — Favourite Picker
8 options: Margarita, Aperol Spritz, Mojito, Negroni, Espresso Martini, Sour, Wine/Bubbles, "I'm not sure yet."

This single choice does three things:
- Makes the player feel seen ("we built this for you")
- Personalises the reward recommendation on the final screen
- Creates a micro-commitment that increases completion rate

### Screen 3 — Cocktail Reveal (before each round)
The featured Above 319 cocktail is shown — photo, description, ingredients — before the questions begin. This is intentional product placement: guests study the drink before being asked about it, so they leave knowing its name, what's in it, and why it's interesting.

### Screens 4–6 — The Quiz (3 rounds × 5 questions)
**Round 1 — Curious (2 pts each):** Classic cocktail basics. What's in a Negroni. What defines a sour. Why a Spritz is different from wine. Everyone gets most of these right — which feels good and builds momentum.

**Round 2 — Sipper (3 pts each):** Technique and Above 319 knowledge. Shaking vs stirring. Why Ardbeg is smoky. What '319' refers to. Getting harder, but still approachable.

**Round 3 — Connoisseur (5 pts each):** Deep knowledge. Mezcal vs tequila. The gimlet's origin. What 'dry' means in a martini. Sydney history. This is where the perfect score separates itself.

### Screen 7 — Reward
The unlock ladder shows all four tiers — guests immediately see how close they were to the next reward. This drives replays the next night of their stay.

The social gate appears here. The voucher code is physically hidden until the guest confirms they've posted. This is not optional — it's the price of the free item.

### Screen 8 — Voucher
Unique code. Specific items listed. Valid tonight only. "Show to bartender."

---

## Question Design Principles

1. **Every question connects to a drink on the menu.** No abstract trivia. Every correct answer makes the player more likely to order the cocktail being discussed.

2. **Wrong answers teach something.** The fact shown after each answer is genuinely interesting — something worth knowing, not just "the correct answer is B." Players remember what they learned.

3. **Options are plausible.** Wrong answers aren't obviously wrong. This keeps questions engaging and prevents guessing.

4. **Difficulty is calibrated to the points.** Easy questions (2pts) are things most people know. Hard questions (5pts) require genuine cocktail knowledge or careful attention to the cocktail reveal screens.

---

## Revenue Model Detail

The key insight: the majority of guests will score 50–74%. They're curious but not knowledgeable. This tier gets a **free bar snack + 20% off all cocktails for the evening.**

A free bar snack costs ~$12–14. It brings a guest to the bar, gets them seated, and makes them feel rewarded. The 20% discount then applies to every drink they order — at $20–24 per cocktail at 20% off, the bar earns ~$16–19 per drink. If they order 3 drinks, the bar earns ~$55 on a ~$12 snack cost.

The 0–49% tier (50% off cocktail + snack) is for guests who didn't try hard. They still come to the bar. They pay roughly full price for a snack and half price for a cocktail. The bar earns on both.

The 75–99% tier gives away a cocktail (~$25) and a snack (~$12). But a guest who earned this will tell their partner, order more drinks, and come back the next night.

The 100% tier gives away ~$60–65 in product. But a perfect-score guest is already deeply engaged, will absolutely post about it, and represents the best marketing the bar will get all week.

---

## Personalisation System

8 favourite cocktail profiles, each mapped to:
- A featured Above 319 signature cocktail
- A personalised banner on the Round 1 cocktail reveal
- A personalised recommendation on the reward screen with specific copy explaining why that cocktail suits their taste

| Favourite | Above 319 Recommendation |
|-----------|--------------------------|
| Margarita | Ancho Marg |
| Aperol Spritz | Fresco Spritz |
| Mojito | What a Fig |
| Negroni | Velvet Americano |
| Espresso Martini | Smuggler's Stash |
| Sour | Crimson Plum Sour |
| Wine/Bubbles | Fresco Spritz |
| Not sure | Bloody Rozella |

---

## Social Gate Design

The social gate is the most important revenue mechanism in the app. Design considerations:

- **Three platforms:** Instagram, TikTok, Facebook. The caption is pre-populated with `@above319sydney` and hashtags `#Above319 #VibeHotelSydney #CocktailQuest #DarlingHarbour`
- **Honour system with verification:** Guests self-confirm they've posted. Bartenders are instructed to ask to see the live post before redeeming. This is stated in the small print on the gate screen.
- **The gate resets on replay:** If a guest plays again, they must post again to unlock a new code. This is intentional.
- **Urgency:** "Valid tonight only" creates urgency to both post and redeem immediately.
