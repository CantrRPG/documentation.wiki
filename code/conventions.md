# Introduction
It's not about [coding style](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) in our PHP code, but rather about idioms and standard way to do certain things correctly in the Cantr code.

More of similar tips can be found here: http://forum.cantr.org/viewtopic.php?f=7&t=25154

# Exceptions
We use many exceptions and they are generally preferable over return-values in situations when exception should result in in-game error message. It means in-game error message is considered exceptional situation.
Every object representing database entity can throw InvalidArgumentException.

Correct code sample:

```php
try {
  $object = Object::loadById($objectId);
} catch (InvalidArgumentException $e) {
  Error::throwRedirectTag("char.inventory", "too_far_away");
}
```

# Getting POST and GET parameters
We don't see a difference between POST and GET parameters, they are all taken from $_REQUEST superglobal.
To access a specific variable, `HTTPContext` helper class should be used. It takes the variable value and (optional) default value if this variable doesn't exist.
It should be used especially for integers.
It shouldn't be used for strings, because `HTTPContext::getString` returns SQL-escaped string. It shouldn't be done so early.
Escaping (to prevent SQL injection) should be done as late as possible for old DB access layer or not at all for new DB API (because there we have prepared statements, which do the same thing better). For strings use plain `$_REQUEST['paramname']`;

# In-game errors
To show an ugly red bar on top of the page (for normal requests) or small red popup (in case of AJAX requests) you need to call function `Error::throwRedirectTag`.
It takes two parameters:

 - page to which player should be redirected to (use "char.events" for in-character pages and "player" for all pages accessible after logging in) - it's ignored for errors in AJAX calls
 - error tag - which tag from translations database should be displayed to the player. All error tags should have an "error_" prefix

When you want to pass any parameters to translation engine, then use Error::throwRedirect function instead:
e.g. `Error::throwRedirect("char.buildings", "<CANTR REPLACE NAME=error_vehicle_disassembling_lack_tools TOOLS=$lackingToolsStr>");`
Error functions never return, so you may treat them just like exit().

# ORM objects
Objects representing entities in the database shouldn't automatically execute SQL query to update it. Animal-related classes are examples how not to do it.<br />
It should be done explicitly by calling `saveInDb()` method. When entity holds other entity as a reference then dependency's `saveInDb()` should be called in parent `saveInDb()` method.

# Transactions
We use transactions very rarely - only for critical actions like docking. It's one of things that need to be done some day. Cantr for a decade was using a non-transactional database and it survived ;)
When attempting to make everything transactional please make sure it doesn't decrease overall performance and that dropping/taking code still works well.
It may sound strange, but I've tried to run taking/dropping code in a transaction with the highest isolation level and it was still possible to clone raw materials when querying server using an infinite loop of CURL requests.
Multiple piles were created and more added than removed. Currently we use a non-transactional sequential code that first removes materials and then adds them somewhere else.
It works well except the situations when player tries to cheat - then it can steal some raw materials from player. ;D

# Namespaces
We don't use namespaces, because Cantr codebase is small and we hope dependencies do use them. But we'll need to adapt to PSR-4 some day.

# index.php
All requests should go through index.php (for normal calls) or liteindex.php (for character-specific AJAX calls). Both have a big switch-case which selects a proper page file and includes it.
Every page can be a normal page (display something in the browser) or action (perform some action and redirect to a standard page). The decision is usually made by value of  $data variable, but not always, so it can't be assumed as always working solution.
In the future, $data should be the only way to distinguish standard pages and actions to be able to replace switch-case with an array where key is page name and value is tuple for standard page file and action file.

# File naming conventions
All PHP files except index.php and liteindex.php are included by others, so file name should never contain ".inc." infix.
All standard pages (the ones that result in displaying some smarty template) should be kept in lib/ (or its subdirectory) and use "page.XXX.php" naming convention. Action associated with this standard page should use "action.XXX.php" naming convention.

# Register globals
It was great to say we have removed ugly requirement of register_globals from the code but it's not true. `urlencoding.inc.php` contains register_globals emulation:
```php
$info = array_merge($info, $_REQUEST);
foreach ($info as $key => $value) {
    $GLOBALS[$key] = $value;
    $_REQUEST[$key] = $value;
    $_GET[$key] = $value;
    $_POST[$key] = $value;
  }
```

Even though I'm pretty sure it's not needed, it wasn't able to prove there is absolutely no such situation when variable-polluting global namespace is needed. It needs to be tested and then removed.

# URL encryption
It was introduced when Cantr was full of holes that allowed to perform SQL injection by GET parameters. People were using software automatically trying SQLI for every GET variable it notices. I'm almost sure that now everything is well escaped, but you can never be completely sure... unless you'll convert whole database interaction to use new DB access layer with prepared statements.

# Constants
All constants like PlayerConstants are located in lib/constants/PlayerConstants.php
