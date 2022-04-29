Welcome to the F-Droid-Universal-Catalog wiki!

## Github-repository:

This github-repository contains

* the android F-Droid-Universal-Catalog app
* the spring-boot jpa fdroid-universal-cli app
* several libraries used by both apps
  * fdroid-domain: common code for both (platform/infrastructure independent) containing services and entities that can be persistet into a database through a repository-interface.
  * fdroid-repository-jpa (platform/infrastructure dependent code implementing repository-interfaces for jpa)
  * fdroid-repository-android (platform/infrastructure dependent code implementing repository-interfaces for android-room)
  * fdroid-v1: common code for both (platform/infrastructure independent) containing services and entities that can be read from FDroid-v1.jar files and converted and persisted as fdroid-domain-entities 
  * room-annotations a copy of android specific annotations (facade) that can be used outside android code. The original android-room-library is in aar format and cannot be used outside of android.

## k3b-Architecture:

This project is a Proof-Of-Concept for the k3b-Architecture.

Goal: Write java code that is platform-independent as much as possible.

Goal: Create Java-Entities that can be persisted to Databases android-room-SqLite and java-jpa-hsqldb.

Platform-independent means same code (jar-library) for android and for spring-boot-jpa.

K3b-Architecture combines practises from Domain-Driven-Design (DDD) and Onion-Architecture with the 
lowest common dominiator of java-jpa and android-room.

### Definitions

* **Entity** : Entities- (from DDD) are persistable java classes
  * ... has platform/infrastructure dependant java annotations (for jpa/android-room)
  * ... code does not depend on platform specific code (except the java-annotations)
* **Database-Entity** : can be persisted to database-table through java-repository-interface.
  * There are android/jpa specific implementaions for the java-repository-interfaces.
  * Restrictions imposed by android-room, K3b-Architecture specific:
    * Database-Entities **can not contain** relation specific informations (like master-detail, one-to-many) except foreign keys
    * The **DDD-Root-Aggregate** contains master-detail-infos and therefore **is not** a Database-Entity. Instead there is a domain specific java class "AppWithDetails" that combines DDD-Root-Aggregate with pager (for lists)
* **JSON-Entity** : 
  * can be persisted to/from the json file format including relation specific informations.
* **Service**
  * used when more than one Entity-type are used/combined.
  * usually platform independant
* **Repository** A special type of Service used to/from persist Database-Entity to database-table
  * ... contains a platform-independent java-interface
  * ... is implemented by platform-specific code
* **Module** (or library-module)
  * ... is one jar-file (or for android specific code: one aar-file)
  * ... can be used by other Modules or apps


