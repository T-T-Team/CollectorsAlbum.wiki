Cards are one of the main structures of this mod. They are used to link card declarations with items in the game.

Adding cards is restricted for only existing items, however in case you want to add completely new items, you can do so using [KubeJS](https://kubejs.com/wiki/tutorials/item-registry) and then assign cards to newly added items.

Since mod version 2.8.0 you can also utilize any of the 90 blank cards provided by default. Just remember to change the name/texture with resourcepack

# Data path
`/data/<namespace>/album/cards`

# Card types
There are currently 2 supported card types:
- Simple Card - `collectorsalbum:card`
- Rarity Card - `collectorsalbum:rarity_card`

<details>
<summary><h2>Simple Card</h2></summary>

**Identifier:** `collectorsalbum:card` <br>
This card holds only basic attributes for card such as assigned category or points held by this card.

<h3>JSON Schema</h3>

```js
{
  "type": "collectorsalbum:card", // Card type identifier
  "enabled": true, // optional (defaults to true), can be used to disable existing card. Since 2.2.0!
  "id": "my_addon:my_card_id", // Custom card identifier, can be anything
  "item": "minecraft:apple", // Item ID
  "category": "namespace:path", // The custom category identifier
  "points": 1, // Points to be given by this card
  "number": 1, // Unique card number within category
  "template": {
    "effectColors": [ "0xFF0000" ], // Color used during card opening. When adding multiple colors remember to also add effectDurations!
    "effectDurations": [ 5 ], // Durations in ticks for each effect stage - in total there are 8 stages, so full animation will take 40 ticks = 2 seconds.
    "flipSound": "collectorsalbum:flip_rare", // The sound event to be used while flipping the card after opening card pack
    "cardTexture": "my_addon:textures/items/my_custom_card_cover.png" // optionally you can specify custom item texture for card flip
  }
}
```
</details>

<details>
<summary><h2>Rarity card</h2></summary>

**Identifier:** `collectorsalbum:rarity_card` <br>
This card type is used for all default cards which have variants for each rarity. Difference from the simple cards is that you cannot define custom template to be used for animation effects during card pack opening and instead these effects are evaluated based on the card rarity. Also note that same cards for each rarity are sharing their card numbers.

<h3>JSON Schema</h3>

```js
{
  "type": "collectorsalbum:card", // Card type identifier
  "enabled": true, // optional (defaults to true), can be used to disable existing card. Since 2.2.0!
  "id": "my_addon:my_card_id", // Custom card identifier, can be anything
  "item": "minecraft:apple", // Item ID
  "category": "namespace:path", // The custom category identifier
  "points": 1, // Points to be given by this card
  "number": 1, // Card number within category
  "rarity": "EPIC", // Card rarity - one of COMMON, UNCOMMON, RARE, EPIC, LEGENDARY or MYTHICAL
  "cardTexture": "my_addon:textures/items/my_custom_card_cover.png" // optionally you can specify custom item texture for card flip
}
```
</details>

## Usage examples:
- [Simple Card](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/dyes_addon/data/dyes/album/cards/light_blue_dye.json)
- [Rarity Card](https://github.com/T-T-Team/CollectorsAlbum/blob/releases/1.21.x/common/src/main/resources/data/collectorsalbum/album/cards/common_cat_card.json)