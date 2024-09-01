We are now ready to launch our server.

## ![win](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/8eef216c-58da-4524-ae7d-f510c66e2cbf) On Windows10

Go in the release directory of your DOL server and launch the server : 

    DOLServer.bat

A DOS console should appear and after a few minutes the message "GameServer is now open for connections!" is displayed to confirm the server is running fine : 

[[/images/launch-1.png]]

Nice job !

If your server is stopped after the "Current UPnP mappings" message in the log, then you will need to deactivate the UPnP setup.<br>
In the config/server.xml, change the below setup to False:  

`Setting <EnableUPnP>False</EnableUPnP>`

___

## ![debian](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/fefc514d-e1c4-4c33-9705-53e5bb354b8f)  On Linux (dotnet)

Go in the release directory of your DOL server and launch the program "DOLServer" via dotnet command : 

    DOLServer.sh

After a few minutes the message "GameServer is now open for connections!" is displayed to confirm the server is running fine. 

Well done !
___

## ![macos](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/6303a6dc-2125-493e-8610-cf3af4636c5e) On MacOS (dotnet)

Go in the release directory of your DOL server and launch the program "DOLServer" via dotnet command : 

    DOLServer.sh

After a few minutes the message "GameServer is now open for connections!" is displayed to confirm the server is running fine. 

Nice !

___

## ![mono](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/7f11ec16-b2d1-4c97-bcb8-4d4d901b3f88) Old version using mono

Go in the release directory of your DOL server and launch the program "DOLServer.exe" via mono : 

    mono --gc=sgen --server DOLServer.exe

After a few minutes the message "GameServer is now open for connections!" is displayed to confirm the server is running fine : 

![linux-launch-1](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/18849740-2ab6-43da-8d46-4abb9a884421)

Great job !




