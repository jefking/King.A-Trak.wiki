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
   },
};
```
## Azure to Windows
```
var config = new ConfigValues()
{
   Direction = Direction.BlobToFolder,
   Source = {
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
   },
   Destination = {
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