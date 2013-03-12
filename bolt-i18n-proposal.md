Some ideas about how to make bolt translations easy

### Goal
Easing the work of the translators for providing an almost fully translated bolt in their favourite language.
This proposal is, at least for now, only about translating bolt, not about providing a way to serve multi-language content. That's a totally different task.

## Proposal

A generic function, __(), will be used to translate a string. It can be called either in php code or in Twig templates.

The variable parts of a string are marked with placeholders, and the values passed in a array, exactly the same way one call $app['translator']->trans() or $app['translator']->transChoice().


    //php
    $message = __("User %username% have been created.",array('%username%' => $username));

    {# twig #}
    <div>{{ __("User %username% have been created.",{'%username%':username}) }}</div>

### Proposal for ContentType
If the function __() find a placeholder named %contenttype%, it will first replace it with the value passed as parameter, and try to find a translation for the result :

    $message = __("View %contenttype%",array('%contenttype%' => $contenttype.singular_name));

will first try to translate, for example : "View page". If no translations is found, it will revert to the original call, "View %contenttype%"

This specifics and dynamics translations can be stored in a different "domain", for example 'contenttype'.

That way, we can have a generic 'messages' domain with all the translatable strings gathered through the Php code and the templates, including all string containing the '%contenttype%' placeholder, and an optional 'contenttype' domain, where end users can put their prefered translations foreach content-type they create/edit.

In locales/fr/messages.yml

    "Dashboard": "Tableau de bord"
    "View %contentype%": "Voir le %contenttype%"
    "Edit %contenttype%": "Modifier le %contenttype%"
    # ...

In locales/fr/contenttype.yml:

    "View page": "Voir la page"
    "View foo": "Voir le truc"
    "Edit page": "Modifier la page"
    "Edit foo": "Modifier le truc"
    #...

Each time the user create or edit a content-type, only the contenttype domain is to update.

### Gathering strings to translate

* In Twig template, with handcrafted regexp...
* In Php code with token_get_all()

The strings are merged with their previous translations and stored in the language domain 'messages'. Then the 'contenttype' ones are generated with each contenttype as parameter, and merged with their previous translations in the 'contenttype' domain.

### About the %contenttype% placeholder

There is some inconsistency in usage, as in dashboard.twig :

    Latest {{ contenttype }}
    More {{ contenttype }}
    New {{ app.config.contenttypes[contenttype].singular_name }}

Where the two first are (lazily) using the 'slug' instead of the correct 

    app.config.contenttype[contenttype].name 



That's it for now.

More to come soon...
