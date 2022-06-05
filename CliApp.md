F-Droid-Universal-Catalog - Commandline app : An "App Catalog" to find, discover and download apps for your Android Smartphone or Android Tablet.

# CliApp

usage java -jar fdroid-universal-cli.jar Parameters

## Parameters

* -f(ind [App](Glossar#App)) {expression} 
  finds [App](Glossar#App) by seach expression
  * example:  java -jar fdroid-universal-cli.jar -f Gallery
    finds all "Gallery" [app](Glossar#App)s
  * example:  java -jar fdroid-universal-cli.jar -f "Gallery Simple"
    finds all [app](Glossar#App)s that contain "Gallery" and "Simple" in any order
* -d(ir)
  show already downloaded jars
* -r(eload)
  reload database from already downloaded jars
* {url-of-index-v1.jar}
  * example:  java -jar fdroid-universal-cli.jar https://f-droid.org/repo/index-v1.jar
    download and import from f-droid.org main [repository](Glossar#repo)
  * example:  java -jar fdroid-universal-cli.jar https://f-droid.org/archive/index-v1.jar
    download and import from f-droid.org archive [repository](Glossar#repo)
  * example:  java -jar fdroid-universal-cli.jar https://mirror.cyberbits.eu/fdroid/repo/index-v1.jar
    download and import from [Mirror](Glossar#Mirror) "mirror.cyberbits.eu" that hosts f-droid.org main [repository](Glossar#repo)
* {local-filename-of-index-v1.jar}
  * example:  java -jar fdroid-universal-cli.jar f-droid_index-v1.jar
    (re-)import from local file "f-droid_index-v1.jar" 

---

## Requirements

* pc with a running hsqldb database

See [Setup Commandline-Development](Setup#Commandline-Development) for details.


## How to build

This will generate fdroid-universal-cli.jar

```
.\gradlew.bat clean bootJar
```
---

for more information see: 

* de.k3b.fdroid.v1domain.service.V1CommandService.java
* de.k3b.fdroid.v1domain.DemoApplication.java

