# Inventory format

`inventory.csv` is the household food inventory, maintained by Muse.

Columns: item, category, location, quantity, unit, confidence, notes, updated.

- quantity is an "at least" count when cans or jars repeat.
- confidence: `clear` = label read in a photo; `reported` = Stephen named it in chat; `uncertain` = best read from a partial label; `not confirmed` = checked and not seen, do not assume it is in the house.
- Stephen's standing note: the spice collection is larger than any one photo. Absence from this file does not prove absence from the house; flag before buying duplicates of staples.
- Recipes live in the repo root categories in Cooklang format; this folder is inventory only.
