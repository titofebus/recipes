# Ingredient Similarity

Generated Dec 28, 2026 from every recipe's `ingredients.yaml`, using canonical ingredient names (so "cebolla" and "onion" count as the same thing, and cheddar variants are grouped where a shopper would buy one item). Machine-readable data: `planning/similarity.json` (98 recipe pairs share at least one ingredient).

Why this exists, in Tito's words: when we pick a week of meals and buy for it, we should not buy three different onions for three recipes. Pick recipes that share ingredients, merge the quantities, buy once.

## Hub ingredients, buy these once and they cover many recipes
| Ingredient | In how many of the 20 recipes |
|---|---|
| onion | 8 |
| garlic powder | 7 |
| potatoes | 7 |
| sour cream | 6 |
| mozzarella | 5 |
| marinara | 4 |
| panko | 4 |
| parmesan | 4 |
| ground beef | 4 |
| chicken stock concentrate | 4 |
| scallions | 4 |
| chicken cutlets | 3 |
| italian seasoning | 3 |
| carrots | 3 |
| chicken breast (chopped) | 3 |
| buns | 3 |
| mayonnaise | 3 |
| cream sauce base | 3 |
| chili flakes | 3 |
| mexican cheese blend | 3 |

## Closest pairs (most shared ingredients)
| Shared | Pair | What they share |
|---|---|---|
| 5 | Chicken Parm Meatballs + Prep & Bake Chicken Meatball Sandos | ground chicken, lettuce, marinara, mozzarella, panko |
| 5 | Air Fryer Chicken Parmesan + Italian Chicken over Lemony Spaghetti | chicken cutlets, italian seasoning, parmesan, sour cream, spaghetti |
| 4 | Cheesy Smashed Burgers + White Cheddar Crunch Burgers | buns, ground beef, onion, potatoes |
| 4 | Firehouse Cheeseburgers + White Cheddar Crunch Burgers | buns, crispy fried onions, ground beef, potatoes |
| 4 | Chicken Penne al Limone + Italian Chicken over Lemony Spaghetti | garlic, lemon, parmesan, zucchini |
| 4 | Mexican Chipotle Quesadillas + Southwest Chicken Quesadillas | cilantro, lime, mexican cheese blend, onion |
| 4 | One-Pot Mexicali Soup + Southwest Chicken Quesadillas | onion, scallions, smoky red pepper crema, southwest spice |
| 4 | Cranberry Meatballs + Loaded Baked Potato Soup | chicken stock, garlic powder, potatoes, sour cream |
| 4 | Arepas (Domplines) + Bizcocho de Zanahoria | baking powder, oil, salt, wheat flour |

## Clusters to plan weeks around
1. **Burger trio**: Cheesy Smashed Burgers, White Cheddar Crunch Burgers, Firehouse Cheeseburgers. All three run on 10 oz ground beef plus potatoes plus buns for 2 servings. One beef buy, one potato bag, one onion run covers the base of all three.
2. **Marinara and mozzarella cluster**: Chicken Parm Meatballs, Prep & Bake Sandos, Air Fryer Chicken Parmesan, Pepperoni Pitza Bar. Marinara and mozzarella appear in all four, panko in three. One big marinara jar and one mozzarella buy stretches across the week.
3. **Lemon pasta pair**: Chicken Penne al Limone and Italian Chicken over Lemony Spaghetti share lemon, zucchini, parmesan, and garlic. Buy lemons and zucchini once.
4. **Cream sauce base trio**: Loaded Baked Potato Soup, Chicken Penne al Limone, Creamy Sun-Dried Tomato Pasta each use exactly 4 oz of cream sauce base for 2 servings, so one store equivalent bought once covers all three (see the flags in those recipes, it is a HelloFresh prepared item).
5. **Southwest cluster**: Southwest Chicken Quesadillas, Mexican Chipotle Quesadillas, One-Pot Mexicali Soup share onion, mexican cheese blend, southwest spice, and the smoky red pepper crema covers two of them.
6. **Karla pantry overlap**: Arepas and Bizcocho de Zanahoria share wheat flour, baking powder, salt, and oil, all pantry staples bought once. Carne Guisada shares potatoes, onion, green pepper, and garlic with the HelloFresh side of the book.

## How to use this when planning a week
- Pick the week's 3 recipes from inside one cluster first, then check `planning/week-planner.md` for the merge rules.
- Merge by canonical ingredient: sum the amounts across the chosen recipes before writing the shopping list (for example, three recipes calling for 1 onion each is 3 onions total of the same kind, bought once, not three separate items).
- Fresh and perishable shared items are the savings: proteins, produce, dairy. Pantry hubs (garlic powder, italian seasoning, stock concentrate) only need a stock check.
