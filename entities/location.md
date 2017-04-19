# General

Every location in Cantr is represented by a row in the `locations` table.
Every character must always be in a location (exception: the character traveling by foot, it is then in location 0).

# Proximity/distance between characters/objects

 - strict proximity - being in exactly the same location
 - weak proximity - being in exactly the same location, or a location being one level "up" or "down" in the location hierarchy

Of course it works completely different on roads, which is bad. Weak proximity on roads is true when the character is on exactly the same road as another character and the distance (difference of travel progress) between them is small enough.

# Region
Every location except center locations (outside - type: 1) and traveling/sailing ships have some parent location, which is specified in `locations`.`region`. When a vehicle is traveling its parent location is 0.

**BEWARE! When a location is a center location, its value of `region` specifies in which region is it. It's not 0 even though it should be.**

# Locations persistence
Locations should NEVER be deleted from the database. When you want to remove a location from the game, please use the `Location::remove()` method. It'll make location expired so it won't be visible on the map, but it will still exist in the database. It's absolutely necessary, because persistent texts like project names can contain references to location of specific ID e.g. `picking lock to <CANTR LOCNAME ID=111>`. It also means you can use `<CANTR LOCNAME>` freely not only in events, but in persistent texts too.

# Location types
Location can have 4 types:

1. center location
2. building
3. land vehicle/ship docked to land or other ship
4. subfield was planned as something like sublocation of a center location - should never be used
5. sailing ship

When you have a sloop docked to sailing raker (type: 5), then sloops' type is 3, not 5.

It's ok to change the type of a location. For example it happens when destroying a building into ruins.

The subtype of a location is stored in the `area` column  (to make it less clear :P). This means the area type (see `areatypes` table in the db) for center locations, while it means "objecttype id' (which is building/vehicle type) for all the other. So, as you can see, vehicle type properties are stored in the same place as properties of object types. It's really nice. It's sad that area types aren't stored in `objecttypes` too.
