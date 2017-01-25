# nodejs-mvc project

This is a simple web apps allowing to expose the Node-js MVC capabilities.

This kind of web apps can easily replace huge .NET/Java infrastructure for small and autonomous web application.

### The strength:

    small footprint
    portable on all platform
    container compliant
    modular (use only necessary component)
    fullstack javascript framework (very helpful in web apps univers)

### The Weakness:

    full javascript environment (for whose don't like this language!)
    no dedicated IDE

## The nodejs component used in this apps:

    **Express.js** : the MVC backbones
    **twig **: the HTML rendering
    **sqlite3 **: the Database storage manage (including database itself)
    **i18n **: the Internationalisation framework
    **loadash **: an handy feature to manage arrays.

## The MVC directory structure: 

![TreeView project](https://github.com/david-dupont73/nodejs-mvc/blob/master/public/images/Project-treeview.png)

## Data Model management:

I use _Tim Robinson Data model specification_ to build the Data model.
 Read this article [http://timjrobinson.com/how-to-structure-your-nodejs-models-2/ ](http://timjrobinson.com/how-to-structure-your-nodejs-models-2/ ) for more information.

In the MVC directory, DataModel file are stored in `/Models` folder.

File ```./test-sqlite.js``` contains code that create a SQLITE database.

## Multilanguage management

localization files are stored into the `/locales` folder. It's a JSON File using a specific naming convention. 
for english: `en.json `
for french: `fr.json`

Read the following article for more information about **i18n **convention & usage: [https://www.npmjs.com/package/i18n](https://www.npmjs.com/package/i18n)

below, a sample for the french language.

```
{
  "Hello": "Bonjour",
  "Hello %s, how are you today?": "Bonjour %s, comment allez-vous aujourd'hui?",
  "weekend": "week-end",
  "Hello %s, how are you today? How was your %s.": "Bonjour %s, comment allez-vous aujourd'hui ? Comment était votre %s.",
  "Hi": "Salut",
  "Howdy": "Salut",
  "%s cat": {
    "one": "%s chat",
    "other": "%s chats"
  }
}
```

## Database storage & FullText search

In this project, I use ******sqlite3 ******plugIn to store my information. For a fulltext search usage, SQLITE now introduce FTS feature. See [https://www.sqlite.org/fts3.html](https://www.sqlite.org/fts3.html) for more information about this Extension.

## The view

For the page rendering, i use **TWIG engine** (that look like _Razor engine _in .NET platform).
Like .NET, we have the ability to manage multi layout level (similar to the master page).
below the source code of the ___MASTER ___Layout page.

```
{##
 # /views/layout.twig
 #}

<!DOCTYPE html>
<html>
<head>
    {% block head %}
        <title>Search screen</title>
        <!-- Latest compiled and minified CSS -->
        <link rel="stylesheet" href="stylesheets/style.css">

        <!-- Latest compiled and minified JavaScript -->
        <script src="javascripts/jquery-3.1.1.min.js"></script>
        <script src="javascripts/jquery-ui-1.12.1/jquery-ui.min.js"></script>
    {% endblock %}
</head>
<body>
{% block body %}
{% endblock %}
</body>
</html> 

```

## The Controller

Controller files a all store in the ```./route``` folder.
Below, a controller source code for the search page.

```
var express = require('express');
var document = require("./model/document.js")
var router = express.Router();

/* GET home page. */
router.get('/', function(req, res, next) {
    res.render('search');
});

router.get('/result', function(req,res,next) {
});

module.exports = router;
```

## NodeJS MVC configuration file

All NodeJS MVC mechanism is configure in ```./KMPlusArchiveWebApp.js```





