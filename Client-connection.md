You will need two components to install the client : 
- The DAOC official game (freely downloadable) 
- And the DAOC portal program

## On Windows10

### Installation

![download](https://user-images.githubusercontent.com/57635141/131874482-ee34d883-cd60-445c-b24f-d28d1791ccff.PNG)

Download the Dark Age of Camelot game client on the [official website page](https://www.darkageofcamelot.com/downloads). <br>
Then, install the game on a dedicated folder on your machine (note: you don't need to create an account). <br><br>

![download-portal](https://user-images.githubusercontent.com/57635141/131875131-20044ae3-91ed-48bd-bffa-87d82f798c72.PNG)

The DAOC Portal installation requires some manual actions as explained below.<br>

Download the <b>[DAOC Portal client zip version](https://www.mediafire.com/file/yzoz22lugdjt4dz/DAoC_Portal.zip/file)</b>.<br> There's an [MSI installer file](https://sourceforge.net/projects/dolserver/files/DAOC%20Portal/DAoCPortalSetup.msi/download) available however I recommend to download the zip version to avoid any issue as indicated on this [Los Ojos Rojos article](http://losojos-001-site1.btempurl.com/Guides/Server/win10server). <br>

As of today, the official game client is using the version 1.127 of the game.dll. This version is not fully compatible with the latest DOL Server, that's why you will need to downgrade this file : download the [corresponding zip archive](https://www.mediafire.com/file/q3f8cbq1ir3zmzr/game-dll.zip/file) which is containing some older versions of the game.dll (1.109, 1.124, 1.125) and extract it in a specific folder.<br>

Go to your Dark Age of Camelot install directory and rename the existing "game.dll" to "game-1127.dll". Then copy the "game-1125.dll" from the previous archive to the "game.dll" of your Dark Age of Camelot folder.<br>

That's it ! We are now ready for the setup.<br>
<br>

### Setup

We recommand to create a shorcut of the "portal.exe" program on your desktop :<br>

![Portal](https://user-images.githubusercontent.com/57635141/131878462-c890119e-ffa2-4615-ad71-215b9c215cdc.PNG)
<br>

Then launch the DAOC Portal program : <br>
![Portal-1](https://user-images.githubusercontent.com/57635141/131878559-1717844b-71ee-4d29-a5aa-aa9553bc736e.PNG)






## On Linux 