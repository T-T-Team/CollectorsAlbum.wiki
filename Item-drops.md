Item drop providers define which items under can be dropped under specific conditions. This subsystem is used by Card packs and Mob drops.

# Drop provider types

<details>
<summary><h2>ItemStack</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:item</code><br>
Creates new ItemStack instance and drops it. Allows configuration of itemStack size or custom data components.

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:item", // Identifier
  "itemStack": {
    "id": "minecraft:apple", // Item ID
    "count": 1, // itemstack size. Default 1
    "components": {} // custom datacomponent map. Default empty
  }
}
```
</details>

<details>
<summary><h2>Tag</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:tag</code><br>
Drops random item from provided tag.

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:tag", // Identifier
  "tag": "collectorsalbum:cards/common", // The tag identifier
  "count": 1 // Item stack size, default 1
}
```
</details>

<details>
<summary><h2>Empty</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:none</code><br>
Empty drop provider, does not generate any item. Can be used to override existing drop providers to disable their drops.

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:none", // Identifier
}
```
</details>

<details>
<summary><h2>Repeated drops</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:repeated</code><br>
Generates the nested drop provider multiple times. Used for example to obtain 5 cards from single tag.

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:repeated", // Identifier
  "times": 3, // How many drops should be generated
  "item": {
    "type": "..." // Nested item drop provider to be generated multiple times
  }
}
```
</details>

<details>
<summary><h2>Weighted</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:weighted_select</code><br>

Selects random item from list based on the item weight. Drop chance calculation formula: <br>
`Chance = N / M * 100`<br>
Where `N` is your item's weight and `M` is total weight of all items within the list (including the tested item)

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:weighted_select", // Identifier
  "value": {
    "items": [ // List of weighted entries
      {
        "weight": 1, // This item's weight
        "item": {
          "type": "collectorsalbum:item" // The nested item provider associated with this weighted entry
        }
      }
    ],
    "defaultValue": { // Optional
      "type": "collectorsalbum:item" // Default value to be used when sum of all item weights is smaller or equal to 0
    }
  }
}
```
</details>

<details>
<summary><h2>List</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:list</code><br>
Allows you to group multiple drop providers into one - all sub items are processed and their items added into the resulting drop output.

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:list", // Identifier
  "items": [
    {
      "type": "collectorsalbum:item" // The nested item to be included in this group
    }
  ]
}
```
</details>

<details>
<summary><h2>Random List Item</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:random_item</code><br>
Picks random item provider from list and processes only the single item.

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:random_item", // Identifier
  "items": [
    {
      "type": "collectorsalbum:item" // The nested item to be included in random pool
    }
  ]
}
```
</details>

<details>
<summary><h2>Chance</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:random_chance</code><br>
Allows you to specify chance that the item provider will be processed. For example if you want something to drop only 10% of the times, you will specify drop chance of 0.1.

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:random_chance", // Identifier
  "chance": 0.5, // Chance of drop - 1.0 = 100%, 0.5 = 50%
  "item": {
    "type": "collectorsalbum:item" // The item provider to have specific chance of being processed
  }
}
```
</details>

<details>
<summary><h2>Drop Table Reference</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:reference</code><br>
Allows you to use drop provider from another file.

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:reference", // Identifier
  "reference": "collectorsalbum:other_table" // Resource identifier - for example file '/data/my_addon/album/packs/custom_pack.json' will have identifier 'my_addon:custom_pack'
}
```
</details>

<details>
<summary><h2>Entity Filter</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:entity_filter</code><br>
Checks that entity within operational context has specific tag. Applicable only for Mob drops!

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:entity_filter", // Identifier
  "filter": "collectorsalbum:monster", // The entity tag identifier
  "blacklist": false, // since 2.1.6, converts this filter to blacklist mode - entities defined in the tag won't drop
  "pass": {
    "type": "collectorsalbum:item" // Item drop provider to be used when entity HAS the specified tag
  },
  "fail": { // Optional
    "type": "collectorsalbum:item" // Item drop provider to be used when entity is NOT tagged by the specified tag
  }
}
```
</details>

<details>
<summary><h2>Monster Entity Filter</h2></summary>
<b>Identifier:</b> <code>collectorsalbum:monster_entity</code><br>
Specific filter implementation which checks entity implementation class. This case checks that entity is instance of Monster, which can be useful, as this class should be able to take most modded hostile entities without the need to add those entities into specific tags. Applicable only for Mob drops!

<h3>JSON Schema</h3>

```json
{
  "type": "collectorsalbum:monster_filter", // Identifier
  "pass": {
    "type": "collectorsalbum:item" // Item drop provider to be used when entity IS a Monster
  },
  "fail": { // Optional
    "type": "collectorsalbum:item" // Item drop provider to be used when entity IS NOT a Monster
  }
}
```
</details>