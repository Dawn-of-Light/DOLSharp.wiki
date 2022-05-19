We are now ready to launch our server.

## On Windows10

Go in the release directory of your DOL server and launch the program "DOLServer.exe".

A DOS console should appear and after a few minutes the message "GameServer is now open for connections!" is displayed to confirm the server is running fine : 

[[/images/launch-1.png]]

Nice job !

## On Linux 

Go in the release directory of your DOL server and launch the program "DOLServer.exe" via mono : 

    mono --gc=sgen --server DOLServer.exe

After a few minutes the message "GameServer is now open for connections!" is displayed to confirm the server is running fine : 

[[/images/linux-launch-1.png]]

Great job !


## On MacOS 

Go in the release directory of your DOL server and launch the program "DOLServer.exe" via mono : 

    mono --gc=sgen --server DOLServer.exe

After a few minutes the message "GameServer is now open for connections!" is displayed to confirm the server is running fine. 

Nice !


## Alpha release for NetCore

Go in the release directory of your DOL server and launch the program "DOLServer.exe" via dotnet command : 

    dotnet DOLServer.dll

After a few minutes the message "GameServer is now open for connections!" is displayed to confirm the server is running fine. 

Well done !

