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
* ... defines the Entity-Attributes that correspond to Database-Table-Columns.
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
Most Java Service code does not depend on platform specific code so that it can be used for 
android and for non-android.

### Repository-Interface

Database-Entities can be persisted to a database-table through a
[java-repository-interface](Model-Architecture#Repository-Interface).

### Repository-Implementation

There are two different Database-Repository-Interface implementations:

* modul fdroid-repository-android
  * contains the implementation for android-apps based on android-room.
  * The Database Schema is created and updated by android-room-migratons.
* modul fdroid-repository-jpa 
  * contains the implementation for non-android-apps based on java-jpa.
  * The Database Schema is created and updated by flyway-sql-scripts.
  
Because the Database-Colums are defined by java-annotations of the database-Entities both 
implementations have the same column names 

![](/k3b/F-Droid-Universal-Catalog/wiki/images/model-architecture.png)

## Goals of the k3b-Architecture.

* Write java code that is platform-independent as much as possible.
  * Platform-independent means same code (jar-library) for android and for spring-boot-jpa.

K3b-Architecture combines practises from Domain-Driven-Design (DDD) and Onion-Architecture with the
lowest common dominiator of java-jpa and android-room.

## compatibility

According to https://stackoverflow.com/questions/54129834/which-android-versions-run-which-java-versions:

* jdk17 for Android14(API 34)
* jdk11 for Android11-
* jdk9 for Android9(Pie)-
* jdk8 for Android8(Oreo)-
* java-7 for Android5(Lollipop)-6(Marshmallow)
* java-6 for Android2.3(Gingerbread)-4.4(KitKat)
* java-5 for Android1.5(Cupcake)-2.2(Froyo )

For more compatibility infos see

* https://developer.android.com/build/jdks#compileSdk
* https://developer.android.com/studio/write/java8-support
* https://developer.android.com/studio/write/java11-default-support-table (Supported desugaring)
