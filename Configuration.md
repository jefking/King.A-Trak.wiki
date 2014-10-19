* From
  * Specify From in configuration file, if you are not dynamically passing in the From argument
* To
  * Specify To in configuration file, if you are not dynamically passing in the To argument
* CreateSnapShot
  * Specify CreateSnapShot if you want to turn off Azure Blob SnapShot ability (values: true, false)
* Synchronize
  * Will delete files out of destination if they do not exist in source; acts like a purge (values: true, false)
* CacheControl
  * Specify the cache-control header in the HTTP Response; great for integration with Azure CDN.