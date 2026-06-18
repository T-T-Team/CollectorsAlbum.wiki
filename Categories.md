Categories are used to group specific cards together - for example mob related cards, tool related cards and apply various bonuses based on total collected cards within your album.

# Data path
`/data/<namespace>/album/categories/`

# JSON Structure
```js
{
  "type": "collectorsalbum:category", // Card category identifier, currently there is only single implementation supported
  "id": "my_addon:my_category", // Custom category identifier, can be anything
  "cards": [
    // Collection of cards to be linked into this category by cards IDs
    "my_addon:card1",
    "my_addon:card2"
  ],
  "displayAttributes": {
    "name": "My Custom Category", // Name for your custom category
    "translate": false, // Whether the name attribute should be used as translation key
    "pageOrder": 450, // Ordering of this category - default categories are between 100-500
    "color": "red" // Color used for this category. Supports both hex codes (#FF0000) or common minecraft color codes such as "red", "green"
  },
  "template": {
    "backgroundTexture": { // The album category background texture settings
      "resource": "collectorsalbum:textures/ui/album_category.png", // Texture path
      "imageWidth": 256, // Width of rendered texture
      "imageHeight": 256, // Height of rendered texture
      "u": 0, // X offset of rendered texture
      "v": 0, // Y offset of rendered texture
      "textureWidth": 256, // Total texture file width
      "textureHeight": 256 // Total texture file height
    },
    "slotTexture": { // The album category slot texture settings
      "resource": "collectorsalbum:textures/ui/album_slot.png", // Texture path
      "imageWidth": 18, // Width of rendered texture
      "imageHeight": 18, // Height of rendered texture
      "u": 0, // X offset of rendered texture
      "v": 0, // Y offset of rendered texture
      "textureWidth": 18, // Total texture file width
      "textureHeight": 18 // Total texture file height
    },
    "bookImageHeight": 180, // Total height of the book texture without attached inventory slots. Used for bookmark positions
    "renderSlots": true, // Whether slot textures should be rendered
    "renderSlotCardNumbers": true, // Whether card numbers should be rendered within slots
    "cardNumberPrefix": "#", // since 2.3.0, allows you to customize card number prefix displayed in album
    "slotCardNumberColor": "#7B5C4C", // Card number color in slots. This field also accepts decimal color - "slotCardNumberColor": 8084556
    "bookmarkItem": "minecraft:apple", // Which item should be displayed as bookmark icon - when not defined, no bookmark is created
    "slotPositions": {
      "xAlbumSlotStart": 25, // X offset for slots on album page
      "yAlbumSlotStart": 19, // Y offset for slots on album page
      "xSlotSpacing": 30, // Spacing between slots on X axis
      "ySlotSpacing": 30, // Spacing between slots on Y axis
      "xPlayerSlotStart": 47, // X position of player inventory
      "yPlayerSlotStart": 173, // Y position of player inventory
      "pageWidth": 128, // Single page width - for image with 2 pages and total width of 256 this attribute will be set to 128
      "columns": 3, // Amount of card columns per page
      "rows": 5 // Amount of card rows per page
    }
  }
}
```

# Examples
[Custom category](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/dyes_addon/data/dyes/album/categories/dyes.json)