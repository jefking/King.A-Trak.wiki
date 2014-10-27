* Source
* Destination
  * Pass in a class with either the Folder, or the Connection String and Container Name.
* CreateSnapShot
  * Specify CreateSnapShot if you want to turn off Azure Blob SnapShot ability (values: true, false)
* Synchronize
  * Will delete files out of destination if they do not exist in source; acts like a purge (values: true, false)
* CacheControl
  * Specify the cache-control header in the HTTP Response; great for integration with Azure CDN.