F-Droid-Universal-Catalog : An "App Catalog" to find, discover and download apps for your Android Smartphone or Android Tablet.

* [Features](#features)
* Apps
  * [Standalone, offline android app](AndroidApp)
  * [Web server](WebServer) that has the same features as the android app to be used with a web browser.
  * [WebService](WebService) (also running on WebServer) that other apps can use to find android apps.
  * [PC Commandline app](CliApp) that has the same features as the android app
* [Model-Architecture](Model-Architecture)
* [Domain](Domain)
* [Glossar](Glossar)

The project consists of

* [Standalone, offline android app](AndroidApp)
* [Web server](WebServer) that has the same features as the android app to be used with a web browser 
* [WebService](WebService) (also running on WebServer) that other apps can use to find android apps
* [PC Commandline app](CliApp) that has the same features as the android app
* several java libraries used by all apps
  * [fdroid-domain](Model-Architecture): common code for both (platform/infrastructure independent) 
    containing services and entities that can be persistet into a database through a repository-interface.
  * [fdroid-repository-jpa](Model-Architecture#Repository-Implementation) (platform/infrastructure 
    dependent code implementing repository-interfaces for jpa)
  * [fdroid-repository-android](Model-Architecture#Repository-Implementation) (platform/infrastructure 
    dependent code implementing repository-interfaces for android-room)
  * [fdroid-v1](V1Domain) : common code for both (platform/infrastructure independent) containing 
    services and entities that can be read from FDroid-v1.jar files and converted and persisted as 
    fdroid-domain-entities
  * room-annotations a copy of android specific annotations (facade) that can be used outside 
    android code. The original android-room-library is in aar format and cannot be used outside of android.

