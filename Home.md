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


