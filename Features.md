F-Droid-Universal-Catalog : An "App Catalog" to find, discover and download apps for your Android Smartphone or Android Tablet.

The sourccode is multiplatform: 

* [native AndroidApp](AndroidApp)
* [WebServer to be used by any html-webbrowser](WebServer) 
* [WebService to be used by angular- or react-webbrowser-apps](WebService)
* and [Commandline app (CliApp)](CliApp).


## Implemented-Features

* Download and Import [FDroid index-v1.jar](Glossar#index-v1.jar) from [Repo](Glossar#repo)s
  * available in api, [AndroidApp](AndroidApp), [CliApp](CliApp)
  * not available yet in [WebServer](WebServer)
* Ready to use [Mirror](Glossar#Mirror)s
  * i.e. https://f-droid.org/repo/ is also available at the mirror https://ftp.fau.de/fdroid/repo
  * available in api, [AndroidApp](AndroidApp), [WebServer](WebServer), [CliApp](CliApp)
* Support for several simultanius Catalog Languages
  * i.e. show german and english app descriptions or show in all available languages.
  * available in api, [AndroidApp](AndroidApp), [WebServer](WebServer), [CliApp](CliApp)
* Support for several simultanius Catalog sources
  * i.e. F-Droid, Izzy, guardianproject, ....
  * available in api, [AndroidApp](AndroidApp), [WebServer](WebServer), [CliApp](CliApp)
* Integrate repositories that use same signature
  * i.e https://f-droid.org/repo/ and https://f-droid.org/archive/ are used together so that
    multilingual description come from .../repo/.. and old program versions come from
    .../archive/...
  * available in api, [AndroidApp](AndroidApp), [WebServer](WebServer), [CliApp](CliApp)
* Fulltext search (in all repositories in all language-translations in packagename, name, summary, whats-new )
  * sorted by "ranking" = in-packagename before in-name before in-summary before in-whats-new
  * available in api, [WebServer](WebServer), [CliApp](CliApp)
  * not available yet in [AndroidApp](AndroidApp)
* Search with app-compatibility (matching minSdk,maxSdk)
  * available in api, [WebServer](WebServer)
  * not available yet in [AndroidApp](AndroidApp), [CliApp](CliApp)
* Search with category
  * available in api, [WebServer](WebServer)
  * not available yet in [AndroidApp](AndroidApp), [CliApp](CliApp)

TODO

* sort search result by date-added, date-last-updated, Name, .....

