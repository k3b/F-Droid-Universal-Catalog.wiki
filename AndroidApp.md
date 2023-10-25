F-Droid-Universal-Catalog app : An "App Catalog" to find, discover and download apps for your Android Smartphone or Android Tablet.

Currently implemented:

* **[App](Glossar#App)-List** 
  * command "Repos" to switch to [Repo](Glossar#repo)-List
* **[Repo](Glossar#Repo)-List** 
  * command "Apps" to switch to [App](Glossar#App)-List
  * command "Download" to download and import index-v1.jar from selected [repository](Glossar#repo)

See also

[Setup android-development](Setup#android-development)

TODO

## Android-Architecture

* Android-View (Activity/Fragment)
  * connects to ViewModel and observes ViewModel-changes
* Android-ViewModel containing Android-ViewModel with Android-LiveData (MutableLiveData)
  * Connection between View and Service (in android a service is called a "Model" )
  * does not know the view
  * is observable (i.e. by the view)
    * Android-LiveData (MutableLiveData) notifies observers
  * provides lifecycle management and data availablity
  * requires dependency: androidx-lifecycle:lifecycle-xxx (xxx=viewmodel/livedata/runtime...)
* Model ("k3b-Architecture": Mostly platformindependent Services, Entities, Interfaces)


----

Other android fdroid apps:

* droidi-fy    
  https://github.com/NeoApplications/Neo-Store/
* gdroid        
  https://gitlab.com/gdroid/gdroidclient/
* f-droid       
  https://gitlab.com/fdroid/fdroidclient
* fdroidclassic 
  https://git.bubu1.eu/Bubu/fdroidclassic
