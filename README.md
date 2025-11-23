# tcg_optimize

This program takes a list of desired cards to create a cart.

## Runtime values

- `input.csv` location — This question is only prompted if `input.csv` does not exist in the expected location (the same location as the executable).
- Do you want to fetch new product and seller data? (y/n) — Choose yes to refresh the local cache of inventory data; choose no if you're rerunning the app with minor changes to `input.csv`.
- Leniency for skipping — This value is used to determine which cards are considered overpriced today; it is used in the `BuySome.html` output.

## Input.csv

This script relies on a file named `input.csv` containing card names and a desired quantity.

## Example input.csv

```csv
lookup_value,quantity
Iden Versio - Adapt or Die,1
Cassian Andor - Threading the Eye,1
General Draven - Doing What Must Be Done,1
Rampart - Enjoy the Exit,1
Invincible - Naval Adversary,1
Cat and Mouse,1
Commandeer,1
Han Solo - Has His Moments,3
Yoda - My Ally is the Force,2
Sabine's Masterpiece - Crazy Colorful,1
Queen Amidala - Championing Her People,1
```

Note on input.csv values:
- Han Solo, 1
- - this will match on any Han Solo card, including leaders. Probably not what you're looking for
- Han Solo - Reluctant Hero, 1
- - This will include regular, foil, hyperspace, etc.
- Han Solo - Has His Moments (Hyperspace), 1
- - this will limit the search to hyperspace
- Han Solo - Has His Moments (Hyperspace) - Jump to Lightspeed, 1
- - including 'Jump to Lightspeed' may confuse the program, since all cards from the set include that title

It is recommended to copy directly from product listing, to avoid typos. 

## Output

- `buyAll.html` — This page shows the most efficient cart to buy everything.
- `skipSome.html` — This uses the user-provided leniency value to skip "overpriced" cards.
- `singleSellers.html` — This produces efficient carts if the goal is to use only a single seller.
