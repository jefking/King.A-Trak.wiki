* Clone the repository
* Run the A-Trak.csproj file in Visual Studio
* Configure the command line arguments in DEBUG tab of Project Properties
  * Example Folder to Azure Blob: <code>/From "C:\\FromFolder" /To "UseDevelopmentStorage=true" "tocontainer"</code>
  * Example Folder to Amazon S3: <code>/From "C:\\FromFolder" /To "SecretKey" "SecretAccessKey" "tobucket"</code>
  * Example Folder to Folder: <code>/From "C:\FromFolder" /To "C:\ToFolder"</code>
  * Example Azure Blob to Folder: <code>/From "UseDevelopmentStorage=true" "fromcontainer" /To "C:\ToFolder"</code>
  * Example Azure Blob to Azure Blob: <code>/From "UseDevelopmentStorage=true" "fromcontainer" /To "UseDevelopmentStorage=true" "tocontainer"</code>
  * Example Azure Blob to Amazon S3: <code>/From "UseDevelopmentStorage=true" "fromcontainer" /To "SecretKey" "SecretAccessKey" "tobucket"</code>
  * Example Amazon S3 to Folder: <code>/From "SecretKey" "SecretAccessKey" "frombucket" /To "C:\ToFolder"</code>
  * Example Amazon S3 to Azure Blob: <code>/From "SecretKey" "SecretAccessKey" "frombucket" /To  "UseDevelopmentStorage=true" "tocontainer"</code>
  * Example Amazon S3 to Amazon S3: <code>/From "SecretKey" "SecretAccessKey" "frombucket" /To "SecretKey" "SecretAccessKey" "tobucket"</code>
* Run that puppy (Hit F5)!