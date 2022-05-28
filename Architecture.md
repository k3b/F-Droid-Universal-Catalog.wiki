## k3b-Architecture for "FDdroid Universal Catalog"

"FDdroid Universal Catalog" is

* software [to find, discover and download apps for your Android Smartphone or Android Tablet](Glossar#Domain)
* There is a [native Android app (Standalone)](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/README.md)  
* There is a [web server app](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-universal-web/README.md)
  so that you can use a web-browser to find, discover and download apps 
* There is a [pc commandline application](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-universal-cli/README.md) 
  to update the Database of the web server app (Download new catalog data from f-droid-repositories).
* This is also a Proof-Of-Concept for the k3b-Architecture.

## Goals of the k3b-Architecture.

* Write java code that is platform-independent as much as possible.
  * Platform-independent means same code (jar-library) for android and for spring-boot-jpa.
* The Model consist of 
  * Java-Entities that can be persisted to a Database (android-room-SqLite and java-jpa-hsqldb).
  * Services and Repositories 

K3b-Architecture combines practises from Domain-Driven-Design (DDD) and Onion-Architecture with the
lowest common dominiator of java-jpa and android-room.

### Modules:

Beside the apps ([app](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/), 
  [web](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-universal-web/), 
  [cli](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-universal-cli/)) 
  there are Modules (libraries, jar-files) used by one or more apps:

* [fdroid-domain](https://github.com/k3b/F-Droid-Universal-Catalog/tree/master/app/fdroid-domain)
  * common code for all
  * (platform/infrastructure independent) containing services and entities that can be persistet
    into a database through a repository-interface.
* [fdroid-repository-jpa](https://github.com/k3b/F-Droid-Universal-Catalog/tree/master/app/fdroid-repository-jpa) 
  (platform/infrastructure dependent code implementing repository-interfaces for jpa)
* [fdroid-repository-android](https://github.com/k3b/F-Droid-Universal-Catalog/tree/master/app/fdroid-repository-android)
  (platform/infrastructure dependent code implementing repository-interfaces for android-room)
* [fdroid-v1](https://github.com/k3b/F-Droid-Universal-Catalog/tree/master/app/fdroid-v1): 
  * common code for both (platform/infrastructure independent) 
  * containing services and entities that can be read from [FDroid App Catalog Data (index-v1.jar)](Glossar#index-v1.jar) 
    files and converted and persisted as fdroid-domain-entities
* room-annotations a copy of android specific annotations (facade) that can be used outside android code. The original android-room-library is in aar format and cannot be used outside of android.
* [fdroid-html](https://github.com/k3b/F-Droid-Universal-Catalog/tree/master/app/fdroid-html)


