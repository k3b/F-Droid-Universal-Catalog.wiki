## Glossar

* <a name='Address'>**[Address]**</a> 
  * Example: "https://f-droid.org/repo"
  * Internet Base-URL of a [Repo](Glossar#Repo) or [Mirror](Glossar#Mirror) where [Repo-Catalog](Glossar#Repo-Catalog) or [APK-File](Glossar#APK-File) can be downloaded
    from.
* <a name='APK-File'>**[APK-File]**</a>
  * An Android application file that can be installed on an Android device
  * An [APK-File](Glossar#APK-File) corresponds to a [Version](Glossar#Version) of an [App](Glossar#App) in a [Repo](Glossar#Repo).
* <a name='App'>**[App]**</a>
  * Information about an Android App that is available in a [Repo](Glossar#Repo) or [Mirror](Glossar#Mirror)
  * Each app has a [Repo](Glossar#Repo) independent unique [Packagename](Glossar#Packagename)
  * An [App](Glossar#App) can have one or more [Version](Glossar#Version)s
* <a name='App-Compatibility'>**[App-Compatibility]**</a>
  * Determine if an [App](Glossar#App)-[Version](Glossar#Version) (or [APK-File](Glossar#APK-File)) can run on your android-device. 
  * [NativeCode](Glossar#NativeCode) : Is hardware's [microprocessor](https://en.wikipedia.org/wiki/Microprocessor) (or
    [cpu](https://en.wikipedia.org/wiki/Central_processing_unit)) compatible with the device?
  * [MinSdk](Glossar#MinSdk): Does "Minimal Required Android Version" match ?
* <a name='Category'>**[Category]**</a>
  * An [App](Glossar#App) can belong to one or more [Category](Glossar#Category)s
  * Example: Games, Internet, Connectivity, Graphics, Multimedia
* <a name='Database-Entity'>**[Database-Entity]**</a> (Java) : an [Entity](Glossar#Entity) that can 
  be persisted to database-table through java-repository-interface.
  * ... has platform/infrastructure dependant java annotations (for jpa/android-room)
  * ... code does not depend on platform specific code (except the java-annotations)
  * There are android/jpa specific implementaions for the java-repository-interfaces.
  * Restrictions imposed by android-room, K3b-Architecture specific:
    * Database-Entities **can not contain** relation specific informations (like master-detail, one-to-many) except foreign keys
    * The **DDD-Root-Aggregate** contains master-detail-infos and therefore **is not** a Database-Entity. 
      Instead there is a domain specific java class "AppWithDetails" as DDD-Root-Aggregate for [App](Glossar#App)
      with all its dependencies. 
  * See also [Entity Page](Model-Architecture#Entity)
* <a name='Domain'>**[Domain]**</a> (or **FDroid Domain Model**) 
  describes the concept of [App](Glossar#App), [APK-File](Glossar#APK-File), [Repo](Glossar#Repo), 
  [Localized](Glossar#Localized) and [Version](Glossar#Version). For detais see [Domain explained](Domain).
* <a name='Entity'>**[Entity]**</a> (Java) : Entities- (from DDD) are persistable java classes. See also [Entity Page](Model-Architecture#Entity)
* <a name='fdroid'>**[fdroid]**</a>
  * A Server Software that manages one [Repo-Catalog](Glossar#Repo-Catalog) with android [App](Glossar#App)s and [APK-File](Glossar#APK-File)s
  * https://f-droid.org is the most popular [fdroid](Glossar#fdroid) server instance or [Repo](Glossar#Repo).
* <a name='FDroid-Domain-Model'>**[FDroid-Domain-Model]**</a> see [Domain](Glossar#Domain)
* <a name='fdroid-v1'>**[fdroid-v1]**</a> short for [Fdroid](Glossar#Fdroid) [JSON](Glossar#JSON) catalog format "v1". 
  For details see [V1Domain page](V1Domain) 
* <a name='fdroid-v2'>**[fdroid-v2]**</a> short for [Fdroid](Glossar#Fdroid) [JSON](Glossar#JSON) catalog format "v2".
  For details see [V2Domain page](V2Domain)
* <a name='index-v1.jar'>**[index-v1.jar]**</a> (alias for [zip](Glossar#zip)ed [Repo-Catalog](Glossar#Repo-Catalog) in fileformat [fdroid-v1](Glossar#fdroid-v1) )
  * Zipped-file containing the [Repo-Catalog](Glossar#Repo-Catalog). The zip contains [index-v1.json](Glossar#index-v1.json)
    * See https://en.wikipedia.org/wiki/ZIP_(file_format)
  * Can be downloaded from a [Repo](Glossar#Repo) or [Mirror](Glossar#Mirror)
  * Example: [Repo](Glossar#Repo).[Address](Glossar#Address) = "https://f-droid.org/repo" can be downloded from "https://f-droid.org/repo/index-v1.jar"
* <a name='index-v1.json'>**[index-v1.json]**</a>  (alias for [Repo-Catalog](Glossar#Repo-Catalog) in fileformat [fdroid-v1](Glossar#fdroid-v1) )
  * contains the [fdroid-v1](Glossar#fdroid-v1) [Repo](Glossar#Repo)-Catalog in [JSON](Glossar#JSON) format.
    For details see [V1Domain page](V1Domain)
* <a name='index-v2.jar'>**[index-v2.jar]**</a> (alias for [zip](Glossar#zip)ed [Repo-Catalog](Glossar#Repo-Catalog) in fileformat [fdroid-v2](Glossar#fdroid-v2) )
  * Zipped-file containing the [Repo-Catalog](Glossar#Repo-Catalog). The zip contains [index-v2.json](Glossar#index-v2.json)
    * See https://en.wikipedia.org/wiki/ZIP_(file_format)
* <a name='index-v2.json'>**[index-v2.json]**</a>  (alias for [Repo-Catalog](Glossar#Repo-Catalog) in fileformat [fdroid-v2](Glossar#fdroid-v2) )
  * contains the [fdroid-v2](Glossar#fdroid-v2) [Repo](Glossar#Repo)-Catalog in [JSON](Glossar#JSON) format.
    For details see [V2Domain page](V2Domain)
* <a name='JSON'>**[JSON]**</a> (Java) (JavaScript Object Notation)
  * Is a technical open standard file format and data interchange format that is human-readable.
  * See https://en.wikipedia.org/wiki/JSON
* <a name='JSON-Entity'>**[JSON-Entity]**</a> (Java) an [Entity](Glossar#Entity) that can be persisted 
  to/from the [JSON](Glossar#JSON) file format including relation specific informations.
  JSON-Entities are used to import a [Repo-Catalog](Glossar#Repo-Catalog) from a [Repo](Glossar#Repo). 
* <a name='Locale'>**[Locale]**</a> or language of the [Localized](Glossar#Localized) translation of an [App](Glossar#App) 
* <a name='Localized'>**[Localized]**</a>
  * [Language](Glossar#Locale) specific Translation of infos about an [App](Glossar#App)
  * Example: en(=englisch) [App](Glossar#App) summary: "Large digital clock in 24 hour format"
  * Example: de(=german or "deutsch") [App](Glossar#App) summary: "Große Digitaluhr im 24-Stunden-Format"
* <a name='Mirror'>**[Mirror]**</a> of a [Repo](Glossar#Repo)
  * A duplicate of a [Ropo](Glossar#Ropo) that allows to download under a different [Adress](Glossar#Adress) or url used for
    Load balancing.
  * see https://en.wikipedia.org/wiki/Load_balancing_(computing) for details
* <a name='MinSdk'>**[MinSdk]**</a> (technical term for device compatibility)
  * Your Android device needs to have at least this Android-Version to be compatible with an [App](Glossar#App). 
  * MinSdk stands for "Minimal Required Android Version" or "Minimal Required Android SDK API Version"
  * Each Android Version has an Android-SDK-API-Version
    * Android-6 (or Android-MARSHMALLOW) has Android-SDK-API-Version=23 
    * Android-10 (or Android-Q) has Android-SDK-API-Version=29
    * A Device with Android-10 usually can run [App](Glossar#App)s developed for Android-6
    * A Device with Android-6 usually can not run [App](Glossar#App)s developed for Android-10
* <a name='Module'>**[Module]**</a> (Java) (or library-module):
  * ... is one jar-file (or for android specific code: one aar-file)
  * ... can be used by other Modules or apps
* <a name='NativeCode'>**[NativeCode]**</a> of a [Version](Glossar#Version) of an [App](Glossar#App)
  * Android [App](Glossar#App)s can be implemented so that the app has no [microprocessor](https://en.wikipedia.org/wiki/Microprocessor)
    (or [cpu](https://en.wikipedia.org/wiki/Central_processing_unit)) specific native code.
  * If the App contains native code then this code must be [compatibilitble](Glossar#App-Compatibility) with your device.
  * Example: If code requires cpu "ARM-V8" and your device has CPU "ARM-V7" then your device is not compatible.
  * Example: If code requires cpu "ARM-V7" and your device has CPU "ARM-V8" then your device is compatible.
  * Example: If code requires has no native code and your device has CPU "ARM-V7" then your device is compatible.
* <a name='Package'>**[Package]**</a> or <a name='Packagename'>**[Packagename]**</a>
  * A unique Name for an Android [App](Glossar#App)
* <a name='Repo'>**[Repo]**</a> in FDroid (analog to supermarket)
  * An Android [App](Glossar#App) Repository that contains a catalogue of Android apps
  * Each Repo has a content-catalogfile ["index-v1.jar"](Glossar#index-v1.jar), a ziped-file that contains "index-v1.json" and in the new ["index-v2.json"](Glossar#index-v2.json) format. 
  * A [Repo](Glossar#Repo) allows to download [APK-File](Glossar#APK-File) in one or more  [Version](Glossar#Version)s
* <a name='Repo-Catalog'>**[Repo-Catalog]**</a> in FDroid
  * contains a list off all [App](Glossar#App)s available in a [Repo](Glossar#Repo)
  * [fdroid](Glossar#fdroid) uses [index-v1.jar](Glossar#index-v1.jar), [index-v1.json](Glossar#index-v1.json) and [index-v2.json](Glossar#index-v2.json) as catalog data.
* <a name='Repository'>**[Repository]**</a> (Architectural Pattern, Java) : 
  * A database-abstraction-layer
  * A special type of Service used to/from persist Database-Entity to database-table
  * ... contains a platform-independent java-interface
  * ... is implemented by platform-specific code
* <a name='RestWebService'>**[RestWebService]**</a> Is a special type of [Service](Glossar##Service) that can be invoked via the internet.
* <a name='Service'>**[Service]**</a> (Java) :
  * used when more than one Entity-type are used/combined.
  * usually platform independant
* <a name='Version'>**[Version]**</a> of an [App](Glossar#App) in a [Repo](Glossar#Repo) contains
  * [App-Compatibility](Glossar#App-Compatibility) info ([NativeCode](Glossar#NativeCode) and [MinSdk](Glossar#MinSdk))
  * and download [APK-File](Glossar#APK-File)
  
