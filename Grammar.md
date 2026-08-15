By default, an item can have only one form; consequently, in Ukrainian, a form like "Розширений булава" (masculine adjective with feminine noun) might appear, but this is incorrect. Therefore, the ability to specify a separate form for each item was introduced.
Each word form is specified after a `|` character; for example, "Розширений|Розширена" (reflecting different gender forms).

To specify a form for an item, you need to create a `grammar` folder in the `lang` directory. Inside that, create a folder named after the locale (e.g., `uk_ua`, `en_us`, `ru_ru`). This folder must contain a file corresponding to the tier ID (the folder and file structure must mirror that of `tiered_modifiers/tiers`), and within that, you need to create a file matching the name of the tier file found in the data.

lang/grammar/[locale]/[tier_id].json

The file must have a similar structure.
[
  {
    "index": 0,
    "items": [
      "minecraft:netherite_sword",
      "minecraft:diamond_sword",
      "minecraft:golden_sword",
      "minecraft:iron_sword",
      "minecraft:stone_sword",
      "minecraft:wooden_sword"
    ]
  },
  {
    "index": 1,
    "items": [
      "minecraft:mace"
    ]
  }
]

The `items` array must contain the item IDs. The `index` field indicates the current form: 0 corresponds to the "Розширений" form, and 1 also corresponds to the "Розширена" form.

Therefore, any sword will have the "Розширений" form, such as "Розширений незеритовий меч", while a mace will have the "Розширена" form, such as "Розширена булава."