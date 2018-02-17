The Ship class represents a player's ship. The same object is used when the ship is in hangar, traveling in space, and when in a battle. Each ship has a one-one relationship with a Hangar object. Both use the same Size enum. 

## Parts
Ship-specific part data is saved as YAML in the ship's data folder (see DataFolders), tied to a Hull/Engine class. At the moment, the hull only tracks the amount of turrets that have been unlocked, with the engine being basically blank, but leaving space for improvement later.

You can get a ship's part's data using `Ship#getHullData()`, with the engine function being similar. Any modifications made to data will need to be set again.
```Kotlin
val hullData = ship.getHullData(Hull.get("scout")) //Get the "scout" hull
hullData.unlockedTurrets //-> The amount of turrets the player has unlocked
hullData.unlockedTurrets = 10
ship.setHullData(hullData.hull, hullData) //Set the updated data
````

## Building a schematic
A schematic is built by combining the set Engine and Hull, and using the offsets defined as vectors in each class. Process for one engine:
```
Hull engineOne vector: 5, 0, 2 (+5 blocks x, +2 z)
Engine hullLink vector: -3, 0, 0 (-3 blocks x)
```

The engine's offset location is set to the hull's first engine offset position.