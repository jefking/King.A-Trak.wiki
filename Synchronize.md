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
      Folder = "C:\\Content"
   },
   Destination = {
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
      Folder = "C:\\Content"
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