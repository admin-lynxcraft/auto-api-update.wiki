## What is Auto API Updater?
Auto API Updater allows the user to input:
* API Version
* Location Of Plugins Folder

This data is then taken and the program searches the sub folders for plugin.yml where it will then changes line 4 to the API version the user chose.

## Who is Auto API Updater For?

Developers who have a lot of PocketMine plugins and need to update the API Version when PocketMine Developers update their API

Or 

Server Admins who use PocketMine Plugins from source because they are using old plugins which the developer has not updated in a while 

## Why?

As a Pocket Mine Server Admin I like to run plugins from source because some times developers are slow to update to the latest API and you can not do that with phar files so often the developers of PocketMine release a new API my console screen gets filled with errors: `[21:02:07] [Server thread/ERROR]: Could not load plugin 'Plugin_Name': Incompatible API version (plugin requires one of:2.3.4)` and I then have to go into the PocketMine Plugins Folder followed by the plugins folder and edit the API in plugin.yml you then have to repeat this multiple times and depending on how many plugins you have this could be 20.Now this takes a long time.Now your probably saying but does't such and such editor have a find and replace in files yes it does but it requires you to have all the plugin.yml files open now this again can be up to or greater than 20.So I created a simple Python file (Windows and Linux Releases) that checks each sub folder in the PocketMine plugins folder and edits line 4 ([For Plugin Developers](google.co.uk)) and replaces the old API version with the one of your choice 
