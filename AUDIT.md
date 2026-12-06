# Data audit — Feeding Your Baby Day by Day (108 recipes)

## Checked automatically
- Every ingredient list was scanned for dairy, egg, fish, gluten, nut, soy and sesame keywords and compared with each recipe's `allergens` tag.
- Every ingredient list was scanned for pork products and compared with `hasPork` (0 mismatches).
- Every "X or Y" ingredient was reviewed by hand.

## Fixed
- **Allergen added:** Lemony Ricotta Pudding now carries `Egg` (lemon curd contains egg).
- **Incomplete ingredient lists:** Baby Falafel (method uses flour for dusting, and the Gluten tag was right) and Italian Tomato Tuna Mash (method uses milk, and the Dairy tag was right) now list those items as optional.
- **Water-or-milk purées (14 Stage 1 recipes):** they stay Dairy-free in filters but now show a note that formula or cow's milk adds dairy.
- **Pantry matching:** water, "baby's usual milk", and "stock or water" are always assumed. 8 recipes accept alternatives (e.g. cod *or* salmon, butter *or* olive oil, tomato purée *or* canned tomatoes).
- **False alarms ignored:** coconut milk and almond flour are not dairy/gluten.

## Still needs a human check against the book
- All allergen and pork tags are hand-entered. This audit catches keyword mismatches, not hidden ingredients (stock, curry powder, store-bought pesto, biscuits).
- The allergen list has a single `Nuts` tag covering both peanuts and tree nuts. Consider splitting `Peanut`. Shellfish, celery and mustard are not tracked.
- Portion counts and quantities were not verified against the printed book.
- This is a personal kitchen tool, not medical advice. Always confirm with your pediatrician.

## Rewording progress
Descriptions, method steps, serving, storage and variation notes are being rewritten in new wording (ingredients and quantities are facts and are kept). Recipes done carry `reworded: true` in the data.
- Batch 1: 15 of 108 (Stage 1, first 15 recipes: rice cereal to plum). Every cooking time was machine-checked against the original.
- Batch 2: 15 more (Stage 1: peach to apricot & pear), 30 of 108 in total. Times and quantities machine-checked.
- Batch 3: 14 more (rest of Stage 1), 44 of 108 in total. Stage 1 is fully done. Stage 2 (51) and Stage 3 (13) are still in the original wording.
- Batch 4: 12 more (Stage 2: Bircher muesli to sausage & apple balls), 56 of 108 in total. Temperatures, times and sizes machine-checked.
- Batch 5: 12 more (Stage 2: roasted veg dip to Normandy pork), 68 of 108 in total.
- Batch 6: 12 more (Stage 2: pork & pineapple to veggie pasta), 80 of 108 in total.
