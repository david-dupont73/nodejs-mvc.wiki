
# nodejs-mvc

this is a simple web apps allowing to expose the Node-js MVC capabilities.

This kind of web apps can easily replace huge .NET/Java infrastructure for small and autonomous web application.

## The strength:

    small footprint
    portable on all platform
    container compliant
    modular (use only necessary componement)
    fullstack javascript framework (very helpful in web apps univers)

## The Weakness:

    full javascript environment (for whose don't like this language!)
    no dedicated IDE

## The nodejs componnement used in this apps:

    Express.js : the MVC backbones
    twig : the HTML rendering
    sqlite3 : the Database storage manage (including database itself)
    i18n : the Internationalisation framework
    loadash : an handy feature to manage arrays.

## The MVC directoires: 

![TreeView project](https://github.com/david-dupont73/nodejs-mvc/blob/master/public/images/Project-treeview.png)

## Data Model management:

I use Tim Robinson Data model specification to build the Data model Read this article http://timjrobinson.com/how-to-structure-your-nodejs-models-2/ for more information.

In the mvc directory, data model file are stored in /Models folder.

## Multilanguage management

localization file are stored into the /locales folder. It's a JSON File using a specific naming convention. for english: en.json for french: fr.json

Read the following article for more information about i18n convention and usage: [https://www.npmjs.com/package/i18n](https://www.npmjs.com/package/i18n)

here a sample for the French Language:

`{`
  `"Hello": "Bonjour",`
  `"Hello %s, how are you today?": "Bonjour %s, comment allez-vous aujourd'hui?",`
  `"weekend": "week-end",`
  `"Hello %s, how are you today? How was your %s.": "Bonjour %s, comment allez-vous aujourd'hui ? Comment était votre %s.",`
  `"Hi": "Salut",`
  `"Howdy": "Salut",`
  `"%s cat": {`
    `"one": "%s chat",`
    `"other": "%s chats"`
  `}`
`}`


## Database storage & FullText search

here, I use sqlite3 plugIn to store my information. For a fulltext search usage, SQLITE now introduce FTS feature. See [https://www.sqlite.org/fts3.html](https://www.sqlite.org/fts3.html) for more information about this Extension.

