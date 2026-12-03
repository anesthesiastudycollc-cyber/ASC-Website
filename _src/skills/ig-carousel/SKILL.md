---
name: ig-carousel
description: Plan and write Instagram carousels slide by slide (cover, teaching slides, CTA), including Myth vs Fact, pearls, step lists and comparisons. Use for /ig-carousel or 'make a carousel'.
---
# IG Carousel

## Formats
- **Pearl**: cover → 4-5 teaching slides → CTA.
- **Myth vs Fact**: "Which of these did you believe?" cover → 3-5 myth/fact slides → CTA "Which one did you believe? Comment below". Check the Myth vs Fact log so no myth repeats within 8 weeks.
- **Step by step**, **Head to head**, **Mistakes + fixes**, **Checklist**.

## Slide rules
- The cover title is ≤ 8 words and makes a promise or opens a question. Add a swipe cue.
- One idea per slide. ≤ 35 words. Big text that's readable on a phone.
- Slide 2 must pay off fast, or people swipe away.
- The last slide is a CTA pointing to www.anesthesiastudyco.com, plus save/share.
- Slides are 1080x1350. If the media repo's gen.py is available, output its spec JSON (kinds: cover, body with header/big/bullets/body/pearl, myth, cta).

## Output
Slide-by-slide text (or gen.py JSON), alt text per slide, and a caption via ig-caption.

## Anesthesia Study Co. defaults
- Account @anesthesiastudyco, run by Andrea Regan, CAA (30+ years in clinical anesthesia, AA program faculty). Audience: AA/CAA and SRNA/CRNA students and new grads.
- If the asc-marketing-context skill is available, load it first. If a voice-dna profile exists, write in that voice.
- Clinically accurate and conservative. No drug doses unless the source material already states them. No patient identifiers. Clinical posts carry "Teaching reference — not a medical directive."
- Website first: every CTA sends people to www.anesthesiastudyco.com ("🔗 link in bio"), never Amazon or Etsy. Never give a launch date for the website or app.
- Instagram cap: at most 2 posts a day (10:00 AM and 6:00 PM ET).
