## App-Catalog

* You use an "App Catalog" to find, discover and download apps for your Android Smartphone or Android Tablet
  * i.e. find, discover, download a "Gallery app to show Photo Albums"
* For Android-Apps you usually use Google-Playstore or F-Droid

This Project is Based on the vocabulary used by F-Droid and used by the Android community.
The technical term for this "vocabulary" is [Domain specific language](https://en.wikipedia.org/wiki/Domain-specific_language) 
or [Ubiquitous Language](https://martinfowler.com/bliki/UbiquitousLanguage.html)

### Analogies related to "App Catalog"

* You use a "Supermarket" to find, discover and buy goods
  * i.e. find, discover and buy shoes, books, tomatos, coffee
* For Apple IOS you usually use the Apple-App-Store
* For Linux-Debian there is the "apt"-Software to manage "App Catalog" data
* For Microsoft Window-10 there is "Microsoft Store" and "Microsoft App Center" 

## Entity

* An [App](Glossar#App) or [APK-File](Glossar#APK-File) is a software that you can install on your Android Device.
* FDroid [Repo](Glossar#Repo) (or "FDroid Repository" or "FDroid Android-App-Store") contains
  * catalog with available [App](Glossar#App)-s:
    * [Localized](Glossar#Localized)s : App descriptions and images in different languages (english, german, chinese, ...)
    * [Version](Glossar#Version)  of an [App](Glossar#App) : Infos about different software releases especially
      * [App-Compatibility](Glossar#App-Compatibility) 
      * and download [APK-File](Glossar#APK-File)  

![](/k3b/F-Droid-Universal-Catalog/wiki/images/domain.png)

### Restrictions

[Database-Entity](Glossar#Database-Entity)s can not contain relation specific informations 
(like master-detail, one-to-many) except foreign keys.

The DDD-Root-Aggregate contains master-detail-infos and therefore is not a Database-Entity.
Instead there is a domain specific java class "AppWithDetails" as DDD-Root-Aggregate for [App](Glossar#App)
with all its dependencies.

This restriction is K3b-Architecture specific because android-room does not allow relation specific informations.

## Confusion:

The english word "repository" has different meanings:

* FDroid [Repo](Glossar#Repo) is analog to a supermarket where you can buy goods (apps). 
* Architectural Pattern [Repository](Glossar#Repository) is a database-abstraction-layer.

