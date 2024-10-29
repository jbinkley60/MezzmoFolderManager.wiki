# Welcome to the Mezzmo Folder Manager wiki!

## A utility to help you manage your Mezzmo folder and playlist data.  

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Folder Manager is a tool designed to help you manage the capabilities of Mezzmo.  This tool communicates with your Mezzmo server, maintains a listing of actors / actresses in Mezzmo (along with what movies / TV shows in which they appear), checks to see if Mezzmo has an image for them, tracks the last time the Mezzmo artwork Checker checked the status of the artwork and will fetch an image from TMDB / IMDB if none was found on Mezzmo.  The images are stored in the Mezzmo Artwork Checker IMDB and TMDB folders.  Once reviewed they can be copied to the Mezzmo server UserPoster folder and instantly become available to all Mezzmo clients. The [Mezzmo Kodi Addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will sync the image URLs on Mezzmo to all Kodi clients via the [background sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync) for Kodi [native mode](https://github.com/Conceiva/MezzmoKodiPlugin/wiki#native-kodi-mode) operation. The Mezzmo Artwork Checker has a complete set of statistics to help manage large library, has detailed reporting / logging and many other features to maximize your viewing pleasure. 


***


### Features


* Sync folder and playlist information from the Mezzmo database
* Export folder and playlist information to CSV file
* Import folder and playlist information for bulk updating of descriptions
* Update Mezzmo folder and playlist information from Mezzmo Folder Manager database
* Maintain up to 10 timestamped copies of all data for quick restoration
* Detailed logging to local logfile
* Menu driven command functions for easy usage
* Command line support for syncing with Mezzmo for automated backup operation  
* Backup Mezzmo Folder Manager database
* Native Python and Windows 64 exe formats


## Installation and usage:

-  Download the Mezzmo Folder Manager release file
-  Unzip file into an empty folder on your system
-  Ensure you have Python installed on Windows.  Minimum version 3.x (native Python usage only)
-  Edit the config.text file with the location of your Mezzmo
   database, logfile name and other settings. 
-  Open a command window and run mezzmo_folders.py or mezzmo_folders.exe<br/>
   See optional command line arguments below. 
   All commands are also available from the Mezzmo Folder Manager menu   
-  Recommended usage sequence is:
   - mezzmo_folders.exe
   - From Mezzmo Folder Manager menu:
   - sync
   - backup
   - export
   - import (only when making changes)
   - update (only when making changes or restoring data) 

   
## Command line arguments:  (Limit 1 at a time)

A limited set of commands can be passed via the command line to automate some operations.  Other functions are handled via menu driven activities.  The following commands can be passed in the form of:
<br>

mezzmo_folders.exe command


<br>

| Command        |                      Function                                                             |
|----------------|-------------------------------------------------------------------------------------------|
| sync	         |  Syncs Mezzmo folders and playlists to the Mezzmo Folder Manager database with timestamp. |
| backup         |  Creates a time stamped file name backup of the Mezzmo Folder Manager database            | 
| help           |  Mezzmo Folder Manager help                                                               |


<br>

