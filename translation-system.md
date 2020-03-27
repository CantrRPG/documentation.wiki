See [this page](https://forum.cantr.org/viewtopic.php?p=356172#p356172) for some guidance on translations.

# Language tags
A language tag is a unique identifier for a text on Cantr's website (or used in emails, etc.). Language tags are written in English with underscores instead of spaces (like variables). Example: button_create

# Smarty templates
In Smarty templates, which is usually where language tags should be used, language tags are specified as such:
[$button_create]
When these templates are processed, the language tags will be replaced by the text of the correct language from the database.

## Reload a template after a change in a translation
To generate the html of a template for each language (allowing it to be viewed on the website), go to "Manage templates" at the bottom of your player page, and then click to rebuild the template of the page you are testing. You can also rebuild all templates, though it takes longer.

See also https://gitlab.com/cantr/game/-/wikis/code/translation-system for more details on how the system works.