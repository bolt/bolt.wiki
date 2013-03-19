Creating a Bolt translation
===========================

Version 1.1 of Bolt will allow localisation of the backend. 

If you want to provide a translation for Bolt in your language, your help will be greatly appreciated. To make a translation, do the the following:

Step 1: Bolt 1.1
----------------
Do a checkout of 'master', and get it running

Step 2: Config
--------------
Edit config.yml, set the locale to the one you wish to add:

<pre>
# The locale that'll be used by the application. If no locale is set the
# fallback locale is 'en_GB'. For available options, see: docs.bolt.cm/locales
locale: pt_BR
</pre>

Obviously, replace the `pt_BR` with the language you wish to add. Now, when you go to the backend as a 'developer' user, you'll see three new options under 'Settings': 

![shot1](https://f.cloud.github.com/assets/1833361/276069/69170a0e-90a2-11e2-911a-37d4b6f9e20c.png)

Step 3: Creating the files
--------------------------
If you click one of these options, you'll most likely get a notice like this: 

![shot2](https://f.cloud.github.com/assets/1833361/276073/7ca16b5a-90a2-11e2-9fbc-4cf6c729f8e7.png)

Either create this file and make it writable, or just create the folder and (temporarily) make it writable. Now, click all three links, and make sure all three are initialised by **clicking the 'save' button** at the bottom. 

You should now have three files, like this: 

<pre>[15:48:39] bob@macmini:bolt $ dir app/resources/translations/pt/
total 40
 0 drwxrwxrwx  5 bob  staff   170 Mar 19 15:48 .
 0 drwxr-xr-x  6 bob  staff   204 Mar 19 15:39 ..
 8 -rw-r--r--  1 bob  staff  2484 Mar 19 15:42 contenttypes.pt.yml
16 -rw-r--r--  1 bob  staff  5421 Mar 19 15:48 infos.pt.yml
16 -rw-r--r--  1 bob  staff  7443 Mar 19 15:43 messages.pt.yml
[15:48:55] bob@macmini:bolt $ </pre>

