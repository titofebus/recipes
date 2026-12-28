# Recipes

Tito and Kianna's personal recipe collection, rebuilt from HelloFresh instruction cards we already own, plus Karla's recipes (Kianna's mother) transcribed from her handwritten originals in Spanish. No HelloFresh subscription needed.

## Skills

Every recipe has its own skill in `skills/<slug>/SKILL.md`, for cooking along, shopping, and scaling that recipe. See `skills/README.md`.

## Working rules

`WORKING-RULES.md` is the shared rulebook for this collection, followed by both Kueue (Tito's side) and Benny (Kianna's side): transcription and audit rules, week planning, ingredient similarity, and the standing shopping rules, including the purchase log and Kianna's Walmart preferences.

## How this works

Send Kueue photos of both sides of a card. Each recipe gets:

- `recipes/<slug>/front.jpg` and `back.jpg` - the original card, checked against the transcription
- `recipes/<slug>/recipe.md` - full transcription: title, time, difficulty, ingredients with amounts, utensils, step-by-step instructions, allergens/nutrition if on the card
- `recipes/<slug>/ingredients.yaml` - structured ingredients for shopping and shared-ingredient planning

## Planning a week

Usually 3 meals per week for 2 people. Kueue groups recipes that share fresh ingredients (herbs, lemons, sour cream, potatoes, proteins, etc.) so one grocery run covers the week with minimal waste.

Shopping is separate from the Sam's Club weekday meal-prep order.

## Inbox

Drop new card photos in `inbox/` (or just send them in chat). Kueue files, transcribes, and verifies them against the photos before marking a recipe done.
