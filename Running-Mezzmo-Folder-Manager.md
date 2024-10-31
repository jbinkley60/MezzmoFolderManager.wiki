Last updated October 31, 2024

The Mezzmo Folder Manager is mostly menu driven with only a small number of command line options.  Below are the current supported commands and what each one does, along with a suggested use process.

**Note that the native Python and Windows x64 exe formats of the Mezzmo Folder Manager have the exact same command structures. You can use mezzmo_folders.py and mezzmo_folders.exe interchangeably depending upon which version you are running.**


### Command options

The Mezzmo Folder Manager has a small set of commands to operate the tool and provide some automated operations.  It is designed to mostly be run from the built-in menu system,.

|   Command      |                                    Function                                               |
|----------------|-------------------------------------------------------------------------------------------|
|                |  Providing no arguments runs the folder manager normally and bringing up the main menu    |
| sync	         |  Syncs Mezzmo folders and playlists to the Mezzmo Folder Manager database with timestamp. |
| backup         |  Creates a time stamped file name backup of the Mezzmo Folder Manager database            |
| help           |  Mezzmo Folder Manager help                                                               |


<br>

**Example uses**: mezzmo_folders.exe sync

This could be part of a weekly scheduled backup task in case you ever needed to rollback your descriptions for playlists / folders or if you just want to keep the data around for historical tracking purposes to see changes.

The suggested way to run the Mezzmo Folder Manager is with no options, which bring up the main menu.  The sections below will guide you through the steps for each menu item.

![main_menu1](https://github.com/user-attachments/assets/1cf69904-a038-4c31-b9d1-a80f6898e475)

<br>

***

### Sync

The Sync menu option tells the Mezzmo Folder Manager to connect to your Mezzmo database pointed to by the first line in your [configuration file](https://github.com/jbinkley60/MezzmoFolderManager/wiki/Configuration-File). It will query all records in the folder (MGOSubWatchFolder) and playlist (MGOPlaylist) tables, along with some other tables for additional information, and then create a new timestamped dataset in the Mezzmo Folder Manager database.  The tiemstamp will correlate to the time the sync command was run.  You will see the output from each table query / sync activity.

<br>

![sync1](https://github.com/user-attachments/assets/8f6ae4f1-0374-48ef-8bf0-7672f84b84aa)

<br>

***


### Update

The Update menu option is for updating / restoring data in your playlist / folder tables.  For updates you first need to import the updated CSV file into Mezzmo Folder Manager and then issue the Update command from the menu. N**ote that currently only folder and playlist descriptions will be updated in your Mezzmo database**.  Future versions of the Mezzmo Folder Manager may support updating additional fields in your Mezzmo database.

When you select the Update option from the main menu you will be prompted to select what you want to restore and from where.  You can update folders and playlists separately, as well as select whether you are restoring from a Mezzmo sync or a CSV user import.  

![update1](https://github.com/user-attachments/assets/39f6bced-dfec-49c5-ad67-4acf0f405c7e)

Once you make your selection you will see a list of timestamped data to choose from.  Remember that the Mezzmo Folder Manager can keep up to 10 timestamped copies of your data.  In this case I chose option 1, a folder sync from Mezzmo.  

![update2](https://github.com/user-attachments/assets/ce5e910b-d406-473c-a6ca-67eeb45ea33d)

Once I select the timestamped data I want to use to update Mezzmo I will be prompted to ensure that the Mezzmo server service and GUI have been stopped.  If not, the Mezzmo Folder Manager will not be able to update the database.  Updates cannot occur while Mezzmo is running.  If you are unsure about what is in a timestamped dataset use the [CSV export feature](https://github.com/jbinkley60/MezzmoFolderManager/wiki/CSV-Data-Export-%E2%80%90-Import#csv-data-export) to review the data prior to updating Mezzmo.  **It is also highly recommended to do a Mezzmo backup prior to performing an update with Mezzmo Folder Manager.**

![update3](https://github.com/user-attachments/assets/b6b1128c-19c4-4ea0-b340-22ac27b9202e)

If you select N or No you will be returned to the Mezzmo Folder Manager main menu. Answering Y or Yes will update Mezzmo from the timestamped data selected and you will see the results of the update activity.  The Mezmo Folder Manager will only update entries in your Mezzmo database where the Mezzmo database entry is different than the data you selected to use for the update.  In this case I had not made any folder or description changes so there were no updates. 
 
![update4](https://github.com/user-attachments/assets/058d1e62-cac9-4072-b3f7-3fffb847baef)

In this example I updated the Descriptions for a TV series and its seasons.  A screen output is provided for each change and a summary.  This information is also written to the logfile.  Lastly, if automatic sync is enabled in the config file a sync will be initiated when an update with changes happens.  This ensures that the Mezzmo Folder Manager has the latest Mezzmo updates available.

![update5](https://github.com/user-attachments/assets/116b4a2b-69dc-4c4e-bbcf-814fcc868a77)

<br>

***

### Export

The Export option provides the ability to export any of the timestamped folder or playlist datasets either from a sync or user import.  This is a very handy feature to allow viewing of your Mezzmo database with the use of spreadsheet tools like Excel and similar.  You can quickly perform filters on various columns to see what changes, if any, need to be made.  

A [separate wiki page](https://github.com/jbinkley60/MezzmoFolderManager/wiki/CSV-Data-Export-%E2%80%90-Import#csv-data-export) is provided with more details on how to use the CSV export feature.

<br>

***
  
### Import

The Import option is a powerful function, coupled with the Update feature, which provides an ability to make bulk changes to your Mezzmo playlist or folder information.  You are unlikely to utilize the import feature very often but it can be very handy if you need to make bulk changes.  You first import the updated CSV export file and then perform an Update.

Note that the Import option searches the import folder to find files to import.  My recommended order of operation, if you do plan to make bulk updates, is:

- First do a sync to get the latest Mezzmo data <br>
- Next a CSV export of that sync data <br>
- Copy the exported CSV file from the export to the import folder <br>
- Update the CSV file in the import folder with the change you wish to make <br>
- Import the modified CSV file into the Mezzmo Folder Manager <br>
- Update Mezzmo using the imported data <br>

These steps may seem overly complicated but they are there for safety reasons and typically you would only use them for mass bulk changes.  Otherwise it might be easier to make simple changes from the Mezzmo GUI.


A [separate wiki page](https://github.com/jbinkley60/MezzmoFolderManager/wiki/CSV-Data-Export-%E2%80%90-Import#csv-data-import) is provided with more details on how to use the CSV import feature.

<br>

***
  
### Backup 

The Mezzmo Folder Manager offers a backup feature to keep copies of its database.  You are unlikely to use this option very often and it does nothing to Mezzmo.  It simply makes a timestamped backup copy of your Mezzmo Folder Manager database and places it in the backups folder.


![backup1](https://github.com/user-attachments/assets/c27ef01e-9638-4e13-bc5d-2a8a695c5a5e)

If for some reason you ever need to restore from a backup, you would simply copy the backup database file from the backups folder to the main folder where Mezzmo Folder Manager runs and rename the file back to mezzmo_folders.db (basically just removing the date / time stamp in the file name).  Again, it is highly unlikely you will ever need to do this.


 

<br>
<br>
<br>

  

   


