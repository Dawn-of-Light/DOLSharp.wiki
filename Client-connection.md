You will need two components to install the client : 
- The DAOC official game (freely downloadable) 
- The DAOC portal program

## ![win](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/8eef216c-58da-4524-ae7d-f510c66e2cbf) Connect from Windows10

### Installation

![download](https://user-images.githubusercontent.com/57635141/131874482-ee34d883-cd60-445c-b24f-d28d1791ccff.PNG)

Download the Dark Age of Camelot game client on the [official website page](https://www.darkageofcamelot.com/downloads). <br>
Then, install the game on a dedicated folder on your machine (note: you don't need to create an account). <br><br>

![download-portal](https://user-images.githubusercontent.com/57635141/131875131-20044ae3-91ed-48bd-bffa-87d82f798c72.PNG)

The DAOC Portal installation requires some manual actions as explained below.<br>

Download the <b>[DAOC Portal client zip version](https://www.mediafire.com/file/edbbn4rhhcarrfd/[DAOC_Portal](https://www.mediafire.com/file/edbbn4rhhcarrfd/DAOC_Portal.zip/file).zip/file)</b> (there's an MSI installer file available however the zip is the better solution). <br>

That's it ! We are now ready for the setup.<br>

> [!WARNING]  
> Optional step: As of today, the official game client is using the version 1.128 of the game.dll. If you have some issues with this version, you can downgrade this file : download the [corresponding zip archive](https://www.mediafire.com/file/q3f8cbq1ir3zmzr/game-dll.zip/file) which is containing some older versions of the game.dll (1.109, 1.124, 1.125) and extract it in a specific folder.
Go to your Dark Age of Camelot install directory and rename the existing "game.dll" to "game-1128.dll". Then copy the new dll from the download to the "game.dll" of your Dark Age of Camelot folder. <br>

<br>

___

### Setup

We recommend to create a shortcut of the "portal.exe" program on your desktop :<br>

![Portal](https://user-images.githubusercontent.com/57635141/131878462-c890119e-ffa2-4615-ad71-215b9c215cdc.PNG)
<br>

Then launch the DAOC Portal program : <br><br>
![Portal-1](https://user-images.githubusercontent.com/57635141/131878559-1717844b-71ee-4d29-a5aa-aa9553bc736e.PNG)

A list of existing Freeshards should be displayed.<br><br>

Go to the "File" menu and select "Settings" : <br>

![Portal-2](https://user-images.githubusercontent.com/57635141/131878834-dd43c0bd-780c-4d54-b10a-3bf48fcd83ca.PNG)

Indicate the DAOC installation directory and validate : <br>
![Portal-3](https://user-images.githubusercontent.com/57635141/131879023-415324d0-6bf0-4d83-a997-26503aea6205.PNG)

Go to the "Custom Shards" tab and right click with "Add Server" : <br>
![Portal-4](https://user-images.githubusercontent.com/57635141/131878958-b8d1fffe-0873-47aa-a5ce-bdf572cddaa7.PNG)

Fill the Server name, description, IP and port (defaulted to 10300) : 

![Portal-5](https://user-images.githubusercontent.com/57635141/131879280-5fc4b0c8-a17a-4164-b8fc-261b6560f5ba.PNG)

Verify your server is recognized with right click "Ping" : 

![Portal-6](https://user-images.githubusercontent.com/57635141/131879445-31a04cbf-e4b9-451e-8931-6ef45d6556fc.PNG)

If everything is fine, a green dot should be displayed before the server name !<br>

Now click on the server name and indicate your new account name and the corresponding password : 

![Portal-7](https://user-images.githubusercontent.com/57635141/131879672-ee8d3385-4eff-48be-918a-560d30b4c501.PNG)

By default, the account will be automatically created the first time you logged in.<br>

Click on "Play!".<br>

If everything is OK, you should see the corresponding client version displayed at the top of the screen without any error message : 

![Portal-9](https://user-images.githubusercontent.com/57635141/131879997-dc75ab10-efba-483f-beb5-591997b7ed45.PNG)

And the realm screen should appear : <br>

![Portal-10](https://user-images.githubusercontent.com/57635141/131880108-7e4f3625-c1c5-464d-96df-d1f9f4e3bba1.PNG)

Well done, you can now select your realm and create your first character !

![Portal-11](https://user-images.githubusercontent.com/57635141/131880203-e636a46f-b58e-4deb-99c2-fab401275b99.PNG)

Please note you can create until 10 characters per realm with your account.<br>

___

### Alternative method to DAOC Portal GUI

You can use the "connect.exe" command available in the DAOC Portal folder to connect to your server.<br>
Copy the content of the DAOC portal folder to your Dark Age of Camelot folder.<br>

Then open a DOS console and type the below command : <br>

`connect.exe game.dll 192.168.1.25 myaccount mypass`

The below information must be indicated : <br>
- game.dll : the name of the game.dll to use
- 192.168.1.25 : the local IP address of your server 
- myaccount : the account to use to log in
- mypass : the account's password 

___

## ![debian](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/fefc514d-e1c4-4c33-9705-53e5bb354b8f) Connect from Linux 

Wine or Lutris can be used for that purpose

In order to use "connect.exe", install first dotnet40

`winetricks dotnet40`

Then put the connect.exe and game-1125.dll files into the DAOC game folder, and then connect to the server:

`wine connect.exe game-1125.dll <server IP> user password`

Example of Lutris configuration:

<img width="852" height="260" alt="lutris" src="https://github.com/user-attachments/assets/ada49653-438a-49c2-a950-3fdcb8773c5b" />

<img width="637" height="318" alt="Lutris_connect" src="https://github.com/user-attachments/assets/6ecf9f87-2a4a-4d43-a7bb-f7caebfa78be" />


Client launched from Debian/Lutris and connected to local Debian/MariaDB/DOL Server : 

<img width="1026" height="807" alt="Capture d’écran du 2026-01-08 11-09-01" src="https://github.com/user-attachments/assets/7b59fe4f-9bfb-40e0-9ba7-6e0ff9e740fd" />


___

## ![macos](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/6303a6dc-2125-493e-8610-cf3af4636c5e) Connect from MacOS 

Wine32on64 will be needed on MacOS equal or above to Mojave : https://github.com/Gcenx/homebrew-wine

Once wine is installed, copy the connect.exe command into the system main directory ($HOME/.wine/drive_c/) and the DAOC client can be launched with : 

`wine connect.exe "<dll directory location>" <server IP> user password`

You can also use PlayOnMac but it requires some tricks :)


