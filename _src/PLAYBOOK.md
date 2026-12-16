# ASC Instagram autopilot playbook

Account: @anesthesiastudyco · Metricool brand id 6389044 · timezone America/New_York · post at 12:00 (noon). Instagram audience insights (Nov 15): followers most active 9 AM-9 PM, peak Tue/Fri/Sat 12-3 PM. Keep the 7 PM board-style series where it is so the two daily posts stay spaced.
Owner: Andrea Regan, CAA (30+ yrs clinical anesthesia, AA program faculty). Audience: AA/CAA, SRNA/CRNA students and new grads.

## Formats (see gen.py)
- Quick Case Reel (format "reel"): vitals monitor + scene, question with 4 options, 3-2-1 pause, answer + why, pearl + CTA. 20 s.
- Pearl carousel (format "carousel"): cover (tag, title, sub) → 4-5 body slides (header + big/bullets/body/pearl) → cta slide.
- Weekly mix: 4 Reels + 2 carousels, Mon-Sat; Sunday no feed post.

## Rules
- Clinically accurate, conservative, guideline-consistent. No drug doses beyond what the plan already states. No patient identifiers.
- Every caption: hook question, 2-3 lines of teaching, CTA (save/comment), then "📚 Go deeper with <book> at www.anesthesiastudyco.com 🔗 link in bio" then 7-10 hashtags ending #AnesthesiaStudyCo.
- WEBSITE FIRST (Andrea, Nov 26): www.anesthesiastudyco.com is where every post sends people. Every caption CTA and every final slide points to the website, not Amazon/Etsy. gen.py prints the URL on every slide and reel.
- Book map: airway/hemodynamics → Anesthesia & Critical Care: Quick Charts; trauma/capnography/hemorrhage → Trauma Anesthesia Pocket Guide; drugs → Visual Anesthesia Medication Study Cards or Anesthesia Coloring Book; first-year basics → Basic Fundamentals of Beginner Anesthesia or Anesthesiologist Assistant Get a Jump Start; study-life → Anesthesia Student Planner, Clinical Logbook Vol. 1/2.
- Website/app: say "coming soon" only. Never give a launch date; never link the old Netlify site. The app banner on the new site says "Launching 2027".
- Educator/OSCE/talking-head ideas need Andrea on camera: replace them with a Quick Case and list the idea in the weekly summary for her to film.
- Andrea approved (Nov 8): the 12:00 posts may share a date with her separate 7 PM board-style Reel series. Still never put two 12:00 posts on one date.
- isAiGenerated false (programmatic graphics, no AI imagery). autoPublish true.

## Writing skills (Andrea, Dec 2: use these on every autopilot run)
The skills are in _src/skills/<name>/SKILL.md. Read the ones listed here before writing, and follow them.
- Plan: ig-plan (pick topics from Metricool data).
- Hooks: viral-hooks. Draft 3+ hooks per post, score them, and use the best. For Reels, also pick from the 26 formulas in ig-reel.
- Writing: ig-reel for Reels, ig-carousel for carousels (including Myth vs Fact), ig-caption for every caption.
- Final pass on every caption and slide: dumbify (target grade 8 or lower, keep clinical terms that teach), then anti-ai-writing, then ig-human.
- Voice: if _src/voice-profile.md exists, write in that voice. If it doesn't, use the ig-human defaults. Don't create the profile without Andrea's own samples (see voice-dna).
- Never let a skill override the Rules above: clinical accuracy, website first, the posting cap and no launch dates always win.

## Remaining calendar (adjust using last week's Metricool data)
| Date | Format | Topic |
| --- | --- | --- |
| Tue Nov 3 | Carousel | Malignant hyperthermia: first five minutes |
| Wed Nov 4 | Quick Case | Post-op SpO2 88% in PACU, patient drowsy. First move? |
| Thu Nov 5 | Quick Case | Hypotension + bradycardia after beach-chair interscalene (Bezold-Jarisch) |
| Fri Nov 6 | Carousel | Our books on Amazon: what's inside each one |
| Sat Nov 7 | Quick Case | Patchy labor epidural, urgent C-section called |
| Mon Nov 9 | Quick Case | Spinal for C-section: BP 78/40, HR 54. Phenylephrine or ephedrine? |
| Tue Nov 10 | Carousel | LAST: recognition to lipid emulsion |
| Wed Nov 11 | Quick Case | Peak pressure 40, plateau 18. Where is the problem? |
| Thu Nov 12 | Quick Case | Strong hand grip, 5-second head lift. Extubate? (quantitative TOF) |
| Fri Nov 13 | Carousel | Driving pressure and auto-PEEP |
| Sat Nov 14 | Quick Case | Hypotension + wheeze 3 min after the antibiotic (anaphylaxis) |
| Mon Nov 16 | Quick Case | Apneic, SpO2 holding 99%. What is rising? (moved up; HCM dropped, overlaps 7 PM LVOT Reel) |
| Tue Nov 17 | Carousel | Acute RV failure and massive PE |
| Wed Nov 18 | Quick Case | Rising ETCO2 despite more minute ventilation (MH vs other) |
| Thu Nov 19 | Quick Case | Sudden hypotension after tourniquet release |
| Fri Nov 20 | Carousel | CICO: when to move to front-of-neck access (moved up; product posts get low reach) |
| Sat Nov 21 | Quick Case | Preeclampsia, platelets 82k and falling. Epidural now? |
| Mon Nov 23+ | Carousel option | Anesthesia Student Planner: a week inside (deferred) |
| Wed Nov 25 | Quick Case | 82-year-old, burst suppression on EEG. Next move? |
| Thu Dec 17 | Quick Case | Pericardial tamponade: fast, full and tight (10:00) |
| Fri Dec 18 | Myth vs Fact carousel | ETCO2 vs PaCO2, atropine vs glyco, LA in infected tissue, rereading vs active recall (10:00) |
| Sat Dec 19 | Quick Case | Airway fire during tonsillectomy (built, but not in the Metricool queue on Dec 6; media in 2026-12-19/) |
| Sat Dec 19 | Quick Case | Pressure control: tidal volume drops 480 to 240 (10:00, folder 2026-12-19-vent) |
| Mon Dec 21 | Quick Case | TACO vs TRALI during transfusion (10:00) |
| Tue Dec 22 | Myth vs Fact carousel | Egg allergy/propofol, central line vs PIV flow, etomidate adrenal, all-nighters (10:00) |
| Wed Dec 23 | Quick Case | Right mainstem intubation (10:00) |
| Thu Dec 24 | Quick Case | Refractory hypotension on ACEi/ARB: vasopressin (10:00) |
| Fri Dec 25 | Carousel | Volume control vs pressure control vs hybrid modes (10:00) |
After Nov 25: keep the same mix; pick topics from the strongest-performing themes and the ASC book list.

## Myth vs Fact log (never repeat a myth within 8 weeks)
gen.py supports slide kind "myth" (myth, fact, optional header/pearl).
- Nov 27: pulse ox = ventilation; sugammadex reverses any blocker; higher MAC = stronger agent; any BP cuff size works. (Also avoid SpO2-100% myths until mid-Feb: Dec 14 "when the pulse ox lies" carousel.)
- Dec 18: normal ETCO2 = normal PaCO2; atropine and glycopyrrolate interchangeable; more local anesthetic in infected tissue; rereading/highlighting is best study method.
- Dec 22: egg allergy means no propofol; central line is always fastest for volume; etomidate has no downside; all-nighters help memory.
- Dec 20 (TikTok): no LR in kidney patients; low-dose dopamine protects kidneys; normal BP means minor bleeding; Mallampati I means easy airway.
