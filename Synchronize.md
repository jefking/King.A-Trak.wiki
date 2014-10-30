## Windows to Azure
```
var config = new ConfigValues()
{
   Direction = Direction.FolderToBlob,
   CreateSnapshot = true,
   CacheControlDuration = TimeSpan.FromDays(100).TotalSeconds,
   Source = {
      Folder = "C:\\Content"
   },
   Destination = {
      ContainerName = "backup",
      ConnectionString = "UseDevelopmentStorage=true;",
   },
};
var sync = new Synchronizer(config);
await sync.Run();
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
var sync = new Synchronizer(config);
await sync.Run();
```
## Azure to Azure
```
var config = new ConfigValues()
{
   Direction = Direction.BlobToBlob,
   CreateSnapshot = true,
   CacheControlDuration = TimeSpan.FromDays(100).TotalSeconds,
   Source = {
      ContainerName = "content",
      ConnectionString = "UseDevelopmentStorage=true;",
   },
   Destination = {
      ContainerName = "backup",
      ConnectionString = "UseDevelopmentStorage=true;",
   },
};
var sync = new Synchronizer(config);
await sync.Run();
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
var sync = new Synchronizer(config);
await sync.Run();
```