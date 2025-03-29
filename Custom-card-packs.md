# How to convert any item to card pack
Since `2.2.0` version any item can be used as a card pack - all you have to set is path to custom pack loot table. This is done using [Item Data Components](https://minecraft.wiki/w/Data_component_format).

This again requires you to use some existing items, but if you want to add completely new item, you can do so via [KubeJS](https://kubejs.com/wiki/tutorials/item-registry) and then use the new item as a pack.

## Component information
ID: `collectorsalbum:pack_drops_table`
Value: ResourceLocation (`<namespace>:<path>`)

So for example if you define new [Pack Loot Table](https://github.com/T-T-Team/CollectorsAlbum/wiki/Pack-loot-tables) on path `data/collectorsalbum/album/packs/my_new_pack.json` the component value will have to be set to `collectorsalbum:my_new_pack`. Setting incorrect pack path will result in no item being dropped!