# Growth Audit — Flashka (paywall rebuild)

**Live:** https://plykhvar-glitch.github.io/flashka-paywall-rebuild/ · prototype only: [`?view=proto`](https://plykhvar-glitch.github.io/flashka-paywall-rebuild/?view=proto)

Flashka's Meta ads make three promises: an exam tomorrow, a pile of PDFs, a lecture to transcribe. Today every new student meets the same paywall sheet. This rebuild keeps Professor Ka, the two plans and the lavender button, and opens the sheet on the promise of the ad that brought each student in. Three phones, one per ad; the selects under each phone change the ad and the exam date.

| # | Idea | Expected effect |
| - | ---- | --------------- |
| 1 | Open the paywall on the promise of their ad | CR +15–20% |
| 2 | Show what Free leaves them before the exam | CR +10–20% · ARPU +3–8% |
| 3 | Put 4.8 stars and 2M+ students under the headline | CR +10–15% · ARPU +2–5% |
| 4 | Swap the gold coin for what they came to make | CR +5–10% · ARPU +2–5% |
| 5 | Make the button name Wizard and what it charges | CR +3–8% · ARPU +1–3% |

Impact ranges are Adapty’s expected effect from teardowns and A/B tests across subscription apps, not measured lift for Flashka.

**Grounding.** Prices ($59.99 a year, $9.99 a month, no trial), the 4.8 rating from 403 ratings and “2M+ students” are from the US App Store listing (December 2026). Plan limits, the Wizard mascot and the quote are from flashka.ai and flashka.ai/pricing. Today's paywall and screen order are from the screensdesign.com capture; ads are from the Meta Ad Library. Closing the paywall goes straight to home, with no second paywall.

Run locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
