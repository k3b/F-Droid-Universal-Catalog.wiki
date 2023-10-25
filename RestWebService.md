F-Droid-Universal-Catalog - RestWebService : Rest api to query apps (I.e. to be used by Angular or react webbrowser app)

## Currently supported urls:

* **[App](Glossar#App)-Detail** http://localhost:8080/api/1/app/3108?v=23
  * 3108 = internal database-id which app to show
  * optional parameter **minSdk**=23 : Display only [Version](Glossar#Version)-infos that are
    at least compatible with [sdk](Glossar##MinSdk)=23 (=Android-6=Marshmallow)
* **[App](Glossar#App)-Detail** http://localhost:8080/api/1/app/com.simplemobiletools.gallery.pro?v=23
  * com.simplemobiletools.gallery.pro  = [Packagename](Glossar#Packagename) of app to show
  * optional parameter **minSdk**=23 : Display only [Version](Glossar#Version)-infos that are
    at least compatible with [sdk](Glossar##MinSdk)=23 (=Android-6=Marshmallow)
* **[Category](Glossar#Category)** http://localhost:8080/api/1/category
  * list all available categories (id + name) 
 
## Requirements

same as [WebServer](WebServer)

## How to build

same as [WebServer](WebServer)
