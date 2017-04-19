# Why custom i18n?
Translation system allows to run the game in different languages, based on character's or player's language.

It's pretty complicated and its requirements to use custom way of displaying objects, locations and characters make it impossible to just use some already existing library. It's also very, very old, so most likely there was no good alternatives when it was created.

The translation system is based on the idea of **tags**: the tag is alphanumeric (a-zA-Z0-9_) identifier of the text stored in the database in the specified language.

The simplest way to use a tag is to echo text `<CANTR REPLACE NAME=some_tag>`. It's HTML-like tag which is then replaced by the tag contents for tag "some_tag" from the database. The target language is read from the context (it's usually character's language) and if there is no translation for the target language, then English text is used.

There are a few important things which make our translation engine more powerful than most of the others:

 - it's possible to interpolate variables into tags
 - it's possible to call tags inside of other tags (recursive)
 - tag contents are stored in the database, because they can be incrementally translated by a group of translators
 - there are some constructs which allow using special tags like:
    - `<CANTR OBJNAME ID=...>` to print object with specified ID
    - `<CANTR LOCNAME ID=...>` to print location name for location of specified ID (observer is guessed from the context - it's the character played by originator of the request)
    - `<CANTR LOCDESC ID=...>` to print name of type of location of specified ID e.g. "building", "hut" or "grassland"
    - `<CANTR CHARNAME ID=...>` to print name of character of specified ID (observer is guessed from the context)
      There are others but they should not be used.

Our engine look complicated, but at the same time it's very efficient: character name requests are cached, when you use "the normal way" then all the tags are retrieved from the database using just a single query.

# What does "the normal way" do?
It's something I've already mentioned before:
1. You echo some texts, display smarty template containing `<CANTR...` tags etc.
2. Just after finishing execution of the script, all the texts you issued to be shown in the browser are put into a big buffer.
3. Translation system issues a regexp to find all the `<CANTR...` tags and makes a list of required translations.
4. Now there go a few phrases of execution: first 'special constructs' are interpreted and replace the placeholders in the buffer. They usually result in creating some more `<CANTR REPLACE NAME=...>` tags, they are added to the translation queue
5. Then all `<CANTR REPLACE NAME=...>` tags are replaced with the suitable translation taken from the database. It's usually just a single query. Then HTML-tags in the buffer are replaced with translated text.
6. If replacement of these tags creates some new `<CANTR REPLACE NAME=...>` tags then go back to point 5.
7. All translations are complete, the text from the buffer is sent to the user's browser.

# Problems with escaping
Cute, isn't it? It's quite likely you already see a flaw in it: meaning of context of `<CANTR REPLACE NAME=...>` is unknown, as everything is just plaintext. So what happens when the buffer is like that:

> `<img src='book.png' title='<CANTR REPLACE NAME=book_image_title>'>click here!</a>`

And the text for book_image_title is:

> `Cantr's special book image`


Translation system doesn't see any problem, so it just replaces the tag with its contents, so we get broken result:

> `<img src='book.png' title='Cantr's special book image'>click here!</a>`

This unescaped apostrophe breaks the HTML and the title visible for the users is just "Cantr". Of course such problems can be much more dangerous.
There's no way to say to translation system that we want it escaped. Translation system is unable to guess it. We can't escape it manually in smarty, because rendering smarty template was done a long time ago!
The only solution is to manually call translation system to translate a single tag before we render smarty template. This way we'll have a translated tag contents in a variable which can be manipulated, encoded, stripped or escaped.

To call translation system the following code is used:
```php
$tag = new Tag("text to be interpeted <CANTR REPLACE NAME=item_broom_o> <CANTR CHARNAME ID=1>");
$translatedText = $tag->interpret();
```
A more fluent and attractive alternative is:
```php
$translatedText = TagBuilder::forText("<CANTR REPLACE NAME=item_broom_o> <CANTR CHARNAME ID=1>")->build()->interpret();
```

The important thing is: you don't specify a single tag name, you specify all the text (possibly containing many `<CANTR...` HTML tags).
Please note this way is much less efficient (because make batching impossible), so it should be done like that only when necessary.

# Providing parameters to tags
I've mentioned it's possible to set variables which are then be used to replace a placeholder in the tag's contents.

Let's imagine we have a tag **project_smelting_fueled** with contents:

> `Smelting <CANTR REPLACE NAME=raw_#RAW#> (<CANTR REPLACE NAME=raw_#FUEL#>)`

There are two placeholders for variables there: #RAW# and #FUEL#. Placeholders are always uppercase and always surrounded by # hashes.
To insert values for these variables you need to specify them in HTML-tag. Like that:

> `<CANTR REPLACE NAME=project_smelting_fueled RAW=iron FUEL=coal>`

Imortant thing is to notice that there are no apostrophes around variables and spaces in a variable are disallowed, because they are used as a separator.
If you need to insert value which can contain spaces (e.g. tag contents of previously interpreted tag), you can urlencode this value:

```php
$var = "I LIKE POTATOES!";
$var = urlencode($var);
echo "<CANTR REPLACE NAME=project_smelting_fueled RAW=iron FUEL=$var>";
```

This way variable FUEL will contain spaces and will be exactly: "I LIKE POTATEOS".
