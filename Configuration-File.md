Last updated October 29, 2024, 2024

<br>

The Mezzmo Folder Manager comes with a [sample configuration file](https://github.com/jbinkley60/MezzmoFolderManager/blob/main/config.txt).  Before using the Mezzmo Folder Manager, you will need to review the file and modify for your environment.   

<br>


| Setting Option        |                         Definition and proper usage                                                 |
|-----------------------|-----------------------------------------------------------------------------------------------------|
| v:\Mezzmo\            | The is the path to your Mezzmo database file from the PC running the Mezzmo Folder Manager          |
| logfile.txt           | This is Mezzmo Folder Manager logfile which is used for troubleshooting                             |
| 10                    | Backup copies to keep (0-10) of Mezzmo sync and imported data                                         |
| No                    | Automatic sync on Mezzmo update with changes (Yes or Y to enable)                                   |


**Notes**

* This tool does not modify the your Mezzmo database but it does read from it, please backup your Mezzmo database before using the Mezzmo Folder Manager
* It is also highly suggested to run this tool with the Mezzmo server service stopped and the Mezzmo GUI shutdown to avoid any potential database contention.  When performing an update function you will be prompted to ensure they are stopped and shut down.



<br>
<br>
<br>