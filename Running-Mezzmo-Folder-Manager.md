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


  


