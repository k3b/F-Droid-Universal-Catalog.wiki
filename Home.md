Welcome to the F-Droid-Universal-Catalog wiki!

This github-repository contains

* the android F-Droid-Universal-Catalog app
* the spring-boot jpa fdroid-universal-cli app
* several libraries used by both apps
  * fdroid-domain: common code for both (platform/infrastructure independent) containing services and entities that can be persistet into a database through a repository-interface.
  * fdroid-repository-jpa (platform/infrastructure dependent code implementing repository-interfaces for jpa)
  * fdroid-repository-android (platform/infrastructure dependent code implementing repository-interfaces for android-room)
  * fdroid-v1: common code for both (platform/infrastructure independent) containing services and entities that can be read from FDroid-v1.jar files and converted and persisted as fdroid-domain-entities 
  * room-annotations a copy of android specific annotations (facade) that can be used outside android code. The original android-room-library is in aar format and cannot be used outside of android.

This project is a Proof-Of-Concept for the k3b-Architecture.

Goal: Write java code that is platform-independent as much as possible.

Goal: Create Java-Entities that can be persisted to Databases android-room-SqLite and java-jpa-hsqldb.

Platform-independent means same code (jar-library) for android and for spring-boot-jpa.

K3b-Architecture combines practises from Domain-Driven-Design (DDD) and Onion-Architecture with the 
lowest common dominiator of java-jpa and android-room.
