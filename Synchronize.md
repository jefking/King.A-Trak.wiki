## Windows to Azure
```
var config = new ConfigValues()
{
   Direction = Direction.FolderToBlob,
   CreateSnapshot = true,
   Source = {
      Folder = "C:\\Content"
   },
   Destination = {
      ContainerName = "backup",
      ConnectionString = "UseDevelopmentStorage=true;",
   },
};
```
## Azure to Windows
```
var config = new ConfigValues()
{
   Direction = Direction.BlobToFolder,
   Source = {
      ContainerName = "content",
      ConnectionString = "UseDevelopmentStorage=true;",
   },
   Destination = {
      Folder = "D:\\Backup"
   },
};
```
## Azure to Azure
```
var config = new ConfigValues()
{
   Direction = Direction.BlobToBlob,
   CreateSnapshot = true,
   Source = {
      ContainerName = "content",
      ConnectionString = "UseDevelopmentStorage=true;",
   },
   Destination = {
      ContainerName = "backup",
      ConnectionString = "UseDevelopmentStorage=true;",
   },
};
```
## Windows to Windows
```
var config = new ConfigValues()
{
   Direction = Direction.FolderToFolder,
   Source = {
      Folder = "C:\\Content"
   },
   Destination = {
      Folder = "D:\\Backup"
   },
};
```