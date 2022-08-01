We have the database created with our server data content in it. The next step is to retrieve the DOL Server to be launched.

## On Windows10

Go to the [DOL github repo](https://github.com/Dawn-of-Light/DOLSharp) where you should find a release section : 

[[/images/dol-1.png]]

Click on the latest release available and download the <b>"DOLServer_net45_Release.zip"</b> : 

![Release](https://user-images.githubusercontent.com/57635141/169348395-26f0d8ef-908f-40b2-8ede-4a85c44debc7.png)


Extract this archive file in a dedicated directory for your DOL server.

## On Linux

Proceed on the same way than for Windows10, via the [DOL github repo](https://github.com/Dawn-of-Light/DOLSharp), and download the archive release named <b>"DOLServer_net45_Release.zip"</b>.

Extract this archive file in a dedicated directory for your DOL server.

## On MacOS

Proceed on the same way than for Windows10, via the [DOL github repo](https://github.com/Dawn-of-Light/DOLSharp), and download the archive release named <b>"DOLServer_net45_Release.zip"</b>.

Extract this archive file in a dedicated directory for your DOL server.


## Alpha release for NetCore

An alpha release is available for .NetCore. 

Click on the latest release available and download the <b>"DOLServer_NetCore_Alpha_Debug.zip"</b> : 

![Release](https://user-images.githubusercontent.com/57635141/169348395-26f0d8ef-908f-40b2-8ede-4a85c44debc7.png)

Extract this archive file in a dedicated directory for your DOL server.


## Alpha release for NAS Synology

As a prerequisite, you will need : 
- MariaDB installed (standard package available)
- Dotnet 6 installed (package available from https://synocommunity.com/packages)
- At least 4 Gb of memory on your NAS 
- DSM 7 and braswell architecture

To install Dawn-of-Light package, add the URL http://digital.box.free.fr/dsm7 in the packages source preferences under DSM7.

If your model of NAS is braswell based, you should see the package available in the community tab : 

<img width="1085" alt="paquets" src="https://user-images.githubusercontent.com/57635141/169817416-cb72d11e-8100-4632-a018-a395581c0f72.png">

Click on the package and the "Install" button.

<img width="559" alt="install-1" src="https://user-images.githubusercontent.com/57635141/169817983-b82410bb-c954-4d6a-be89-9f48817dbdb1.png">

Then you should see a warning message to confirm.

Once done, you need to indicate in the below screen your MariaDB user (root is default), password, port (3306 is default) and your NAS local IP address : 

<img width="693" alt="install-3" src="https://user-images.githubusercontent.com/57635141/169818318-0121def4-5e92-450a-b366-7621c9b26ddd.png">

The next screen is about the database content feeding for the game content (monsters, classes, spells, zones...) : a database named "dol" will be created for that.

Tick the first option to retrieve the data from the community project [Eve of Darkness](https://github.com/Eve-of-Darkness/db-public)

<img width="690" alt="install-4" src="https://user-images.githubusercontent.com/57635141/169818872-e24ef96c-2981-42e8-9fae-bcbd79575ff8.png">

Please note that if you uninstall the package and install it again, you just need to tick the second option. Indeed the dol database is not deleted when the package is uninstalled.

Confirm the next screen to install and launch the server.

The server will take a few minutes to be installed (database feeding) and a few minutes to be launched completely.

<img width="550" alt="launch-1" src="https://user-images.githubusercontent.com/57635141/169819390-7bb51260-20f1-4a7d-9357-5cc43ef0069b.png">

You can check that the server is really started by checking the logs : 

```
 cd /var/packages/dol/var 
 cat dol.log | grep "Server is now open"
```

<img width="477" alt="launch-2" src="https://user-images.githubusercontent.com/57635141/169819842-152be2df-ca29-4329-b08a-39c250b42177.png">

If it's not the case, you can launch the below command : 

```
  tail -f dol.log
```

And check to have the message indicating the server is waiting for connections : 

<img width="643" alt="launch-3" src="https://user-images.githubusercontent.com/57635141/169820023-4d5ef00e-51d7-4e6c-93a5-f59319e15f86.png">

The server should take around 1.2 Gb of memory : 

![memory](https://user-images.githubusercontent.com/57635141/169821887-58d639ba-858e-4e95-b89f-6c5b706773d8.png)


A last note : if you need to uninstall completely DOL on your NAS, you will need to remove manually the dol database : 

```
  mysql -u root -p 
```

Then : 

```
 drop database dol;
```
