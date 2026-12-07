# Editing merchant data

The two files go in `Solure/data/`. Edit the copies in Solure's `data/` folder; examples are in `data/templates/`.

## Merchant stock

`merchant-stock-data.json` groups items by merchant, then by category. Group names such as `Potions`, `Runes` and `Items` are for organization; you can rename or add groups.

```json
{
  "schema_version": 2,
  "revision": "2026-12-07.1",
  "merchants": {
    "mari": {
      "currency": "coins",
      "groups": {
        "Potions": {
          "lucky-potion-common": {
            "name": "Lucky Potion",
            "price": 1000,
            "stock": 25,
            "rarity": "Common"
          }
        }
      }
    },
    "jester": {
      "currency": "points",
      "groups": {
        "Potions": {
          "oblivion-potion": {
            "name": "Oblivion Potion",
            "price": 5,
            "stock": 1,
            "rarity": "Mythical",
            "currency": "void_coins"
          }
        }
      }
    }
  }
}
```

| Field | What to enter |
| --- | --- |
| Item key, e.g. `lucky-potion-common` | A permanent ID. Use lowercase letters, numbers and hyphens. Keep existing IDs so users keep their selections. |
| `name` | The exact item name shown in the merchant menu. |
| `price` | Price of **one** item. Solure calculates the total from the quantity. |
| `stock` | Maximum stock the merchant can offer. Actual remaining stock is read on screen. |
| `rarity` | Optional shop rarity. Omit it if unknown; do not substitute an inventory tier. |
| `currency` | Merchant default: `coins`, `points` or `void_coins`. Add it to an item only when that item uses a different currency. |
| `label_color` | Optional `#RRGGBB` text color for same-name variants. |

Both merchants must remain present. Their `groups` can be empty. Item IDs must be unique within each merchant, including across groups. File order does not determine shop positions. `visible_stock_slots` can optionally override the default of five tabs.

## Jester exchanges

`jester-exchange-data.json` lists materials once, without positions or repeated metadata.

```json
{
  "schema_version": 2,
  "revision": "2026-12-07.1",
  "enabled": true,
  "materials": {
    "void-coin": {
      "name": "Void Coin",
      "points": 250,
      "border_color": "#332556"
    },
    "rainy-bottle": {
      "name": "Rainy Bottle",
      "points": 1
    }
  }
}
```

- The material key is its permanent ID.
- `name` is the exact exchange-menu name.
- `points` is the number of Points received for **one** material.
- `border_color` is optional `#RRGGBB` for the item text and corner marks, not the dark tab background. Omit it when unknown; Solure uses exact-name OCR instead.
- `enabled: false` disables all exchanges authorized by this file.

All supplied colors are retained, including Rainy Bottle and NULL?. Dark colors use order/name verification because dark text alone can look like the background. Materials remain visible even at zero stock; zero stock is skipped after reading the available quantity.

`order` lists every material ID exactly once, in the shared in-game order: Curruptaine, Eternal Flame, Feather Vial, Hour Glass, Icicle, NULL?, Piece of Star, Rainy Bottle, Stella's Star, Void Coin, Wind Essence. Keep it synchronized when adding or removing materials. This order is also used to infer a tab position from verified neighboring materials; the selected material is still checked before exchanging.

## Making changes

1. Change only the entries you need. Use whole numbers without commas inside numeric values.
2. Bump `revision`, for example from `2026-12-07.1` to `2026-12-07.2`.
3. Keep valid JSON: double quotes, commas between entries, no trailing comma or comments.
4. Validate locally before uploading:

```powershell
python -c "import json; from auto_merchant import validate_catalog; from pathlib import Path; [validate_catalog(json.loads((Path('data') / n).read_text(encoding='utf-8')), e) for n,e in [('merchant-stock-data.json',False),('jester-exchange-data.json',True)]]; print('Merchant data is valid')"
```

Solure supports the previous format too. It converts the grouped format internally, preserving existing item IDs and selections. Unknown fields and duplicate IDs are rejected to catch editing mistakes.

Stock refreshes with remote data. Exchange data is fetched before each material and immediately before Exchange; a failed refresh or changed material blocks that exchange. The explicit `order` controls exchange order; rearranging the `materials` object does not change it.

## Catalog sources

The current catalog has 14 Mari offers, 19 Jester offers and 11 exchange materials. Values were retained from the existing catalog during this format change.

- [Mari](https://sol-rng.fandom.com/wiki/Mari)
- [Jester](https://sol-rng.fandom.com/wiki/Jester)

The stock tables were collected on 6 December 2026 from indexed wiki pages; direct page reads returned HTTP 403. Known colors and shop rarities came from the supplied recordings. Solure still checks actual item names, prices and stock before purchases.
