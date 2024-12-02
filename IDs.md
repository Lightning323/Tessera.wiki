# [How does Minecraft handle IDs?](https://minecraft.fandom.com/wiki/Java_Edition_data_values)
Biomes, effects, particles, potions, enchantments, blocks, entities, and items all have string ids.
Blocks can have the same string IDS as items or as entities, because its all the context of where those IDS are used
 
# XBuilders Item Id format
Items use string IDS: 
`xbuilders:item_id`


# XBuilders Block and Entity ID

While Minecraft uses string IDs for blocks and entities, Xbuilders uses numerical IDs. These numerical IDS are of type short (-32,000 to 32,000) Meaning that we essentially get 64,000 unique blocks and entities.

# XBuilders Block / Entity Aliases
Since xbuilders has numerical ids for blocks and entities (for memory and disk space efficiency) blocks and entities need aliases. Alternate string ids that must be unique within themselves but can be have the same values as corresponding items blocks or entities
Its all about the context. Even with numerical IDS they could be equal to each other between blocks and entities

The alias format is exactly the same as Item IDs. We dont have to worry about conflicts between blocks entities and items because the context of where they are used should properly ensure that a block ID for instance does not get confused with an Item ID.

Alisses are useful when you want to know what entity/block is used without checking to see what the numerical ID is referring to
. This makes aliases better for json, because they are more human readable
