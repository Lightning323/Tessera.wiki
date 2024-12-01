# Binary JSON format (NBT data)
I am using smile format, in fasterXML, a good alternative is also [messagePack](https://msgpack.org/index.html)
	• https://github.com/FasterXML/jackson-dataformats-binary
	• https://github.com/FasterXML/jackson-dataformats-binary/tree/2.19/smile

# Block breaking
There is one default break method. In freeplay, the break speed is instant. In adventure, it takes time to break blocks.
Every item has mining speed multiplier

# Inventory/ game saving
	• All saving and loading of information in the world can happen in one single place 
		We can use arrays of runnables
			§ WorldsaveEvent(interval, load event, save event)?
			§ Loading can happen whenever a new one is added, as long as the loading happens after the world is loaded 
	• All information about the world, is saved in world.json
	• All information about the player in the world is saved in player.json
		The player world data is saved by taking the player data and saving it to a custom json
		Player world data is saved in the player itself. we don’t need a json adapter or A new class to hold this data
			§ Player position 
			§ # 

# Inventory 
		We can have 2 methods. One that saves relavant data to world folder and one that loads it on game startup
	• If another program wants to inject data relavent for the player or world, they could either 
		Save/load a separate file in the same event as player and world are saved/loaded (As callbacks )
		Add additional json elements to the player file when it is saving/loading (also callbacks )
	• user information pertaining to the player (skin, name, etc) is stored separately, and is used for multiplayer, accounts and customization 
Entities
	• Some information about entities are shared across a class of entities
		○ Just have one fox instead of a different fox for every skin color.
		○ The one fox class contains the textures of all the colors (static), and its color is stored as binary data
	• Have an entity registry
		○ Hashmap of  numerical ID -> supplier of entity
	• Try requiring initialization bytes in entity constructor
Items are stored as java classes or JSON
	• They can be generated programmatically at first but should ultimately be hardcoded and not generated
	• There is an item registry of string ID -> item
	• Classes contain:
		○ String id
		○ Name
		○ 1 icon
		○ Click actions
		○ Tags
		○ Group id
		○ Max Durability
		○ Max stack size ( signed byte)
	• Block items are extensions of the item class that can generate the icon when the item has been initialized
Item UI
	• There is an item grid ui element that can have items dropped to / from any tile
		○ You can specify the size
		○ You can specify if items can be dragged to it
	• Item stacks and items can be dragged around the screen, and such behavior is handled by the engine UI
	• Any ingame process (blocks, items, etc) can open up a custom UI