Mob drops are used to obtain custom card packs as kill rewards from various mobs. By default all Monster mobs have configurable chance to drop any Normal card pack.

There can be infinitely many custom mob drop loot pools, but once first item is actually dropped, processing of further drops is stopped. It means that if you create loot table with 100% drop rate, no other loot tables will even attempt to drop item (unless these are processed first).

Custom mob drops can be useful when you have custom card pack which wou want to drop from mobs.

# Data path
`/data/<namespace>/album/mobs/`

# Loot table drop types
Drop generation utilizes custom subsystem which has defined drop provider types [HERE](https://github.com/T-T-Team/CollectorsAlbum/wiki/Item-drops)

# Example
[Custom pack with new loot table and name](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/dyes_addon/data/dyes/album/mobs/dye_pack.json)