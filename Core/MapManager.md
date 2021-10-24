# Description
- Uses minecraft heads to store NBT json data related to the map and then parsed when map is loaded
- All heads with a root json key of `Solaris` will be wiped regardless of the content on scene/map load
- Keeps track of available [[GameObject]]s in a list (can only add and read with API) `MapParser.addMapObject(...Custom MapObject)`
- A global head is placed at (x 0 y 256 z 0). This contains the locations of each MapObject head and some additional meta data (maybe)
	- This is to save having to search through every block to find heads
	- Downside to this is not being able to create maps without the plugin running
	- Global head data is refreshed on export `/map export` (MAYBE)
		- OR DATA is refreshed whenever a MapObject is destroyed/placed
		- Might give the option to brute force and cache head locations
- Keeps track of available [[GameObject]]s in a list (can only add and read with API) `MapParser.addMapObject(...Custom MapObject)`
- [[GameObject]] heads will have hologram names above them
- [[GameObject]] heads are indestructable by hand once placed
- [[GameObject]] heads can be right clicked in order to:
	-  tinker properties tagged with `@GameProperty`
	-  change their name
	-  remove them
# Uses
- Setting trigger zones
- Prevent players from entering/exiting areas
- Chests with randomized content
- Blocks that move
- Mob Spawners
- Teleport points
# Commands
- Use  `/map object get <MapObject>` to easily place MapObject heads
	- `/map object get` to view all available heads (chest view)
- Use  `/map object remove <MapObject>`
	- `/map object remove` to view all heads in the current map (chest view)
- Use a `/map region get <regionName>` to receive a region setter. left click once sets 1st position, left clicking again sets 2nd position.
	- `/map region get` to view all available regions (chest view)
- `/map preview` takes the current scene/map and runs it as if it was in-game
- `/map toggleRegions` hides/shows all regions (which would be previewed using particles)
- `/map cache <radius>` finds solaris heads and refreshes data on the global head

# Methods
- addMapObject(MapObject)