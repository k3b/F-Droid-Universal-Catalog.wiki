F-Droid-Universal-Catalog : An "App Catalog" to find, discover and download apps for your Android Smartphone or Android Tablet.

The sourccode is multiplatform: [native AndroidApp](AndroidApp), [WebServer to be used by any html-webbrowser](WebServer) and [Commandline app (CliApp)](CliApp).


## Implemented-Features

* Download and Import [FDroid index-v1.jar](Glossar#index-v1.jar) from [Repo](Glossar#repo)s
  * available in api, [AndroidApp](AndroidApp), [CliApp](CliApp)
  * not available yet in [WebServer](WebServer)
* Fulltext search (in all repositories in all language-translations in packagename, name, summary, whats-new )
  * sorted by "ranking" = in-packagename before in-name before in-summary before in-whats-new
  * available in api, [WebServer](WebServer), [CliApp](CliApp)
  * not available yet in [AndroidApp](AndroidApp)
* Search for app-compatibility (matching minSdk,maxSdk)
  * available in api, [WebServer](WebServer)
  * not available yet in [AndroidApp](AndroidApp), [CliApp](CliApp)

TODO

* Search for Category
* sort search result by date-added, date-last-updated, Name, .....

