# General
Almost every thing the game is an object visible for characters. Objects are stored in table `objects`.

**DISCLAIMER**
If you are familiar with Java or something like that, then you probably know that class `Object` there is a special type from which all other classes descend. It's not like that in PHP and "object" is not a reserved word (UPDATE: not until PHP7), so "Object" is the name of Cantr class whose instances are mapping rows from the `objects` table. To keep things clear, instances of `Object` class will always be called "instances" not "objects". When I say "object" then I'm thinking about game entity.

Every object in the game can be located in one of three types of places:

 - **on the ground** (in location)
 - in the **inventory of a living or dead** [e.g. worn clothes] character
 - **in other object**, which is usually - but not necessarily - a storage.

Columns in `objects` table that manage position of an item are called:

 - person
 - location
 - attached

There should be at most one positive number among them. If all are 0 or negative, that probably means the objects was removed from the game (see more in [object persistence](#object-persistence) section). If a number is negative, then after multiplying by (-1) you get the last location of the object before it got removed (expired).
It's theoretically possible to make an object that is at the same time in the inventory and on the ground, but the whole game code assumes it never happens and something like that should be considered a very serious bug.

# Object display/translations
Class `ObjectView` is a decorator of instances of Object responsible for displaying short ("some wood") or long ("100 grams of wood") name, as well as returning the array with object buttons data.

To show object name somewhere in the code, you can use special translation tag: "<CANTR OBJNAME ID=$id TYPE=$type>", which displays visible name of object with specified $id. You can decide whether you want to use short or long object name by setting $type parameter. When $type is 1 then it's short name, when 0 then it's a long name. If you omit "TYPE=$type" part, then long name is used.

Example:
`<CANTR OBJNAME ID=12312 TYPE=1>` will show short description of object with id 12312.
You are free to use this tag anywhere in the user interface or events, but you should avoid it in long-lasting text holders like project names etc.

Data about objects is not persistent, so it can disappear in the future and there's no data about type of the object for given id, so all that people will see will be "(item is missing)" text.

Please note that "long name" taken from `<CANTR OBJNAME ID=>` tag is not always the same as long name returned by `ObjectView::show()`. It's true at least for now but may change in the future. If you want the name with all the details, then use `ObjectView::show()`, like it's done for all objects shown in inventory/on the ground/in the storages.

If you want to place object type name in some long-lasting place, like project name, then store unique_name of its type. Then it can be used in other translation tag like that: `<CANTR REPLACE NAME=item_{$uniqueName}_o>`. It's guaranteed that such tag exists for every existing type, so it's safe. Unfortunately it can't hold any object-specific things (like a title) so you have to find a way to keep them on your own (see how it's done for note titles in "pointat" or "take" actions).

# Objects persistence
Objects in the database should always be assumed as not persistent. That means, you should always think they can be removed from the database at some time in the future. There are no exceptions here, even if object cannot be disassembled or decay, even if it's an uneditable note.

Objects removed from the game (e.g. disassembled or used resources) aren't deleted from the db immediately, because some of that data may be needed by already existing events seen by the people. (`<CANTR OBJNAME ID=>` tag).
Object data is removed at least 7 days after disappearing from the game.

To remove object from the game, use `Object::remove()` method. All portable objects kept inside are thrown outside before disappearing, so it's safe to use it even for storages.

If you just want to remove the object, possibly with all its contents, then use `Object::annihilate()` method.
When object is removed from the game, then value of `expired_date` is set to a non-zero int (which stores the date in the database format) and object's position related columns (location, person, attached) are multiplied by -1, so none of them is positive. It means the object is no longer accessible for anybody in the game. Such objects are completely removed from the database after 7 days, so it's after all events referring to them are gone.

# Object types
Every object must have its type, being defined in `objecttypes` table. Type specifies general name of an object (based on type's `unique_name`), allowed actions (buttons), build requirements, special object properties and rules (e.g. being a storage) and so on.
It is guaranteed that there always exists a tag "item_{$uniqueName}_o", e.g. for any existing object with unique_name "hammer" there must be tag "item_hammer_o", which specifies the most basic name of an item.

# Object setting

1. Portable (a.k.a. normal)
2. Quantity (currently can be only resources and coins)
3. Fixed (e.g. machines)
4. Heavy (just like fixed, but draggable) - not yet supported
