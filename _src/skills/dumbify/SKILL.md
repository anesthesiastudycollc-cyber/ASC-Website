---
name: dumbify
description: Rewrite any text (caption, slide, script, explanation) at an 8th-grade reading level without losing clinical accuracy. Use when the user says /dumbify, 'make this simpler', 'plain English', or a draft reads dense or jargon-heavy.
---
# Dumbify

Rewrite the text so a tired student can read it in one pass on a phone.

## Steps
1. Find the one idea the reader must leave with. Put it first.
2. Sentences: 8-15 words, one idea each. Split anything longer.
3. Words: everyday words first. Keep the clinical term the reader must learn, then explain it once in plain words: "Bezold-Jarisch reflex (the heart slows and BP drops when it's underfilled)".
4. Swap passive voice for active. Cut hedges ("it is important to note that").
5. Turn lists of 3+ items into a short list.
6. Check accuracy: simpler must never become wrong. If simplifying would drop a safety caveat, keep the caveat.
7. Score it: estimate the Flesch-Kincaid grade (python `textstat` if installed, otherwise judge it). Target grade 8 or lower.

## Output
The rewrite, then one line: "Grade level: about X (was Y)." List any term you deliberately kept.

## Anesthesia Study Co. defaults
- Account @anesthesiastudyco, run by Andrea Regan, CAA (30+ years in clinical anesthesia, AA program faculty). Audience: AA/CAA and SRNA/CRNA students and new grads.
- If the asc-marketing-context skill is available, load it first. If a voice-dna profile exists, write in that voice.
- Clinically accurate and conservative. No drug doses unless the source material already states them. No patient identifiers. Clinical posts carry "Teaching reference — not a medical directive."
- Website first: every CTA sends people to www.anesthesiastudyco.com ("🔗 link in bio"), never Amazon or Etsy. Never give a launch date for the website or app.
- Instagram cap: at most 2 posts a day (10:00 AM and 6:00 PM ET).
