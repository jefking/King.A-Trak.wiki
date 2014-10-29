* Source & Destination
  * Pass in the Folder, or the Connection String and Container Name.
* CreateSnapShot
  * Specify CreateSnapShot if you want to turn off Azure Blob Snapshot ability (values: true, false)
* CacheControl (coming soon)
  * Specify the cache-control header in the HTTP Response; great for integration with Azure CDN.
* Echo (coming soon)
  * Will delete files out of destination if they do not exist in source; acts like a purge (values: true, false)