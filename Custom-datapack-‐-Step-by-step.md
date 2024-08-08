This guide will help you to create your datapack for this mod. Target of this guide will be adding new album category for minecraft dyes which will give you Speed III mob effect when fully completed.

## Directories
So first we need to create basic folder structure. We will start by creating new directory and call it `dyes_addon` (as we are adding dye category). You will ofcourse name it according to you.

Now inside the directory create new directory `data` and then create file `pack.mcmeta`. Open the `pack.mcmeta` with text editor and fill following template:
```json
{
  "pack": {
    "description": "Dyes Addon for Collector's Album",
    "pack_format": 48
  }
}
```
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

## Defining new card category
_See [Category page]() for more details about the data schema_ <br><br>
Navigate into the `categories` directory and create new file `<category>.json` - we will use `dyes.json`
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
We will keep the `cards` element empty for now, as we first need to create new card definitions for each dye. So we will revisit this after cards are added.

If we add it into the game now, you will see the custom category in album, but without any slots
![Empty category](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/empty_category.png?raw=true)

## Defining new cards
Okay, we have category now, let's add some cards _(note that cards can be added only for existing items in game!)_.

Since we have created category for dyes, we will define vanilla dyes as cards. Inside the `cards` directory create file for each dye, I will start with `white_dye` - `white_dye.json`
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
And now repeat the process for each card. Also please note that we are creating simple cards which have no rarity assigned, but you can use rarities if you wish to. See [Cards]() page for more details.

We can also test in ingame again to check that cards have been assigned correctly <br>
![White Dye Card](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/dye_card.png?raw=true)

However the category is still empty... So let's actually link the cards into category

## Adding new cards into category
Navigate back into your created category (`dyes.json`) and add card IDs into the `cards` field:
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
Now we can see that all card slots are available, but since we did not define the default expected count of 30 cards it does not look really nicely in the album.
![Default Slots](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/images/default_slots.png?raw=true)

So we will have to adjust the category template