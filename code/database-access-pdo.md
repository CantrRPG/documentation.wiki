# Introduction
Cantr database uses two database access layers: an old (`mysql_` based) and a new (`PDO` based). The old one can be recognized by `do_query` and `do_scalar` global functions. It's all going to be replaced some day, but it's not easy.

The new one is better, as it allows prepared statements (which you should always use) and is object-based, so it doesn't have to rely on global state.
First of all it's good to read some PDO tutorial, this one explains the basics: http://php.net/manual/en/pdo.prepared-statements.php but something more thorough would be better.
The thing we use is our custom PDO-based wrapper called `Db` (`lib/classes/database/Db.php`) which also makes use of a custom `DbStatement` class. All the methods of PDO and `PDOStatement` can be used in a normal way.

# Instantiation
You doesn't have to instantiate `Db` yourself. It's not necessary to to have more than one connection per database in one request. There's a pool of lazy-loaded databases which can be retrieved using Db::get() method. You usually don't need to pass any parameters to get server's default database. If you need some specific database, for example access db of Intro server when being on Main server, then you need to do something like `Db::get("intro")`. Use this parameter only when you know what you are doing, because in such situation database can be missing.

# Querying
To have access to Db object in a class, it's preferable to pass them as constructor's parameter. This way it's easier to use one or another:

```php
class CharacterCreator
{
...
  private function __construct($player, $playerId, Db $db)
  {
   ...
  }
}
```

But it's not obligatory if you know this class will never be used to access a different database (currently the only situation is cooperation of Main and Intro servers).
`CharacterCreator` is a good example btw, so you may look into it.

To execute a query you first need to prepare a statement, which is a template of a query. Then it's necessary to bind some value with a placeholder.
There come a few helper methods to make sure the correct variable type is used (bindInt, bindStr, bindFloat, bindBool). They are preferred over standard bindParam/bindValue methods or execute's parameter list.
Then the query needs to be executed to get the result from the database. To do so, there are two methods: `execute()` or a helper method called `executeScalar()`.
`execute()` queries the database so you can get the results using `fetchAll()`. Our PDO handler is configured so `fetchAll()` returns an array of stdClass objects. `executeScalar()` works just like `do_scalar` - returns the first column from the first row (or NULL if no rows), so it's handy to get a single value, like in the example below:
```php
$stm = $this->db->prepare("SELECT use_density_spawning AS uds FROM languages WHERE id = :language LIMIT 1");
$stm->bindInt("language", $language);
$useDensitySpawning = $stm->executeScalar();
```

**Warning! When something goes wrong (the query string is incorrect or arguments are missing) then the query will fail and throw an exception.**

It's generally not necessary to catch PDOException every query, because it's Cantr Xd and details about the failed query are already logged.
However if you try catching, then there's no way to foresee if it's prepare() or execute() going to throw an exception, so try block needs to capture both.

If you have some experience with PDO, then you probably know that prepared statements with list of arguments are hard to do. There can't be a "bindList" method, because MySQL allows to bind just single values.
You may want to do something like that:
```php
$stm = $db->prepare("SELECT COUNT(*) FROM objects WHERE id IN (" . implode(", ", $objectIds) . ") AND attached = :storageId");
```

**DON'T DO IT!!! It makes code vulnerable to SQLInjection.**

So what to do? The first idea is to validate the input or escape all the values in the list (for example using intval()). But it doesn't look so cool, so the second option is to use a helper method which will do it for you.

Consider:
```php
$stm = $db->prepareWithIntList("SELECT COUNT(*) FROM objects WHERE id IN (:ids) AND attached = :storageId", ["ids" => $objectIds]);
```

That looks much better. The special methods `prepareWithList` and `prepareWithIntList` have a second argument which is a list of key-value pairs where key is a name of placeholder and value is list. The contents of the list are automatically escaped and internally interporated into the query before it's sent to MySQL. It's our custom addition, because we often have to deal with variable-length id lists.

