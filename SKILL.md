# Hands & Text in AI Video Generation Skill

**Author: Haitham Hashim Abdulrhman (هيثم هاشم عبد الرحمن)**

## Purpose
Prevent the two defects viewers spot fastest — deformed hands and fake readable text — by designing shots the model can actually render, and repair what still slips through in the edit instead of paying for endless regenerations.

## Core truth
Hands and lettering are where video models guess hardest: fingers are small, overlapping, and constantly changing shape, and the model draws the *look* of writing without knowing the language. You cannot prompt your way to perfect fingers in a close-up or correct Arabic on a sign. You win by shot design first, prompt locks second, and post-production for anything that must be read.

## 1. Classify the shot before generating
Rate every planned shot for hand risk and text risk before spending credits:
1. **Hand risk — low**: hands in pockets, behind the back, at the sides in a wide shot, or out of frame.
2. **Hand risk — medium**: one hand visible, simple grip on a large object, slow movement, medium distance.
3. **Hand risk — high**: close-up hands, two hands interacting, hands touching another character, counting, typing, writing, threading, or holding small objects.
4. **Text risk — low**: nature, sea, desert, plain interiors with no signs, screens, books, or packaging.
5. **Text risk — high**: streets, shops, classrooms, offices, phones, dashboards, gauges, clothing with prints, license plates, newspapers.

Rule: a high-risk shot is redesigned, split, or moved to post-production before it is generated — never generated as-is on hope.

## 2. Safe shot design for hands
1. Keep hands large in frame or out of frame; the dangerous zone is small-but-visible.
2. One hand acting at a time. The other hand rests, holds a large prop, or stays out of frame.
3. Give hands a simple job: hold a mug, grip a rail, rest on a table, carry a bag by one handle. Avoid finger-level jobs: tying, buttoning, counting coins, playing instruments in close-up.
4. Hands touching another character (handshake, holding a face, hugging with visible hands) is the highest-risk action: use wider framing, shorter duration, and expect to patch from several takes.
5. Slow the motion down. Fast hand movement smears fingers together; a slow, deliberate gesture survives.
6. Specify which hand does the action (right/left) in the prompt and keep it consistent with the continuity ledger.
7. Avoid hands crossing the face or each other; overlapping limbs merge.
8. Gloves, sleeves, and tools can hide finger detail when the story allows — a work glove or a held tray is a design choice, not a cheat.
9. End the shot before the hand action gets complicated; cut to a reaction face or a wide shot instead.

## 3. Prompt locks for hands
Paste the same hand lock into every prompt where hands appear; do not paraphrase it between clips:
- "exactly five fingers on each visible hand, fingers separate and correctly jointed, hands grip objects firmly, no merged or extra fingers, no extra hands or arms"
1. Name the grip: "right hand wrapped around the mug handle" beats "holding a mug".
2. Name what hands must not do in the negative list: no counting, no typing, no writing, no finger spelling.
3. Keep the reference image's hands clean: a reference sheet with deformed hands teaches the model to repeat them. Fix or crop bad reference hands before production.
4. Shorter clips, smaller motion: hand quality decays over time inside a clip, so put the key hand action early and cut before it melts.

## 4. Text-free world design
1. Build a world with nothing to read: blank walls, unmarked doors, plain clothing, unbranded objects, empty shelves or blurred-background shelves.
2. Prompt lock for every clip: "no text, no letters, no numbers, no logos, no signs, no labels, no writing on clothing, walls, screens, or objects; all surfaces blank and unmarked".
3. Screens and phones face away from camera, stay dark, or show plain color and simple shapes — never an interface with words.
4. Gauges, counters, clocks, and meters are added in post-production as designed overlays. A generated gauge will invent numbers and letters.
5. Books, newspapers, and documents stay closed, face-down, or out of focus in the far background — and even then, check them at zoom.
6. Clothing is plain: no printed words, team names, or numbers on shirts and caps.
7. Street scenes: choose angles without shopfronts, or accept that every sign must be checked and likely patched or covered.

## 5. Arabic and other scripts — the hard rule
1. Never ask the model to render Arabic (or any script it handles poorly) as readable text. It will produce convincing-looking gibberish that Arabic readers spot instantly and screenshot.
2. All Arabic titles, captions, counters, names, and end cards are typeset in editing with a real font, correct shaping, and proofreading.
3. The same applies to numbers that carry meaning: prices, scores, dates, phone numbers, and counters are post-production overlays, never generated.
4. If a generated frame contains pseudo-Arabic lettering, it is a defect even if no word can be read. Remove it; do not leave it as "decoration".

## 6. Inspection — hands and text pass
After generation, before accepting any clip:
1. Sample frames every 0.5 seconds; count fingers on every visible hand in every sampled frame.
2. Zoom faces, hands, and every sign/screen/clothing print to 200%.
3. Play at 50% speed: fingers that fuse and re-split, and lettering that crawls or changes, show only in motion.
4. Check frame edges: extra hands and half-formed signs are born where objects enter and leave.
5. Grade honestly: readable fake text or a deformed hand in a close-up is a blocker; a minor finger merge in a distant wide shot is a visible flaw to patch if possible.

## 7. Repair ladder — hands and text
Try in this order; stop at the first fix that fully removes the defect:
1. **Cut around it**: trim the seconds where fingers merge or a sign becomes readable; most clips have clean heads and tails.
2. **Patch from other takes**: splice clean seconds of the same action from failed attempts. Keep narration on its own timeline so the patch never cuts a word.
3. **Reframe or crop**: a slight crop or push-in excludes a broken hand at the edge or a sign in the corner.
4. **Cover with design**: a designed counter, caption bar, or lower-third placed over a sign or gauge looks intentional; a blur patch looks like censorship and draws the eye — avoid blur except as a last resort.
5. **Replace with post-production**: remove the generated text area and typeset the real title, counter, or label in editing.
6. **Freeze or slow**: a brief freeze on a clean frame can carry a hand action that melts in motion.
7. **Regenerate the smallest unit**: one clip, one variable changed — wider framing, simpler grip, hands out of frame, blanker background — with the hand/text locks re-attached.
8. **Rewrite the shot**: if hands or text fail three regenerations, the design is the problem. Change the angle, distance, or action; move the information to narration or an overlay.

## 8. Prevention feedback loop
1. Log every hand/text defect: clip, timestamp, shot type, framing, action, repair used.
2. After each episode, list which shot types failed. Ban or redesign repeat offenders in the next episode's shot plan.
3. Keep a per-model weakness list (which model melts hands in close-up, which invents signage in streets) and assign shots to models accordingly.
4. Clean references are prevention: audit reference sheets for hands and lettering before every production run.

## 9. Hard rules
- No readable generated text is ever published; meaning-bearing text is typeset in post, especially Arabic.
- No close-up finger-level action is planned without a patch or redesign fallback.
- Hand and text prompt locks are pasted verbatim, every clip, no exceptions.
- A deformed hand or fake sign in the first 10 seconds is a blocker, however good the rest of the clip is.
- Repair the smallest broken layer; regenerate last, not first.

## Honest limits
No prompt makes a model count fingers reliably in a long close-up, and no current model writes correct Arabic signage on demand. This skill keeps hands and text out of the danger zone by design and gives every failure a repair path — it does not guarantee perfect hands or lettering from generation alone.
