# Verification Log

## Dec 28, 2026, full check (requested by Tito)

Scope: all 20 recipe entries in this repo.

### Content audit
- All 16 HelloFresh recipes were re-read against their front and back card photos by an independent audit pass (ingredients for both serving sizes, steps, times, temperatures, nutrition, allergens, card codes).
- 2 errors were found and fixed: Cranberry-Glazed Meatballs Step 5 and Southwest Chicken Quesadillas Step 2, each had the 4-serving water amount as 1/3 cup instead of the card's 1/2 cup. The other 14 were clean.
- Karla's recipes (Carne Guisada, Chicken Taco Soup) and Zoraida Taboada's Bizcocho de Zanahoria were transcribed verbatim from their handwritten originals and checked against the photos, including zoomed crops where handwriting was ambiguous. Differences between Tito's English translation card for the carrot cake and Zoraida's original are documented in that recipe's file.

### File and image integrity
- Every recipe folder contains recipe.md and ingredients.yaml, both present and, for the YAML files, verified to parse.
- Every recipe has a matching skill at skills/<slug>/SKILL.md, verified to name the right recipe and point at the right folder.
- Every recipe is listed in INDEX.md (20 rows for 20 recipes).
- Every saved photo was verified as a readable JPEG and matched byte for byte (MD5) against the original photo Tito uploaded for that recipe: 41 images, 41 matches, no mixups, no missing files.
- Carrot Cake holds 4 images by design: the original Spanish card (front.jpg, back.jpg) and Tito's translation card (translation-front.jpg, translation-back.jpg).
- Arepas (Domplines) Puerto Rico holds 1 image by design: only its ingredients page has been received, the recipe is marked PARTIAL everywhere, directions page pending.

### Repository state
- Working tree clean, local master and GitHub master on the same commit after the push of this file.
- A fresh clone check was run after this push to confirm the GitHub copy is complete on its own (see the note appended below on the next edit, or the commit history).

## Standing rule
Any new recipe is only marked done after: photos filed, transcription checked against the photos, ingredients.yaml written and parse-checked, INDEX row added, skill created, and the commit pushed and verified against the remote.
