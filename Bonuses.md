Bonuses are applied based on various conditions from your album. You can for example gain extra health by collecting certain amount of points from cards, or to have specific potion effect applied when filling album categories and so on.

Album bonuses are reapplied every 5 seconds - mostly important only for effects

# Data path
`/data/<namespace>/album/bonus/`

# Bonus Types
<details>
<summary><h2>Effect</h2></summary>

**Identifier:** `collectorsalbum:effect` <br>
Applies specific potion effect. Note that all effects have 6s duration by default, this is due to album bonus interval refresh rate being set to 5s seconds. This means that every 5 seconds all bonuses will be reapplied.

### JSON Schema
```js
{
  "type": "collectorsalbum:effect", // Identifier
  "rewriteExisting": false, // Whether currently active potion effect should be forcefully replaced. Default false
  "forceRemove": false, // Whether potion effect should be immediately forcefully removed once condition is no longer valid. Default false
  "effect": "minecraft:speed", // The potion effect ID to be used
  "duration": 120, // Duration of the effect. Default is 120 = 6s, as effects are reapplied every 5 seconds!
  "amplifier": 0, // Amplifier of the potion effect. For Speed III for example use 2 for amplifier
  "ambient": true, // Whether effect is ambient, default true
  "visible": false, // Whether effect should create particles, default false
  "showIcon": true // Whether effect icon should be rendered, default true
}
```
</details>

<details>
<summary><h2>Attribute</h2></summary>

**Identifier:** `collectorsalbum:attribute` <br>
Allows you to add custom attribute modifier to specific attribute.

### JSON Schema
```js
{
  "type": "collectorsalbum:attribute", // Identifier
  "attribute": "minecraft:generic.max_health", // The targetted attribute identifier
  "modifier": {
    "id": "namespace:my_custom_modifier", // Modifier identifier, defined by you
    "amount": 10, // Attribute modifier amount to be applied
    "operation": "add_value" // Mathematical operation for the amount field - one of "add_value", "add_multiplied_base" or "add_multiplied_total"
  },
  "label": { // custom text component
    "translate": "my.localization.key" // translation key to be used
  },
  "contextual": false // works only in conjuction with translatable labels, adds modifier value as translation argument
}
```
</details>

<details>
<summary><h2>None</h2></summary>

**Identifier:** `collectorsalbum:none` <br>
Empty attribute implementation. Can be used to overwrite and disable logic of some existing bonus

### JSON Schema
```js
{
  "type": "collectorsalbum:none", // Identifier
}
```
</details>

<details>
<summary><h2>List</h2></summary>

**Identifier:** `collectorsalbum:list` <br>
Allows you to combine multiple attributes into one and apply each of them

### JSON Schema
```js
{
  "type": "collectorsalbum:list", // Identifier
  "items": [ // Bonuses which should be applied under this bonus group
    {
      "type": "collectorsalbum:effect" // First nested item. Use any from the available bonus types and do not forget to fill all necessary attributes
      ...
    }
  ]
}
```
</details>

<details>
<summary><h2>Album Point Filter</h2></summary>

**Identifier:** `collectorsalbum:album_point_filter` <br>
Filter which works based on total amount of points within active album

### JSON Schema
```js
{
  "type": "collectorsalbum:album_point_filter", // Identifier
  "filter": {
    "min": 1 // Min required point count
    "max": 1000 // Max required point count
  },
  "item": {
    "type": "collectorsalbum:effect" // The nested bonus
  }
}
```
</details>

<details>
<summary><h2>First Applicable Filter</h2></summary>

**Identifier:** `collectorsalbum:first_applicable` <br>
Similar to list with only difference being that only first valid bonus within list is applied. So for example when you have 3 bonuses with total album point filters where first filter condition not being fullfilled while the remainig 2 filters can be applied, only the second bonus from list will be applied

### JSON Schema
```js
{
  "type": "collectorsalbum:first_applicable", // Identifier
  "items": [ // Bonuses which should be applied under this bonus group
    {
      "type": "collectorsalbum:effect" // First nested item. Use any from the available bonus types and do not forget to fill all necessary attributes
      ...
    }
  ]
}
```
</details>

<details>
<summary><h2>Category filter</h2></summary>

**Identifier:** `collectorsalbum:category_cards` <br>
Filter applied on specific category. Allows filtering on single cards by their rarities, numbers or points. Also allows filtering on entire category for total card count within the category.

### JSON Schema
```js
{
  "type": "collectorsalbum:category_cards", // Identifier
  "category": "collectorsalbum:nature", // Target category identifier
  "filter": { // The applied filter. Default is no filter, this field is optional
    "rarities": ["MYTHICAL"], // List of allowed rarities to be counted
    "cards": { // Filter for card count within category. Optional
      "min": 30,
      "max": 30
    },
    "points": { // Filter for single card point value. Optional
      "min": 30,
      "max": 30
    },
    "numbers": { // Filter for specific card numbers. Optional
      "min": 30,
      "max": 30
    },
    "categoryPoints": { // Since 2.4.0. Filter for card points accumulated within the category
      "min": 10,
      "max": 20
    }
  },
  "item": {
    "type": "collectorsalbum:effect" // The bonus definition which should be applied when all filter conditions are passed
  }
}
```
</details>

## Example implementation
[Speed III bonus for 16 cards in category](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/dyes_addon/data/dyes/album/bonus/dyes_speed.json)