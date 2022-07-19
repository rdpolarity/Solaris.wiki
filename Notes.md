# Global State
A global state is when a class is present in all maps, it needs to
- Instantiate itself on the map it's placed on
- Check for a flag (eg. doNotKillOnMapChange) and prevent killing when changing maps
- It will NOT instantiate itself on other maps

# GameObject / Behvariour class
- Create interfaces for common events eg. Player break block... only register those events if class method is overridden (using class path analysis)

# GameObject by reference
Behaviors may pass a @GameProperty that is a requesting reference to another GameObject or its Behaviour.
- Option to set a reference in GUI
- GameObject type will filter by all GameObjects in the Map
- A subtype of GameObject will filter by that type
- (optional) GameBehaviour will require selecting a GameObject with a GameBehaviour of x subtype

# Locationless GameObjects...
Might allow this... need to consider a good usecase


