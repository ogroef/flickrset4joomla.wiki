## How to add new translations.

This is an example when translation needs to be added for **_Portuguese (Portugal)_**.  See below remark in order to find your specific language.

You need to create new language specific translation files on the joomla folder structure.

1a) Under your "_JOOMLA_ROOT/administrator/language/**en-GB**_" you will find the following files:

- [ ] **en-GB**.plg_content_flickrset.ini
- [ ] **en-GB**.plg_content_flickrset.sys.ini
- [ ] **en-GB**.plg_editors-xtd_add_flickrset_btn.ini
- [ ] **en-GB**.plg_editors-xtd_add_flickrset_btn.sys.ini

You need to copy/rename these ini files to the language folder you want to translate, fe: Portuguese (Portugal): JOOMLA_ROOT/administrator/language/**pt-PT**

- [ ] **pt-PT**.plg_content_flickrset.ini
- [ ] **pt-PT**.plg_content_flickrset.sys.ini
- [ ] **pt-PT**.plg_editors-xtd_add_flickrset_btn.ini
- [ ] **pt-PT**.plg_editors-xtd_add_flickrset_btn.sys.ini

***

1b) Under your "_JOOMLA_ROOT/administrator/components/com_flickrset4joomla/language/**en-GB**_" you will the following files:

- [ ] **en-GB**.com_flickrset4joomla.ini
- [ ] **en-GB**.com_flickrset4joomla.sys.ini

You need to copy/rename these ini files to the language folder you want to translate, fe: Portuguese (Portugal): JOOMLA_ROOT/administrator/components/com_flickrset4joomla/language/**pt-PT**

- [ ] **pt-PT**.com_flickrset4joomla.ini
- [ ] **pt-PT**.com_flickrset4joomla.sys.ini

***

1c) Under your "_JOOMLA_ROOT/components/com_flickrset4joomla/language/**en-GB**_" you will find the following files:

- [ ] **en-GB**.com_flickrset4joomla.ini
- [ ] **en-GB**.com_flickrset4joomla.sys.ini

You need to copy/rename these ini files to the language folder you want to translate, fe: Portuguese (Portugal): JOOMLA_ROOT/components/com_flickrset4joomla/language/**pt-PT**

- [ ] **pt-PT**.com_flickrset4joomla.ini
- [ ] **pt-PT**.com_flickrset4joomla.sys.ini

***

1d) Under your "_JOOMLA_ROOT/language/**en-GB**_" you will find the following files:

- [ ] **en-GB**.pkg_flickrset.sys.ini

You need to copy/rename these ini files to the language folder you want to translate, fe: Portuguese (Portugal): JOOMLA_ROOT/administrator/components/com_flickrset4joomla/language/**pt-PT**

- [ ] **pt-PT**.pkg_flickrset.sys.ini

***
***

2) When all the files have been copied you can replace the English strings (NOT de codes) towards language specific values
fe: 

> PLG_FLICKERSET_FIELD_FLICKRSET_FLICKRID_LBL="Default Flickr Id" becomes PLG_FLICKERSET_FIELD_FLICKRSET_FLICKRID_LBL="Domyślny identyfikator Flickr"


Remark: For the supporting language code (fe Portuguese (Portugal) => pt-PT), you can look at [this page](https://community.joomla.org/translations) and find your specific language.  Choose depinding on your joomla version the correct language pack


I hope this answer serves you.

PS: If you have done new translations, create a fork and I am willing to add your translation(s) files into the next release of the plugin.
***
