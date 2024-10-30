### CSV Data Export

Last updated October 30, 2024

The Mezzmo Folder Manager maintains a database of timestamped Mezzmo folder and playlist data that has been populated either via a Sync or Import function.  The CSV Export function allows you to select either a timestamped folder or playlist output of these Sync or Import actions.  This provides the ability to leverage other tools like Excel and similar to quickly review and analyze your library data and make bulk changes, in case you want to import the changes and update Mezzmo with them. 

The Mezzmo Folder Manager can export this information into 2 files (mezfolder and mezplaylist) by running the tool with no command options and selecting [Export](https://github.com/user-attachments/assets/5f7efffe-7a1f-4a59-98b8-67dc85440f63)) from the menu.  All exported files will be in a subfolder named export.  

![export1](https://github.com/user-attachments/assets/5f7efffe-7a1f-4a59-98b8-67dc85440f63)

<br>

Here are the fields in the three CSV files: <br>

**mTrailers table**  <br>

|      Field Name       |                                    Definition                                         |
|-----------------------|--------------------------------------------------------------------------------------------|
| dateAdded             | When the trailer was added to the Mezzmo Trailer Checker database                          |
| mgofile_title         | The Mezzmo movie title associated with this trailer                                        |
| mgofile_file          | The Mezzmo file name for the movie this trailer is associated with                         |
| extras_ID             | The trailer order number for this movie                                                    |
| extras_FileID		| The Mezzmo file number which corresponds to the movie this trailer is associated with      |
| extras_TypeUID        | Mezzmo number which corresponds to the trailer format                                      |
| extras_file           | The Mezzmo file name for this trailer                                                      |
| mgofile_lock          | Mezzmo lock value for this movie 0 = unlocked 1 = locked                                   |
| lastchecked		| Last time this trailer was checked or the associated data was updated                      |
| tr_resol              | Trailer resolution:  360, 480, 720 or 1080P                                                |
| tr_size               | Trailer file size in bytes                                                                 |
| trStatus		| Current status of the trailer in the Checker Database.  See below                          |
| trDuration		| Length of trailer in seconds                                                               |
| var1                  | Local trailer frame rate.  NULL for You Tube trailers                                      |
| var2                  | Future use                                                                                 |
| var3                  | Future use                                                                                 |
| var4                  | Future use                                                                                 |
| IMDB_ID               | IMDB movie number for trailer                                                              |
| TheTVDB_ID            | Future use                                                                                 |
| TheMovieDB_ID         | Future use                                                                                 |

<br>