F-Droid-Universal-Catalog - RestWebService : Rest api to query apps (I.e. to be used by Angular or react webbrowser app)

## Currently supported urls:

* **[App](Glossar#App)-List** http://localhost:8080/api/1/app?pageSize=5&page=0&q=gallery&minSdk=23&c=107&locales=de,en
  * optional parameter q=gallery : **q**=query=fulltext search for "gallery"
  * optional parameter **minSdk**=23 : Display only [Version](Glossar#Version)-infos that are
    at least compatible with [sdk](Glossar#MinSdk)=23 (=Android-6=Marshmallow)
  * optional parameter c=107 : **c**=categoryid: Find only apps that belongs to categoryid=107 (=System)
  * optional parameter **pageSize** =5 : used for paging: 5 items per page.
  * optional parameter **page** =0 : used for paging
  * optional parameter **[locales](Glossar#Locale)**=de,en : Display text in de (= german) and if not found in en (=english)
* **[App](Glossar#App)-Detail** http://localhost:8080/api/1/app/3108?minSdk=23&locales=de,en
  * 3108 = internal database-id which app to show
  * optional parameter **minSdk**=23 : Display only [Version](Glossar#Version)-infos that are
    at least compatible with [sdk](Glossar#MinSdk)=23 (=Android-6=Marshmallow)
  * optional parameter **[locales](Glossar#Locale)**=de,en : Display text in de (= german) and if not found in en (=english)
* **[App](Glossar#App)-Detail** http://localhost:8080/api/1/app/com.simplemobiletools.gallery.pro?minSdk=23&locales=de,en
  * com.simplemobiletools.gallery.pro  = [Packagename](Glossar#Packagename) of app to show
  * optional parameter **minSdk**=23 : Display only [Version](Glossar#Version)-infos that are
    at least compatible with [sdk](Glossar##MinSdk)=23 (=Android-6=Marshmallow)
  * optional parameter **[locales](Glossar#Locale)**=de,en : Display text in de (= german) and if not found in en (=english)
* **[Category](Glossar#Category)** http://localhost:8080/api/1/category
  * list all available categories (id + name) 
* **[Locale](Glossar#Locale)** http://localhost:8080/api/1/locale
  * list all available locales
* **[Repo](Glossar#Repo)** http://localhost:8080/api/1/repo
  * list all available repos

 
## Requirements

same as [WebServer](WebServer)

## How to build

same as [WebServer](WebServer)
