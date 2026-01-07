This guide will help you to create your datapack for this mod. Target of this guide will be adding new album category for minecraft dyes which will give you Speed III mob effect when fully completed.

Quick page navigation
- [Directory structure](https://github.com/T-T-Team/CollectorsAlbum/wiki/Custom-datapack-%E2%80%90-Step-by-step#directories)
- [Adding category](https://github.com/T-T-Team/CollectorsAlbum/wiki/Custom-datapack-%E2%80%90-Step-by-step#defining-new-card-category)
- [Adding cards](https://github.com/T-T-Team/CollectorsAlbum/wiki/Custom-datapack-%E2%80%90-Step-by-step#defining-new-cards)
- [Link cards to category](https://github.com/T-T-Team/CollectorsAlbum/wiki/Custom-datapack-%E2%80%90-Step-by-step#adding-new-cards-into-category)
- [Adding bonus for category](https://github.com/T-T-Team/CollectorsAlbum/wiki/Custom-datapack-%E2%80%90-Step-by-step#defining-new-bonus)
- [Adding custom pack drops](https://github.com/T-T-Team/CollectorsAlbum/wiki/Custom-datapack-%E2%80%90-Step-by-step#custom-card-pack)
- [Adding custom pack into mob drops](https://github.com/T-T-Team/CollectorsAlbum/wiki/Custom-datapack-%E2%80%90-Step-by-step#adding-custom-pack-into-mob-drops)

# Directories
So first we need to create basic folder structure. We will start by creating new directory and call it `dyes_addon` (as we are adding dye category). You will ofcourse name it according to you.

Now inside the directory create new directory `data` and then create file `pack.mcmeta`. Open the `pack.mcmeta` with text editor and fill following template:

<details>
<summary><code>/dyes_addon/pack.mcmeta</code></summary>

```json
{
  "pack": {
    "description": "Dyes Addon for Collector's Album",
    "pack_format": 48
  }
}
```
</details>

Replace the description with your custom one. The pack format can be found on this [website](https://minecraft.wiki/w/Pack_format) under Datapack formats section, the 48 is for Minecraft 1.21.

Now open the `data` directory which you have created and create another subdirectory with ID of your datapack - we will use `dyes`. Into the newly created subdirectory add another subdirectory called `album` and inside this add following subdirectories: `bonus`, `cards`, `categories`, `mobs` and `packs`.

The resulting directory structure should look like this:
```
- dyes_addon
  - pack.mcmeta
  - data
    - dyes
      - album
        - bonus
        - cards
        - categories
        - mobs
        - packs
```

You can remove the unwanted directories - for example when you do not want to add new mob drops, you can delete the `mobs` directory.

What is each directory for?
- bonus - Custom album bonuses
- cards - Card declarations
- categories - Category declarations
- mobs - Mob drops
- packs - Card pack loot tables

# Defining new card category
_See [Category page](https://github.com/T-T-Team/CollectorsAlbum/wiki/Categories) for more details about the data schema_ <br><br>
Navigate into the `categories` directory and create new file `<category>.json` - we will use `dyes.json`

<details>
<summary><code>/data/dyes/album/categories/dyes.json</code></summary>

```json
{
    "type": "collectorsalbum:category",
    "id": "dyes:dyes",
    "display": {
        "name": "Dyes",
        "styles": ["dark_purple"],
        "pageOrder": 510
    },
    "template": {
        "bookmarkItem": "minecraft:purple_dye"
    },
    "cards": []
}
```
</details>

We will keep the `cards` element empty for now, as we first need to create new card definitions for each dye. So we will revisit this after cards are added.

If we add it into the game now, you will see the custom category in album, but without any slots

![Empty category](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/empty_category.png?raw=true)

# Defining new cards
Okay, we have category now, let's add some cards _(note that cards can be added only for existing items in game!). In case you want to add new items and add those as cards, you need to define new item using [KubeJS for example](https://kubejs.com/wiki/tutorials/item-registry)._

Since we have created category for dyes, we will define vanilla dyes as cards. Inside the `cards` directory create file for each dye, I will start with `white_dye` - `white_dye.json`

<details>
<summary><code>/data/dyes/album/cards/white_dye.json</code></summary>

```json
{
    "type": "collectorsalbum:card",
    "id": "dyes:white_dye",
    "item": "minecraft:white_dye",
    "category": "dyes:dyes",
    "points": 1,
    "number": 1
}
```
</details>

And now repeat the process for each card. Also please note that we are creating simple cards which have no rarity assigned, but you can use rarities if you wish to. See [Cards](https://github.com/T-T-Team/CollectorsAlbum/wiki/Cards) page for more details.

We can also test in ingame again to check that cards have been assigned correctly <br>

![White Dye Card](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/dye_card.png?raw=true)

However the category is still empty... So let's actually link the cards into category

## Adding new cards into category
Navigate back into your created category (`dyes.json`) and add card IDs into the `cards` field:

<details>
<summary><code>/categories/dyes.json</code></summary>


```json
{
    "type": "collectorsalbum:category",
    "id": "dyes:dyes",
    "display": {
        "name": "Dyes",
        "styles": ["dark_purple"],
        "pageOrder": 510
    },
    "template": {
        "bookmarkItem": "minecraft:purple_dye"
    },
    "cards": [
        "dyes:white_dye",
        "dyes:light_gray_dye",
        "dyes:gray_dye",
        "dyes:black_dye",
        "dyes:brown_dye",
        "dyes:red_dye",
        "dyes:orange_dye",
        "dyes:yellow_dye",
        "dyes:lime_dye",
        "dyes:green_dye",
        "dyes:cyan_dye",
        "dyes:light_blue_dye",
        "dyes:blue_dye",
        "dyes:purple_dye",
        "dyes:magenta_dye",
        "dyes:pink_dye"
    ]
}
```
</details>

Now we can see that all card slots are available, but since we did not define the default expected count of 30 cards it does not look really nicely in the album.

![Default Slots](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/default_slots.png?raw=true)

So we will have to adjust the category template to be able to configure how the slots are placed:

<details>
<summary><code>/categories/dyes.json</code></summary>

```json
{
    "type": "collectorsalbum:category",
    "id": "dyes:dyes",
    "display": {
        "name": "Dyes",
        "styles": ["dark_purple"],
        "pageOrder": 510
    },
    "template": {
        "bookmarkItem": "minecraft:purple_dye",
        "slotPositions": {
            "columns": 2,
            "rows": 4,
            "xAlbumSlotStart": 40,
            "yAlbumSlotStart": 30,
            "xSlotSpacing": 35
        }
    },
    "cards": [
        "dyes:white_dye",
        "dyes:light_gray_dye",
        "dyes:gray_dye",
        "dyes:black_dye",
        "dyes:brown_dye",
        "dyes:red_dye",
        "dyes:orange_dye",
        "dyes:yellow_dye",
        "dyes:lime_dye",
        "dyes:green_dye",
        "dyes:cyan_dye",
        "dyes:light_blue_dye",
        "dyes:blue_dye",
        "dyes:purple_dye",
        "dyes:magenta_dye",
        "dyes:pink_dye"
    ]
}
```
</details>

And now we can see that the slots are spread more nicely over the pages. You will have to adjust the values as needed

![Adjusted Slots](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/adjusted_slots.png?raw=true)

Okay, so now we have new category, 16 new cards which can be added to category, but thats it. So lets add some bonus for filling the category.

# Defining new bonus
So we have decided that we want to give Speed III effect to all players who fill the Dyes album category. So now we will define custom bonus for this specific category. Please note that there can be multiple approaches, but in this example we will use validator for album card count in specific category. For more details visit the [Album bonuses](https://github.com/T-T-Team/CollectorsAlbum/wiki/Bonuses) page.

<details>
<summary><code>/data/dyes/album/bonus/dyes_speed.json</code></summary>

```json
{
  "title": "Speed boost",
  "description": "Gives Speed III passive effect",
  "value": {
    "type": "collectorsalbum:category_cards",
    "category": "dyes:dyes",
    "filter": {
      "cards": {
        "min": 16
      }
    },
    "item": {
      "type": "collectorsalbum:effect",
      "effect": "minecraft:speed",
      "amplifier": 2
    }
  }
}
```
</details>

This bonus will be applied only when the category contains 16 or more cards - and since our category has 16 slots it means that it will be applied only once the category is completely filled. There are of course more filters which can be used such as for differentation between card rarities and so on. But for our example this will be sufficient.

Now when we open the bonuses page, we can see that new bonus has been added. I have filled out completely the Dyes category and the bonus has been applied as can be seen on this page.

![Bonus](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/bonus.png?raw=true)


# Custom card pack
What if we want to create custom card pack which will drop only cards for our category (in this case dyes)? This mod adds `Custom card pack` items for each category, which can be used for this functionality - but you can also override the loot tables on the default packs if you want.

We will first need to define custom loot table

<details>
<summary><code>/data/dyes/album/packs/dyes_drops.json</code></summary>

```json
{
  "type": "collectorsalbum:repeated",
  "times": {
    "type": "collectorsalbum:random",
    "min": 2,
    "max": 5
  },
  "item": {
    "type": "collectorsalbum:random_item",
    "items": [
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:white_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:light_gray_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:gray_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:black_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:brown_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:red_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:orange_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:yellow_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:lime_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:green_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:cyan_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:light_blue_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:blue_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:purple_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:magenta_dye"
        }
      },
      {
        "type": "collectorsalbum:item",
        "itemStack": {
          "id": "minecraft:pink_dye"
        }
      }
    ]
  }
}
```
</details>

This loot table will always generate between 2-5 cards and each card will hold random dye from the 16 dyes defined in the file. This means that on every pack opening you have chance to obtain up to 5 unique dye drops. Visit [Pack loot tables](https://github.com/T-T-Team/CollectorsAlbum/wiki/Pack-loot-tables) page for more details about drops.

But how to attach this drop into custom card pack? Since loot table path can be set on items using `collectorsalbum:pack_drops_table` item component, we will use `/give` command for it - but you can add it for example into vanilla loot tables, custom mod loot tables and so on.
```
/give @s collectorsalbum:epic_custom_card_pack[collectorsalbum:pack_drops_table="dyes:dyes_drops"]
```

This will give us the epic custom pack. When you hover over the item, you should see that the custom path is visible in the tooltip. And when opening the pack, the dyes are dropped as expected

![Drops](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/custom_pack_opening.png?raw=true)

# Adding custom pack into mob drops
We can add this custom pack into mob drops instead of adding it into structure generation, etc. For this we will define new mob drop file

<details>
<summary><code>/data/dyes/album/mobs/dye_pack.json</code></summary>

```json
{
  "type": "collectorsalbum:entity_filter",
  "filter": "collectorsalbum:monster",
  "pass": {
    "type": "collectorsalbum:random_chance",
    "chance": 0.25,
    "item": {
      "type": "collectorsalbum:item",
      "itemStack": {
        "id": "collectorsalbum:epic_custom_card_pack",
        "components": {
          "collectorsalbum:pack_drops_table": "dyes:dyes_drops",
          "minecraft:custom_name": "{\"text\":\"Dyes pack\",\"color\":\"dark_purple\",\"italic\":false,\"bold\":true}"
        }
      }
    }
  }
}
```
</details>

This pack has 25% chance that it will drop Custom Epic Card package with custom name and our loot table set for drops from mobs added into the `collectorsalbum:monster` tag.

![Mob drop](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/mob_drop.png?raw=true)

As you can see, the item was dropped from vanilla zombie as expected.

Consider to check [Mob drops](https://github.com/T-T-Team/CollectorsAlbum/wiki/Mob-drops) page for more details about mob drops.

# Conclusion
Hopefully this guide was comprehensive to follow and helped you to create custom addon. The full datapack sources can be found in [this repository](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/tree/main/dyes_addon) so feel free to use it as base for your addons.
Remember to check pages for each section to see which types can be used, what json schemes are used for each type and so on. If you would like some more features added (for example bonus types) feel free to create issue here on GitHub or let us know in our [Discord](https://discord.gg/WEFYxwS8E3)