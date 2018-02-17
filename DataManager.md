The DataManager object is used to get entities, like SRPlayers or a Squad. It should also be used to create new data objects, such as hangars and ships. When defining a new entity, a #from() function should be defined which corresponds to the DataManager function.

## Special Data Caching Cases
By default for entities, whenever a request for an entity is made the first time it will query the SQLite database and cache that data afterwards. For certain entities which are needed passively, there are exceptions.
### SRPlayer
When a player joins, their data is cached, and on quit the data is saved and removed from the cache. When a player is requested when they are offline (either by UUID or username) the data is cached, and saved/removed 10 minutes afterwards.

### Planet
All planets are loaded on startup, as their locations will be needed passively for space travel, and for expiry times.
World data is loaded lazily, so it won't be loaded by Bukkit until a player has attempted to spawn in.
### Hangars & Ships
When a planet's world is loaded, all Hangar and ship data is loaded. As well as being loaded into the cache, schematics are also pasted in the world at this time.
### Squads
All squads are loaded into memory, along with every member's UUID. The members: List<SRPlayer> is loaded lazily, loading every non-cached player into memory. 