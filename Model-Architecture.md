# Model-Architecture for "FDdroid Universal Catalog"

"FDdroid Universal Catalog" is software [to find, discover and download apps for your Android Smartphone or Android Tablet](Domain).

The model-part of this software ([Entities](Model-Architecture#Entity), [Services](Model-Architecture#Service) and 
[Repository-Interfaces](Model-Architecture#Repository-Interface)) has no dependencies to android-specific-code so that 
the model code can be used for Android-Apps and for non-Android-Apps.

The model-part of this software was initially developed as a Proof-Of-Concept that common code is possible.
Result: There is a [native Android app (Standalone)](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/README.md)
and a [pc spring-boot web server app](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-universal-web/README.md)
that uses the same library.

### Entity 

Entities (from DDD) are java data classes where the data is persistable. 

Database-Entities are Entities that can be persisted to a database-table through a 
[java-repository-interface](Model-Architecture#Repository-Interface).

Database-Entity

* ... has platform/infrastructure dependant java annotations (for jpa/android-room)
* ... code does not depend on platform specific code (except the java-annotations)
* ... code does not depend on other Database-Entities (except database foreign keys). 
  Methods that interact with more than one Database-Entity are implemented in a [Services](Model-Architecture#Service).
* There are android/jpa specific implementaions for the java-repository-interfaces.
* Restrictions imposed by android-room, K3b-Architecture specific:
  * Database-Entities can not contain relation specific informations 
    (like master-detail, one-to-many) except foreign keys
  * The DDD-Root-Aggregate contains master-detail-infos and therefore is not a Database-Entity. 
    Instead there is a domain specific java class "AppWithDetails" as DDD-Root-Aggregate.

### Service

A Java Service class is used when more than one (Database-)Entity is affected.
Most 

### Repository-Interface



* Android specific Repository Implementation
* JPA specific Repository Implementation


![](/k3b/F-Droid-Universal-Catalog/wiki/images/model-architecture.png)






except ais [Platform-Independent](Glossar#Platform-Independent) which means that the code can be used for Android and for  

is Page describes the architecture of the platformindependent model

!!!! TODO
![](/k3b/F-Droid-Universal-Catalog/wiki/images/v1-domain.png)
![](/k3b/F-Droid-Universal-Catalog/wiki/images/v1-import.png)


"FDdroid Universal Catalog" is

* software [to find, discover and download apps for your Android Smartphone or Android Tablet](Glossar#Domain)
* There is a [native Android app (Standalone)](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/README.md)  
* There is a [web server app](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-universal-web/README.md)
  so that you can use a web-browser to find, discover and download apps 
* There is a [pc commandline application](https://github.com/k3b/F-Droid-Universal-Catalog/blob/master/app/fdroid-universal-cli/README.md) 
  to update the Database of the web server app (Download new catalog data from f-droid-repositories).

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


