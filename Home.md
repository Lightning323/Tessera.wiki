# Welcome to the Xbuilders wiki!

Here we discuss the structure of the project and how every piece of the code is designed.

# Overview
# Binary JSON format (NBT data)
Minecraft uses NBT (binary) data as a special format that can store anything in byte format. In this game the "NBT" data format if you will is actually an open source binary JSON format known as ["Smile" using fasterXML](https://github.com/FasterXML/smile-format-specification)
* https://github.com/FasterXML/jackson-dataformats-binary
* https://github.com/FasterXML/jackson-dataformats-binary/tree/2.19/smile

# Block breaking
There is one default break method. In free play, the break speed is instant. In adventure, it takes time to break blocks.
Every item has mining speed multiplier

# Inventory/ game saving
All saving and loading of information in the world happens in one single place. This information includes, player inventory, world seed, chunks, and more.
* All information about the world, is saved in world.json
* All information about the player in the world is saved in player.json

# Entities

# Item
An item can place a block or entity or do its own thing when the user left or right clicks.
A few properties of the item:
* String id
* Title
* icon
* Click actions
* A list of Tags
* Max Durability
* Max stack size

# UI
## UI for item stacks and item grids
* There is an item window UI element that can have items dropped to / from any tile
* Any in game process (blocks, items, etc.) can open up a custom UI