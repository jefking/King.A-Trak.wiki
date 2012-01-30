### Abstract

A-Trak allows you to easily synchronize different Blob containers on Windows Azure, as well as, push assets into Azure Blob Storage painlessly.

### Installation

1. [Download and extract the A-Trak project](https://github.com/AgileBusinessCloud/A-Trak/zipball/master)
2. Run the A-Trak.exe, pass in your desired parameters (sync between blob containers or push to container)
3. Done!

### Features

* Blob &rarr; Blob
* Blob &rarr; Folder
* Folder &rarr; Blob
* Folder &rarr; Folder
* Folder &rarr; Amazon S3
* Amazon S3 &rarr; Amazon S3
* Blob &rarr; Amazon S3
* Amazong S3 &rarr; Blob

### Use Cases

* [How we use A-Trak at RESAAS to increase developer productivity](http://jbueza.blogspot.com/2012/01/how-trak-increases-developer.html)
* Continuous deployment of Azure packages
* Backup data that is stored in Windows Azure Blob to another data centre

### Gotchas

* Ensure that you're naming your containers as per the (Azure Guidelines])http://msdn.microsoft.com/en-us/library/windowsazure/dd135715.aspx) -- Names with _ will not work.