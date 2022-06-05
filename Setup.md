## Android-Development

I use Android-Studio with gradle build

* run android specific tests
  .\gradlew.bat clean connectedDebugAndroidTest


## Web-Development

I use Microsoft VSCode with gradle build

Web-Server currently uses Mustache template-engine because there is a mustache-java-lib that runs on android.

Requirements to run non-android code

* HSqlDB Database (assuming windows-10 pc)
  * download and copy unzipped to "C:/Program Files/Java/apps/hsqldb/"
  * cd to database-directory
    C:\Users\{username}\fdroid\db
  * start database server
    java -classpath "C:/Program Files/Java/apps/hsqldb/lib/hsqldb.jar" org.hsqldb.server.Server --database.0 file:fdroid --dbname.0 fdroid
* Database-Gui
  * (I use SQuirrel)
  * add jdbc-hsqldb-database driver to app if neccessary.
  * connect to jdbc
    jdbc:hsqldb:hsql://localhost/fdroid
* build the pc-apps
  * .\gradlew.bat bootJar 
  * copy app\fdroid-universal-cli\build\libs\fdroid-universal-cli.jar .
  * copy app\fdroid-universal-web\build\libs\fdroid-universal-web.jar .   
* Download and import initial fdroid-data into Database 
  * java -jar fdroid-universal-cli.jar https://f-droid.org/archive/index-v1.jar https://f-droid.org/repo/index-v1.jar 

* run non-android specific tests
  .\gradlew.bat clean testDebugUnitTest

## Commandline-Development

Same requirements as [Web-Development](#Web-Development)

