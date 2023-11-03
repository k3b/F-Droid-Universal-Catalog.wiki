F-Droid-Universal-Catalog - WebServer : Use any internet browser to 
find, discover and download apps for your Android Smartphone or Android Tablet.

## Currently supported urls:

* **[App](Glossar#App)-List** http://localhost:8080/App/app?pageSize=5&page=0&q=gallery&minSdk=23&c=107&locales=de,en
  * optional parameter q=gallery : **q**=query=fulltext search for "gallery"
  * optional parameter **minSdk**=23 : Display only [Version](Glossar#Version)-infos that are
    at least compatible with [sdk](Glossar#MinSdk)=23 (=Android-6=Marshmallow)
  * optional parameter c=107 : **c**=categoryid: Find only apps that belongs to categoryid=107 (=System)
  * optional parameter **pageSize** =5 : used for paging: 5 items per page. 
  * optional parameter **page** =0 : used for paging
  * optional parameter **[locales](Glossar#Locale)**=de,en : Display text in de (= german) and if not found in en (=english)
* **[App](Glossar#App)-Detail** http://localhost:8080/App/app/3108?minSdk=23&locales=de,en&back=.....
  * 3108 = internal database-id which app to show
  * optional parameter **minSdk**=23 : Display only [Version](Glossar#Version)-infos that are
    at least compatible with [sdk](Glossar#MinSdk)=23 (=Android-6=Marshmallow)
  * optional parameter back=... : contains the current search-filter for the link **back** to [App](Glossar#App)-List
  * optional parameter **[locales](Glossar#Locale)**=de,en : Display text in de (= german) and if not found in en (=english)
* **[App](Glossar#App)-Detail** http://localhost:8080/App/app/com.simplemobiletools.gallery.pro?minSdk=23&locales=de,en&back=.....
  * com.simplemobiletools.gallery.pro  = [Packagename](Glossar#Packagename) of app to show
  * optional parameter **minSdk**=23 : Display only [Version](Glossar#Version)-infos that are
    at least compatible with [sdk](Glossar#MinSdk)=23 (=Android-6=Marshmallow)
  * optional parameter back=... : contains the current search-filter for the link **back** to [App](Glossar#App)-List
  * optional parameter **[locales](Glossar#Locale)**=de,en : Display text in de (= german) and if not found in en (=english)
* **[App](Glossar#App)-icon** http://localhost:8080/App/app/icon/com.simplemobiletools.gallery.pro.png  
  * com.simplemobiletools.gallery.pro  = [Packagename](Glossar#Packagename) of icon to show
* **[App](Glossar#App)-phoneScreenshot-image** http://localhost:8080/App/app/com.simplemobiletools.gallery.pro/en-US/phoneScreenshots/app_1.jpg
  * com.simplemobiletools.gallery.pro  = [Packagename](Glossar#Packagename) of app to show
  * en-US = [Localized language](Glossar#Localized) where the phoneScreenshot belongs to
  * app_1.jpg = name of the phoneScreenshot
* **[Repo](Glossar#Repo)-List** http://localhost:8080/Repo/repo  
* **[Repo](Glossar#Repo)-Detail** http://localhost:8080/Repo/repo/100
  * 100 = internal database-id which repo to show
* **[Repo](Glossar#Repo)-icon** http://localhost:8080/Repo/repo/icon/repo_100.png
  * 100 = internal database-id which repo-icon to show

See also [RestWebService](RestWebService)

## Requirements

* pc with a running hsqldb database
* one or more imported [index-v1.jar](Glossar#index-v1.jar)s from a [Fdroid-Repo](Glossar#Repo)
* pc with a running webserver

See [Setup web-development](Setup#web-development) for details.

## How to build

This will generate fdroid-universal-web-server.jar

```
.\gradlew.bat clean bootJar
```
---


