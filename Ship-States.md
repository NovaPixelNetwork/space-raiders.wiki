The state of a ship is stored in-memory only. It provides a more convenient way to access data specific states of the ship and it's crew, for example you may want to get every player editing a ship while in it's hangar, or get the damaged status of certain parts of the ship during a battle. Every state extends ShipState, not to be confused with the enum Ship.State.

# ShipState (Base)
The class every state extends.
### **`fun getMembers(): List<SRPlayer>!`**
Returns a list of the players currently part of the ship.

# HangarState
The Hangar state is the default for ships when first loaded and will be the most used state. It represents in the ship while in a hangar, with any editor data needed.

### **`override fun getMembers(): List<SRPlayer>!`**
Returns a list of players editing the ship. Normally the only player that should be able to edit it is the owner, but in the future the owner will be able to allow other players to edit the ship.

# BattleState
The battle state is set when the ship starts a battle with an enemy ship. It keeps track of damaged blocks, hull radiation status, and hull/engine status. It also stores a list of the players currently in the ship, aswell as the ship that is being battled against. 

See the full BattleState page for more documentation on the battle state.

# TravelState
The travel state is active when the ship is in the "limbo" world, traveling in space via the 2D map. You can get the ship's current position in space aswell as a list of the members with this state.

### **`fun getSpaceLocation(): SpaceLocation!`**
Returns the current location in space.
### **`fun getDriver(): SRPlayer?`**
Returns the player currently controlling the ship, if any.

# PlanetState
The state when a ship is visiting another planet. Will also contain resource collection data in the future.

### **`fun getPlanet(): Planet!`**
Returns the current planet
