### CSV Data Export

Last updated October 30, 2024

The Mezzmo Folder Manager maintains a database of timestamped Mezzmo folder and playlist data that has been populated either via a Sync or Import function.  The CSV Export function allows you to select either a timestamped folder or playlist output of these Sync or Import actions.  This provides the ability to leverage other tools like Excel and similar to quickly review and analyze your library data and make bulk changes, in case you want to import the changes and update Mezzmo with them. 

The Mezzmo Folder Manager can export this information into 2 files (mezfolder and mezplaylist) by running the tool with no command options and selecting Export from the menu.  All exported files will be in a subfolder named export.  The files will contain either sync or import in the name to let you know the source of the data in the CSV export file

![export1](https://github.com/user-attachments/assets/5f7efffe-7a1f-4a59-98b8-67dc85440f63)

<br>

The file format is identical for either a folder or playlist export however some fields may not be populated due to them not being applicable  to the requested output data. <br>

<br>

|      Field Name       |                                    Definition                                              |
|-----------------------|--------------------------------------------------------------------------------------------|
| dateAdded             | When the folder / playlist data was added to the Mezzmo Folder Manager database            |
| ID                    | The folder or playlist ID from the Mezzmo database                                         |
| source                | Indicates the source of the data, either sync or import                                    |
| mezzTable             | subwatch (folder) or playlist to identify which Mezzmo table the data belongs with         |
| SubWatchFolderPath    | Mezzmo logical path for folder.  Playlist name for playlist entries since they have no logical paths|
| Description  	        | Folder or playlist description in Mezzmo                                                   |
| PosterFileID          | Mezzmo poster file index ID number for associated poster artwork                           |
| PosterFile            | Logical poster file associated with PosterFileID                                           |
| BackdropFileID        | Mezzmo backdrop file index ID number for associated backdrop artwork                       |
| BackdropFile  	| Logical backdrop file associated with BackdropFileID                                       |
| ParentFolderID        | Parent folder index ID number associated with parent (typically only found with playlists) |
| ParentFolder          | Parent folder name associated with ParentFolderID  (typically only found with playlists)   |
| TopLevelWatchFolder	| Top level folder information   (typically only found with folders)                         |
| ContentRatingID	| Mezzmo content rating index number for folder or playlist                                  |
| ContentRatingName     | Content rating name associated with ContentRatingID                                        |
| RatingCountry         | Content rating country associated with ContentRatingID                                     | 
| var1                  | Future use                                                                                 |
| var2                  | Future use                                                                                 |
| var3                  | Future use                                                                                 |
| var4                  | Future use                                                                                 |


While these CSV exports can provide a lot of data the fields you are most likely interested in are:

SubWatchFolderPath <br>
Description <br>
PosterFile <br>
BackdropFile <br>
ContentRatingName <br>

Filtering on them allows quick viewing of your library data.  In the next section on Importing data you have the option of updating the Description field and importing it back into the Mezzmo Folder Manager and then updating Mezzmo with a bulk update. 

<br>


### CSV Data Import

The Mezzmo Folder Manager can also import the same files which have been exported.  Place a file to be imported into the import folder.  Typically this would be a file which was exported, you made edits to the file and then place the edited copy in the import folder.  **Currently only editing the Description column is supported on imports**.  Any other edits will be ignored. Also the column naming must not be changed on the import file otherwise the import will will be stopped.

When you select Import from the main menu you will first be asked which type of file you want to import, a folder or playlist CSV file:

![import1](https://github.com/user-attachments/assets/1605aa45-1a90-47a7-b951-e41911dfabda)

Once you make your selection you will be presented a list of files in the Import folder which match your selection type:

![import2](https://github.com/user-attachments/assets/6f7ddc6a-31cb-408b-9f9c-7c7fd8631030)

When you make your file selection to import you will see the import process running with the results on the screen.  The records will be added to the Mezzmo Folder Manager database with the timestamp of when you ran the import:

![import3](https://github.com/user-attachments/assets/48207fcb-dde4-4748-a421-734e3887105c)

The import process is very quick.  Even with a large library it will typically take just a couple of seconds, even on a moderately sized computer.

<br>
<br>
<br> 

