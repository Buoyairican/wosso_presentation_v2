# Professional Certifications for Engineering Students

Workshop deck by **Meriem & Hiba** and **Mohammed Youssef & Aymen** — ENSA Kénitra · Université Ibn Tofail.
36 slides, 16:9, animated. One self-contained file, `index.html`: it opens offline by double-click (no internet, no
server, nothing to install), from a USB stick, or online with GitHub Pages.

## Present it

1. Open `index.html` in **Chrome** or **Edge**.
2. Press **F** for full screen.

| Key | Action |
|---|---|
| → · Enter · Space · Page Down (or a clicker) | next |
| ← · Backspace · Page Up | back |
| Home / End | first / last slide |
| a number, then Enter (e.g. `2` `8` Enter) | go to that slide |
| pressing → again while a slide is still building | finishes the animation fast and moves on |
| B | black screen (any next/back key lifts it) |
| F | full screen |
| N | speaker notes panel (rehearsal) |

Each slide builds itself on one click. Three slides take **two clicks**: **3** (the verdicts appear), **21** and **22**
(the quote takes the stage with the ENSA Kénitra / CDG Capital logo). The address bar keeps your place (`#/12/0`), so a
reload resumes on the same slide. Add `?reduced` to the address for a version without motion.

## Put it online (GitHub Pages)

1. Create a repository on GitHub and upload these files (drag them onto the repository page → **Commit changes**).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
3. About a minute later the deck is live at `https://<your-user>.github.io/<repository>/`.

## Files

| File | What |
|---|---|
| `index.html` | the presentation (everything embedded) |
| `presentation.pdf` | a static backup: every slide in its final state |
| `CHANGES.md` | every change made to the content, and why |
| `NOTES.md` | speaker notes, verbatim from the PowerPoint |
| `CREDITS.md` | photos, logos, fonts and software, with their licences |
| `source.zip` | the project that builds `index.html` |

## Rebuild from source

`source.zip` holds the motion-deck kit (`packages/kit`, `packages/tools`), the brand (`brands/igravia`) and this deck
(`decks/certifications`). With Node 22.18+ and pnpm 11:

```bash
pnpm install
pnpm --filter @deck/tools exec playwright install chromium   # once, for snapshots and checks
pnpm --filter @deck/certifications dev                       # live at http://127.0.0.1:5190
pnpm --filter @deck/certifications build                     # → decks/certifications/dist/index.html
pnpm snapshot decks/certifications                           # PNG of every step + contact sheet + PDF
node decks/certifications/tools/audit.ts                     # overlaps, clipping, sizes, word-for-word text check
```

Slides live in `decks/certifications/slides/NN-name/` (`slide.ts`, `slide.css`, `spec.md`); the design system is in
`decks/certifications/src/`; the original text of every slide is in `decks/certifications/brief/`.
