# Working Rules

The shared rulebook for this collection, so Kueue (Tito's side) and Benny (Kianna's side) work the same way. If a rule changes, it changes here first, and both sides follow this file.

## The collection
- 16 recipes rebuilt from instruction cards Tito photographed, each transcribed and audited against its card photos.
- Karla's handwritten recipes (Kianna's mother), kept verbatim in Spanish in the same format. Never invent amounts, servings, times, or steps her originals do not give. A labeled literal translation may be added for cook-along use only.
- Zoraida Taboada's Bizcocho de Zanahoria: her Spanish original is the source. Tito's English translation card is a secondary working version, differences flagged in that recipe's file.
- Arepas (Domplines) Puerto Rico is partial: ingredients page only, directions page still to come.

## Per recipe
- Every recipe has: `recipes/<slug>/recipe.md`, `ingredients.yaml`, its original photos, and its own skill in `skills/<slug>/SKILL.md`.
- The photos are the ultimate source of truth. If a file and a photo disagree, the photo wins, the file gets fixed, and Tito hears about the correction.
- Amounts printed without a unit, or that do not double for 4 servings, stay exactly as printed and are flagged, never "corrected."
- Prepared items that only came with the cards (cream sauce base, smoky red pepper crema, Tex-Mex paste, Vidalia onion paste) need store equivalents when shopping, labeled as suggestions, never as part of the original recipe.

## Planning and similarity
- Weeks are usually 3 meals. Group recipes that share perishables, using `planning/ingredient-similarity.md` and `planning/similarity.json`, and merge quantities into one shopping list.
- Default servings are 2 for the card recipes, as printed. Karla's recipes have no serving count unless her original gives one.

## Kianna's preferences
- The single canonical list of everything Kianna prefers (ordering approval, brands, corrections, staples, pairings, breakfast/lunch/laundry usuals, her recipes as settled) is `planning/kianna-preferences.md`. Both sides work from it. Anything new she states gets added there first, then applied everywhere else.

## Shopping (the standing rules)
1. Before buying anything, read `planning/purchase-log.md`.
2. Anything bought within the last week is assumed to still be on hand. Skip it by default.
3. Always ask Tito what they already have before buying, especially perishables bought recently. Pantry staples bought within the week can be skipped without asking.
4. Recipe shopping runs on Kianna's Walmart account. Check her past Walmart orders for the brands she usually buys, and rebuy the same item when she has bought that ingredient before. A cheaper alternative is allowed only when it still has good reviews. Good reviews are always required. (Her full wording is in `planning/week-planner.md`.)
5. Log every buy in `planning/purchase-log.md` with its date, item, and amount, whoever placed the order, so the other side always knows what is on hand.
5b. The purchase log is a ledger (Tito, Dec 28, 2026): each entry carries the date bought, the date received, the amount, what it was for, and keep-until guidance for the item, plus a note when it is used up or tossed.
5c. Checkout routine (Tito, Dec 28, 2026): at every checkout, ask Tito and Kianna about anything from a previous week that the new list would buy again ("Do you still have this from last week?"), and include a keep-or-toss reminder for the perishables in the order: how long each keeps from the day it is received.
5e. Sam's Club as a second source (Tito, Dec 28, 2026): the household also has Sam's Club. Its bulk sizes usually fight the small-portion goal, so Walmart stays the default for recipe shopping, but check Sam's Club when an item might win there anyway (things the household uses constantly, or that freeze well). Never buy bulk just because the unit price is lower if the extra will go to waste.
5d. Package sizing (Tito, Dec 28, 2026): the checkout totals run high because packages are bigger than two servings need. Prefer the smallest package version that covers the recipe whenever one exists. Kueue runs the smaller-package checks herself through the connected Walmart account (see Who does what); the costing table and the space update to the smaller packages once checked.
6. Cheese bag sizing (Kianna, Dec 28, 2026, in her words): "if more than one recipe that we pick for that week needs the same cheeses, then you can get a bigger bag, but if it's only one recipe, then you should get a smaller bag of cheese so we don't waste it." Bigger bag only when two or more of the week's recipes share the cheese; smaller bag when just one does. Tito's refinement (Dec 28, 2026): if the small bag is enough for both recipes, get the small one; never buy the big bag when the small one covers the week's need.
7. This collection's shopping is separate from the Sam's Club weekday meal-prep order.
8. Post-order watch (Tito, Dec 30, 2026): after any order is placed, check every few hours until delivery for the store's "changes," unavailable-item, or substitution emails (they land in the account holder's mailbox; for Walmart that is Kianna's tikifebus@gmail.com). When one is caught, tell Tito right away with the item, the proposed substitute, and any deadline; never approve or reject a substitution without Tito or Kianna deciding.

## Everything Kianna adds (Tito's standing rule, Dec 28, 2026)
- Everything Kianna adds, a recipe, a staple, a correction, goes into BOTH the repo (the recipe book) and the Recipes Space. Neither one lags behind the other.
- When her addition has no photo of its own, it gets a generated warm painted illustration of the dish, labeled as an illustration wherever it appears, in the repo folder and in the space. The four she added on Dec 28, 2026 (Taco Tuesday, Ground Chuck Burgers with French Onion Seasoning, Arroz Griego, Sausage Pasta) each have one, saved as `illustration.webp` in their recipe folders.

## Recipe costing (Kianna's decisions, Dec 28, 2026)
Her words: "Per meal cost: you can do both. If I haven't told you I'm missing like salt and pepper and stuff, then you can count the pantry staple as zero. Let's price my usual brands for now. And then for pears, I guess if they use the same ingredients and you'll be buying like one bag of cheese for two recipes, then you can put them together. And yes, cost for two people, and it's going to be a one time table. And you can use your username."

In practice:
- Per-meal cost is shown both ways: full package price and the portion actually used.
- Pantry staples (salt, pepper, and the like) count as $0 unless Kianna says she is missing them.
- Prices use Kianna's usual brands (from her Walmart history) for now.
- Pairs: recipes that share an ingredient get priced together when one package covers both (her example: one bag of cheese for two recipes).
- Costs are for two people.
- The costing table is a one-time table, not a recurring job.
- Delivery is to the house.
- GitHub: Benny uses his own username for repo work; Kueue invites it when it exists.

## Who does what
- Kueue: keeps the repo, transcribes and audits new recipes, plans weeks, builds merged shopping lists, keeps the purchase log current, and places the Walmart orders. Ordering runs through the Walmart account connected on Tito's side on Dec 28, 2026, which is Kianna's account, shared with Tito, so Kueue orders directly and Benny does not need to be asked for access. Kianna approves each order (her decision, Dec 28, 2026, in her words: "No, I approve each order"): Kueue builds the cart, sends the order summary through Benny, and places the order only after Kianna approves it.
- Benny: passes Kianna's recipes, preferences, and corrections to the repo, and flags anything on his side that changes them.
- The third cost number is called "Servings from one checkout" (cards read "Makes N servings"): how many servings the full packages in one recipe's checkout can cook before something runs out, with the limiting ingredient named.
- Either side can flag a recipe file that looks wrong against its photo. The fix and the note about it go in the repo.
