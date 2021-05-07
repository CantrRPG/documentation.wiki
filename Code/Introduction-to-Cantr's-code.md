# Coding and filename conventions  
See [conventions](conventions) for conventions for code variable names, error handling, file names, etc.  
PHP code is found at game/lib

# Interface
Cantr uses Smarty Templates. See an introduction here: https://www.smarty.net/docs/en/
For every page there is a file that starts with page, in the lib folder. Most are in the general folder, but there are some pages in subfolders of lib.
There are some pages which don't use Smarty templates yet. Preferably, these should be converted to use Smarty templates (instead of echo).

## Smarty templates
Smarty templates for pages are found at the game/tpl folder, ending in .tpl. Some of these are for whole pages (starting with page), whereas others are for reusable parts of pages, such as forms, (potentially header and footer), etc., which can be included in pages.
### index.tpl
You don't have to worry about including header and footer in pages, because this is done by index.tpl

## Using a Smarty Template for a page
In the .php file for a page, at the bottom of the page, use the $smarty-displayLang function. Here's an example:
`$smarty = new CantrSmarty;
$smarty->assign ("notes", $notes);
$smarty->assign ("object_id", $objectId);
$smarty->displayLang ("page.seal.tpl", $lang_abr);`
Preferably all of the smarty code, such as assigning variables, should be at the bottom of the php file to be easy to find.

## Including title
For a new page, you do have to include the title. Use something like this:
`{include file="template.title.[$lang].tpl" title="[$title_events]"}`
The above is an example of including a Smarty template. The title_events is a language tag. Change title_events to the language tag of the new title, either using a language tag that already exists, or a new one of your choice (starting with title).

# Translations and language tags
See [translation-system](translation system).  
To summarize:
* Use the [$language_tag] format in Smarty templates for any text that the user will see.  
* Create and edit language tags at the "Manage translations" tool at the bottom of your player page. 
* Use the "Manage templates" tool to reload pages after there are changes in translations or code of the Smarty template (whereas code in the PHP file will take effect immediately when refreshing the page).