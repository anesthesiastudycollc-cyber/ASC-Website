# ASC TikTok autopilot

Account: @anesthesia.study.c (TikTok Business; Instagram is @anesthesiastudyco) · Metricool brand 6389044 · timezone America/New_York.
Goal: get the word out about ASC to anesthesia students (AA/CAA, SRNA/CRNA), trainees and early-career providers, and send every viewer to www.anesthesiastudyco.com (WEBSITE FIRST, Andrea Nov 26). Never Amazon or Etsy.
Clinical accuracy, book map and website rules: see PLAYBOOK.md (they apply here too).

## Weekly plan (2 posts/day, 14/week)
| Slot | What |
| --- | --- |
| 10:00 AM | Education: mostly Quick Case reels (`case`), a few pearl carousels (`carousel`, TikTok photo post). |
| 6:00 PM | 4 days a week: "What ASC offers" spotlight (`brand` reel or `carousel`), on different days. Other days: another Quick Case. |
- 10 education + 4 spotlights per week. Never two posts in one slot. POSTING CAP (Andrea, Nov 27): at most 2 TikTok posts per date, only at 10:00 and 18:00, counting every TikTok post whoever made it.
- Instagram topics older than 2 weeks may be re-cut for TikTok with a new hook (not a copy).
- Slots are 10:00 and 18:00 ET (getBestTimeToPostByNetwork, re-checked Dec 16: still the top two hours at least 5 h apart). Re-check about monthly; report a change to Andrea instead of moving posts.
- Website check Dec 16, use only what is for sale: mind maps $5, study guides $5 (153 listed), badge cards $2 (137 listed), Medication Study Cards $9.99 (68 cards), Clinical Logbook Vol 1 $9.99, BLS/ACLS. Quick Charts and board-review products were NOT found on the site.
- Spotlight rotation: who ASC is / mission · Student Success Planner + coloring study books · clinical logbooks + case trackers · Quick Charts + quick-reference OR tools · mind maps ($5 each) · board-review resources · the website itself. Show what's inside, who it's for and how it helps on a clinical day. App: "coming soon" only, never a date.

## Generator
`python3 -I _src/gen_tiktok.py tiktokN-am.json <work>/tiktok-am` (and the pm spec). Formats: `case` and `brand` reels (1080x1920, TikTok safe zones) and `carousel` (1080x1350 slides drawn by gen.py, same slide fields as weekN.json). Writes `<date>/reel.mp4 + cover.jpg` or `<date>/slideN.jpg`, and `contact.jpg`. Every reel frame and every slide prints www.anesthesiastudyco.com. The checker rejects Amazon/Etsy, launch dates, banned names, bad caption shape.

