Card packs are used to obtain various collectible cards. There are 3 types of card packs:
- Normal
- Repacked - obtained from card repacking, drops lower amount of cards
- Custom - by default does not drop any cards, can be used to set custom loot tables

# Custom card pack loot tables
Unlike `Custom` packs the `Normal` and `Repacked` card packs have already built in loot tables so these packs can be used immediately. However you may be interested in setting custom loot tables for these packs. See [this subsection of step-by-step guide](https://github.com/T-T-Team/CollectorsAlbum/wiki/Custom-addon-%E2%80%90-Step-by-step#custom-card-pack) for more details

# Data path
`/data/<namespace>/album/cards`

# Loot table drop types
Drop generation utilizes custom subsystem which has defined drop provider types [HERE](https://github.com/T-T-Team/CollectorsAlbum/wiki/Item-drops)

# Example implementation
[Custom card pack](https://github.com/T-T-Team/CollectorsAlbum-ExampleAddon/blob/main/dyes_addon/data/dyes/album/packs/dyes_drops.json)
