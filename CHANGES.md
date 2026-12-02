# What changed from the two PowerPoint files

Sources: `Prototype_Meriem_Hiba_v5.pptx` (Meriem & Hiba, 17 slides) and `medyoussef&aymen.pptx` (Mohammed Youssef &
Aymen, 19 slides). The text of both decks is kept **word for word**; a checker (`tools/audit.ts`) compares every slide
with the original paragraphs (`brief/expected/`). Only the changes below were made to the content.

## Order (36 slides)

| Slides here | From |
|---|---|
| 1–12 | Meriem & Hiba 1–12 |
| — | Meriem & Hiba 13 ("Stage 1 starts free.", Fortinet / TryHackMe) **removed, as asked** |
| 13 | Meriem & Hiba 14 |
| 14–30 | Youssef & Aymen 1–17 |
| 31 | **New**: QR code of the web app |
| 32–33 | Youssef & Aymen 18–19 |
| 34–36 | Meriem & Hiba 15–17 (moved to the end, after Youssef & Aymen) |

## Requested changes

| Slide here (original) | Change |
|---|---|
| — (M&H 13) | The whole slide is removed (Fortinet / TryHackMe QR codes, "Stage 1 starts free."). |
| 13 (M&H 14) | Removed the landing-page placeholders ("QR CODE", "landing page", "(supplied by the landing-page team)", "[short URL]"). The web-app QR code is only in the Youssef & Aymen part (slide 31). |
| 21 (Y&A 8) | The teacher's quote is showcased: on the second click it takes the stage, with the ENSA Kénitra logo. |
| 22 (Y&A 9) | The "CDG, IT Senior" quote is showcased the same way, with the CDG Capital logo. |
| 27 (Y&A 14) | Added the cover of *Emotional Intelligence* (Daniel Goleman, 1995) next to the line that cites it. |
| 28 (Y&A 15) | The names board ("Who is your favourite character?", "Character", "Soft skills") becomes one big question: "Suggest five famous personalities with good soft skills", with photo hints: His Majesty King Hassan II, Barack Obama, Steve Jobs, Jensen Huang and "…". "And what soft skills do they show?" stays as the follow-up line. |
| 29 (Y&A 16) | Matthew McConaughey → Dom Cobb, Leonardo DiCaprio's character in *Inception*: "Dom Cobb" · "Inception (film) · Leonardo DiCaprio" · skill kept: "Self-awareness and storytelling" · "He plants one idea by building a story that moves a stranger, and only gets home once he faces his own guilt." Photo: Leonardo DiCaprio in February 2010 (Berlinale), the year of *Inception*. |
| 31 (new) | A big QR code to https://build-a-path-ensa.netlify.app/#/ (checked: it decodes to that address), the address under it and "Made by ENNACIRI Ayoub". |
| 32 (Y&A 18) | Added the ENSA Kénitra logo in the "At ENSA" column. |
| 33 (Y&A 19) | Removed "Next: Duo 2 · Free opportunities and ENSA / UIT partnerships" (left over from an earlier version). |

## Indexation

- One continuous page index on every slide, `02 / 36` … `36 / 36` (the title slide has none, as in the original), and
  a progress bar along the bottom edge. The originals jumped (13, 14, then 22–24 at the end of Meriem & Hiba; 42–69
  for Youssef & Aymen).
- Parts: PART 7 → PART 2 (the AI / Data path), PART 8 → PART 3 (impact on learning and career, our own certificate
  stories), PART 10 / Part 10 → PART 4 (the engineer behind the certificates); the big part numbers 07 / 08 / 10 → 02 /
  03 / 04. Meriem & Hiba's cybersecurity block stands as the first part.
- "Duo 3 · AI / Data" → "Duo 2 · AI / Data" and "Part 10 · Duo 3" → "Part 4 · Duo 2": two duos in this deck.

## Design only (no words changed)

- A bright, projector-friendly look from the brief's palette (taken as a reference, not a fixed rule): a lavender-white
  ground with soft violet / periwinkle / mint light that drifts slowly, violet-black text, the brand violet #5E53D4 as
  the accent, the signature gradient #5E53D4 → #C0E5D7 (top-left to bottom-right) on shapes, #FF3131 for highlight
  lines and #F5163B for outline boxes. All text colours pass WCAG contrast on the ground (main text 16.9:1).
- Fonts of the template kit: Sora (titles) and Source Sans 3 (text).
- The decks' small icons are redrawn with the same Lucide icons (and draw themselves on screen); the bar chart of slide 11 is redrawn with the same
  values (75 / 57 / 56 / 50 %); route drawings, connectors and the profile hub are redrawn as animated SVG.
- The glyph bullets ✓ and ✕ of the originals are drawn as check / cross icons.
- Motion: every slide builds itself on the click (titles rise, cards flip in, icons draw, figures count up, routes draw,
  photos open through a mask); slide changes glide over a still, living background, with a light bloom into each part.
- Slide 3 (M&H 3): the verdicts appear on the second click, as the authors' own note in the speaker notes asks.
- Speaker notes (Meriem & Hiba's script) are kept verbatim: `NOTES.md`, and the N key during the presentation.