## Brand kit
- Faceless only: animated graphics, monitors and drawn product mockups. No people, faces, hands-on-camera or AI imagery.
- Never name the owner, a university, a professor or an exam (gen_tiktok.py refuses specs that do).
- Colors: navy background (#08122A to #102452) with grid + EKG motif, light blue #82CDF5, cyan #00BCD4, white cards, yellow #FFD600 highlights, red #F04848 alarms, monitor green #00E676.
- Font: Montserrat (ExtraBold headlines, Bold/SemiBold body) from _src/fonts.
- Logo: `_src/brand/logo.png` (cropped from carousel7/logo_llc.png, added Dec 16) is used in the reel header and outro and on every TikTok carousel slide. Replace the file to change it.
- Footer: www.anesthesiastudyco.com (yellow, every frame) over "© <year> Anesthesia Study Co. LLC" (+ "Teaching reference, not a medical directive." on cases).
- Sound: soft synthesized cues only (monitor beeps, countdown ticks, reveal chime). TikTok's API can't attach trending sounds.

## Layout and safe zone (1080 x 1920)
- Keep all content in x 64-936, y 230-1440. TikTok covers the top ~150 px (tabs), the right rail x > 940 (y 600-1500) and the bottom ~430 px (caption, sound).
- gen_tiktok.py shrinks text to fit and raises an error instead of clipping. If a render fails with "does not fit" or "too long", shorten that field.
- The contact sheet (`<outdir>/contact.jpg`) shades TikTok's UI zones in red. Check every frame: nothing important under red, no overlaps.

## Timelines and contact-sheet frames
- brand (16 s): hook + mockup 0-2.2 · kicker 2.2-4.0 · points 1/2/3 in at 4.0/6.6/9.2 · where-to-get-it 11.6-13.4 · outro 13.4-16. Frames 1.5, 2.9, 7.8, 10.5, 12.2, 14.5 s.
- case (22 s): monitor + scene 0-3.2 (live ECG, blinking alarms) · question + options 3.2-6.2 · 3-2-1 countdown 6.2-9.2 · reveal 9.2-12.2 · why 12.2-17.2 · pearl + CTA 17.2-22.2. Frames 2, 4.5, 8, 10.5, 14, 20 s.

## Spec fields
Specs are JSON lists: `_src/tiktokN-am.json` (10:00) and `_src/tiktokN-pm.json` (18:00), one post per date each. Example: `tiktok-sample.json` (its old Amazon caption line is out of date; use the line below).

brand:
- `date` · `format` "brand" · `slot` · `product` · `label` (default SPOTLIGHT) · `chip`
- `hook` ≤ ~12 words · `kicker` one sentence · `points_title` · `points` exactly 3, ≤ ~10 words each
- `mockup` {`type`: meet | logbook | mindmap | guide | cards | books | bls | web, `title`, `labels` [...]}
- `where` (always the website) · `outro` · `tagline` · `caption`

case:
- `date` · `format` "case" · `slot` · `topic` (for the log) · `series` optional chip
- `vitals` up to 4 {`label`, `value`, `alarm`} · `scene` ≤ ~25 words · `question` · `options` exactly 4, ≤ ~6 words · `correct` "A"-"D"
- `why` ≤ 40 words · `pearl` ≤ 14 words · `cta` · `caption`

carousel: `date` · `format` "carousel" · `slot` · `topic` · `slides` (cover / body with header+bullets/body/pearl / cta, as in weekN.json) · `caption`. TikTok photo post: title = caption hook, autoAddMusic true.

## Caption rules (checked by gen_tiktok.py)
1. First line: scroll-stopping hook, under 100 characters (also the photo-post title).
2. 1-3 short teaching lines.
3. CTA: comment your pick / save / follow.
4. Exactly: `📚 More at www.anesthesiastudyco.com 🔗 link in bio`
5. 4-6 hashtags from #anesthesia #anesthesiastudent #crna #srna #caa #anesthesiastudyco, swapping in topic tags.
No Amazon/Etsy, no launch dates, no university/professor/exam names, no patient identifiers.

## Publishing (Metricool)
blogId 6389044 · providers [{"network":"tiktok"}] · autoPublish true · draft false · 10:00 or 18:00 America/New_York.
tiktokData: privacyOption PUBLIC_TO_EVERYONE · disableComment/Duet/Stitch false · isAigc false · autoAddMusic true on photo posts · title = caption hook line on EVERY post, 90 characters or fewer (Metricool rejects TikTok posts with no title, videos included) · commercialContentOwnBrand true (spotlights) / false (education).
Media: https://cdn.jsdelivr.net/gh/anesthesiastudycollc-cyber/ASC-Website@<hash>/tiktok/<am|pm>/<date>/reel.mp4 (+ videoThumbnailUrl .../cover.jpg) or .../slideN.jpg.

## Performance log
| Week | Views | Avg watch | New follows | Shares | Notes |
| --- | --- | --- | --- | --- | --- |
| Nov 19-25 | 318 | n/a | +1 (4 total) | 0 | Account's first 2 videos (both Nov 25, brand intros): 205 + 113 views, 1 like. |
| Nov 26-Dec 1 | not logged | n/a | 38 total on Dec 1 | n/a | No autopilot entry for this week. |
| Dec 2-8 | 4,862 | not reported | +18 (56 total) | 0 | 18 posts, 104 likes. |
| Dec 9-15 | 5,032 | not reported | +28 (84 total) | 9 | 16 posts, 141 likes. Views are lifetime views of posts published that week. Best views: MAC 739, "80+ videos" 537, CADET 525. TEG video: 6 of 9 shares. Since Dec 2 education carousels average about 410 views, case reels about 210, spotlights about 190. Saves and watch time are not returned by Metricool. |
| Dec 16-22 | 3,370 (Dec 9-15 now 5,306) | not returned | +13 (97 total) | 2 | 15 posts, 57 likes, 0 comments. Best: Andrea's own phenylephrine video 645, NPO 2-4-6-8 carousel 442, Myth vs Fact 328, interscalene carousel 305, gift-guide 301. New Quick Case reels (Dec 21-22) only 110-144 views; spotlight carousels/reels ~130-140. Photo carousels still beat autopilot reels about 2:1, so week 3 leans carousel (5 carousels, 3 reels). |
| Dec 23-29 (posts Dec 22-28) | 2,605 (Dec 15-21 now 3,144) | not returned | +8 (103 total) | 1 | 16 posts, 30 likes, 1 comment. Best: preceptor 5-questions carousel 559, ABG 4-step carousel 283 in its first day (10 likes), Andrea's own alarm-humor post 210. Case reels 89-145, Semester Reset brand posts 95-130, spotlights 110-161. Education carousels keep winning about 2-3:1, so week 4 is 8 carousels, 3 case reels, 2 brand reels. |

## Topic log (no repeats within 8 weeks)
| Date | Slot | Format | Topic / angle |
| --- | --- | --- | --- |
| 2026-11-28 | 12:30 | case | Bezold-Jarisch: brady + hypotension in beach chair after interscalene |
| 2026-11-28 | 20:30 | brand | Spotlight: Meet ASC |
| 2026-11-29 | 12:30 | case | Peak 40 / plateau 18: resistance vs compliance |
| 2026-11-29 | 20:30 | case | PACU: sleepy, RR 6, SpO2 88% - airway and O2 first |
| 2026-11-30 | 12:30 | carousel | LAST: recognition to lipid emulsion (carousel) |
| 2026-11-30 | 20:30 | brand | Spotlight: Clinical logbooks and case trackers |
| 2026-12-01 | 12:30 | case | Quantitative TOF ratio 0.7 before extubation |
| 2026-12-01 | 20:30 | case | Auto-PEEP after bagging an asthmatic |
| 2026-12-02 | 12:30 | carousel | Venous air embolism: recognition and management (carousel) |
| 2026-12-02 | 20:30 | carousel | Spotlight: Quick Charts + quick-reference OR tools (carousel) |
| 2026-12-03 | 12:30 | case | TURP syndrome under spinal |
| 2026-12-03 | 20:30 | case | Bradycardia on laparoscopic insufflation |
| 2026-12-04 | 12:30 | carousel | 5 capnogram shapes (carousel) |
| 2026-12-04 | 20:30 | brand | Spotlight: Mind maps |
| 2026-11-27 | - | other | Myths: pulse ox vs ventilation, sugammadex, MAC, cuff size (not autopilot) |
| 2026-11-27 | - | other | CADET / oxyhemoglobin curve (not autopilot) |
| 2026-11-28 | - | other | 5 first-rotation mistakes (not autopilot) |
| 2026-11-30 | - | other | Ester vs amide (not autopilot) |
| 2026-12-01 | - | other | Phenylephrine vs ephedrine (not autopilot) |
| 2026-12-02 | - | other | Succinylcholine hyperkalemia (not autopilot) |
| 2026-12-02 | - | other | Impella (reel) (not autopilot) |
| 2026-12-03 | - | other | SOAP-ME (not autopilot) |
| 2026-12-04 | - | other | SIMV PCV-VG (video) (not autopilot) |
| 2026-12-05 | - | other | Capnogram phases and shapes (not autopilot) |
| 2026-12-06 | - | other | RSI in 6 steps (not autopilot) |
| 2026-12-06 | - | other | Opioid-sparing multimodal analgesia (video) (not autopilot) |
| 2026-12-08 | - | other | Four ways patients lose heat (not autopilot) |
| 2026-12-09 | - | other | Reasoning over memorizing doses (not autopilot) |
| 2026-12-09 | - | other | Propofol, etomidate, ketamine (not autopilot) |
| 2026-12-10 | - | other | Anesthesia machine high/low pressure (not autopilot) |
| 2026-12-11 | - | other | Spinal vs epidural (not autopilot) |
| 2026-12-12 | - | other | CADET right shift (not autopilot) |
| 2026-12-13 | - | other | Art line damping (not autopilot) |
| 2026-12-14 | - | other | When the pulse ox lies (not autopilot) |
| 2026-12-14 | - | other | What changes MAC (not autopilot) |
| 2026-12-14 | - | other | Viscoelastic testing / TEG (video) (not autopilot) |
| 2026-12-15 | - | other | Uterotonics and asthma (not autopilot) |
| 2026-12-16 | - | other | Interscalene and the phrenic nerve (not autopilot) |
| 2026-12-17 | - | other | Phenylephrine vs ephedrine (not autopilot) |
| 2026-12-18 | - | other | NPO 2-4-6-8 (not autopilot) |
| 2026-12-19 | - | other | Sudden ETCO2 drop, sitting craniotomy (not autopilot) |
| 2026-12-20 | 10:00 | carousel | Myth vs Fact: LR in kidney patients, renal-dose dopamine, normal BP while bleeding, Mallampati I (carousel) |
| 2026-12-20 | 18:00 | carousel | Spotlight: Badge cards ($2 quick-reference cards) (carousel) |
| 2026-12-21 | 10:00 | case | Anaphylaxis after the antibiotic: epinephrine first |
| 2026-12-21 | 18:00 | case | Tension pneumothorax after a subclavian line |
| 2026-12-22 | 10:00 | case | Neck hematoma after thyroidectomy: open the wound |
| 2026-12-22 | 18:00 | carousel | Spotlight: Board review loop with mind maps, study guides and med cards (carousel) |
| 2026-12-23 | 10:00 | carousel | 5 questions your preceptor asks before induction (carousel) |
| 2026-12-23 | 18:00 | case | Negative pressure pulmonary edema after laryngospasm |
| 2026-12-24 | 10:00 | case | High spinal in the OB suite |
| 2026-12-24 | 18:00 | brand | Spotlight: Clinical Logbook Vol 1 (case tally angle) |
| 2026-12-25 | 10:00 | carousel | 4 opioids compared: fentanyl, remifentanil, hydromorphone, morphine (carousel) |
| 2026-12-25 | 18:00 | carousel | Spotlight: The website, match the tool to the problem (carousel) |
| 2026-12-26 | 18:00 | case | Bone cement implantation syndrome during hip hemiarthroplasty |
| 2026-12-26 | 10:00 | brand | Semester Reset: mind maps, one topic one page (IG+TikTok) |
| 2026-12-27 | 10:00 | brand | Semester Reset: Pharmacology Coloring Book (IG+TikTok) |
| 2026-12-28 | 10:00 | brand | Semester Reset: $5 single-topic guides (IG+TikTok) |
| 2026-12-29 | 10:00 | brand | Semester Reset: Student Success Planner (IG+TikTok) |
| 2026-12-31 | 10:00 | brand | Semester Reset: 2027 study kit roundup (IG+TikTok) |
| 2027-01-01 | 10:00 | brand | Semester Reset: Vital Signs for the Mind diary (IG+TikTok) |
| 2027-01-02 | 10:00 | brand | Semester Reset: mind map bundles by system (IG+TikTok) |
| 2027-01-03 | 10:00 | brand | Semester Reset: beginner clinicals guide (IG+TikTok) |
| 2026-12-27 | 18:00 | case | Malignant hyperthermia: rising ETCO2 despite more ventilation |
| 2026-12-28 | 18:00 | carousel | Read an ABG in 4 steps (carousel) |
| 2026-12-29 | 18:00 | case | Oculocardiac reflex during strabismus surgery |
| 2026-12-30 | 10:00 | carousel | 4 inhaled agents compared: sevo, des, iso, nitrous (carousel) |
| 2026-12-30 | 18:00 | carousel | Spotlight: Who ASC is and what it makes (carousel) |
| 2026-12-31 | 18:00 | case | No CO2 waveform after intubation: esophageal until proven otherwise |
| 2027-01-01 | 18:00 | carousel | MS MAIDS: room setup before every case (carousel) |
| 2027-01-02 | 18:00 | carousel | Desaturation in the intubated patient: bag first, then DOPES (carousel) |
| 2027-01-03 | 18:00 | carousel | Myth vs Fact: cricoid pressure, awareness, shivering, propofol and pain (carousel) |
| 2027-01-04 | 10:00 | carousel | Peds vs adult airway: 5 differences (carousel) |
| 2027-01-04 | 18:00 | carousel | Spotlight: Clinical logbook, start counting cases on day one (carousel) |
| 2027-01-05 | 10:00 | case | Rising ETCO2 and crepitus during laparoscopy: subcutaneous CO2 |
| 2027-01-05 | 18:00 | carousel | PONV risk: the 4 Apfel factors (carousel) |
| 2027-01-06 | 10:00 | carousel | ASA physical status I-VI in one swipe (carousel) |
| 2027-01-06 | 18:00 | brand | Spotlight: Visual Anesthesia Medication Study Cards |
| 2027-01-07 | 10:00 | case | Post-dural puncture headache: positional headache after a spinal |
| 2027-01-07 | 18:00 | carousel | Tourniquet release: 4 changes to expect (carousel) |
| 2027-01-08 | 10:00 | carousel | Oxygen pipeline failure: what to do (carousel) |
| 2027-01-08 | 18:00 | brand | Spotlight: BLS and ACLS training |
| 2027-01-09 | 10:00 | carousel | Beach chair: why BP at the arm isn't BP at the brain (carousel) |
| 2027-01-09 | 18:00 | case | Agitated child in PACU after sevo: rule out hypoxia and pain first |
