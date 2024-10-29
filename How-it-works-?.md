Updated October 29, 2024

[Mezzmo](http://www.conceiva.com/products/mezzmo/default.asp)is a powerful and flexible Windows based media server that lets you stream all your media to your devices and web browsers inside your home and [outside your](http://www.mezzmo.com/wiki/doku.php?id=streaming_outside_your_home) home. Install Mezzmo onto your PC or laptop and start streaming all your files in minutes! The Mezzmo Folder manager is a tool designed to work with Mezzmo and the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) to enrich your viewing experience and make it much easier to manage Mezzmo folders and playlists.  

![mezzmo_folders2](https://github.com/user-attachments/assets/365192c6-3b8b-43d8-b896-0b91917d9d67)

Mezzmo provides a number of great tools for [managing your library](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Library) but a large Mezzmo library can be challenging.  Also with the powerful editors in Mezzmo and the parent / child hierarchy it is possible to edit a bunch of child folders or playlists accidentally. I did that myself, which because the genesis for the idea to write this tool.  With the Mezzmo Folder Manager you can keep multiple copies (up to 10) of your Mezzmo playlist / folder information and quickly make mass edits or roll back to a prior version, all without having to use the [Mezzmo database backup / restore](http://www.mezzmo.com/wiki/doku.php?id=backup_restore_mezzmo_database) facility. 

The Mezzmo Folder Manager runs on a Windows PC with Python 3.x loaded or as a standalone Windows 64 exe program (which doesn't require Python to be loaded).  The Mezzmo Folder Manager database syncs with Mezzmo's database and timestamps the synchronized data.  Then you can export the data with a CSV export and use tools like Excel and similar to quickly view the data.  If you want to make a change you can update the description fields and then import the data back into the Mezzmo Folder Manager.  Lastly, you can update Mezzmo with the new data using the update command.  

The process is all menu driven to make it easy to use and most functions take only 1-2 seconds to execute, even on large libraries.  Below are some common screenshots.

**Main Menu**

![main_menu1](https://github.com/user-attachments/assets/fcdc0e8f-d717-44eb-845d-0844373ffa68)

**Sync**

![sync1](https://github.com/user-attachments/assets/9c1dcc25-67bb-4a42-b464-3152f8701b23)

**CSV Export**

![export1](https://github.com/user-attachments/assets/5f7efffe-7a1f-4a59-98b8-67dc85440f63)

![export3](https://github.com/user-attachments/assets/bf8c7039-0edd-427c-b394-d9d81935c36b)


<br>