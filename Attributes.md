# Attributes

DOL Server will look for the Following Attributes in your Assemblies to trigger specific behaviors.

Using Attributes tagging when extending "Core" Features is the best way to keep modifications to a minimum and prevent the need of changing low-level classes source file.

## Game Server Scripts Enabled Attributes

* **ScriptLoadedEventAttribute** / **ScriptUnLoadedEventAttribute**

Usage : Static Methods triggered before Game Server is Started / Stopped, ideal use case is features initializations making sure Core dependencies are available.

    [ScriptLoadedEventAttribute]
    public static void ScriptLoaded(DOLEvent e, object sender, EventArgs args) { }
    [ScriptUnloadedEvent]
    public static void ScriptUnloaded(DOLEvent e, object sender, EventArgs args) { }

* **GameServerStartedEventAttribute** / **GameServerStoppedEventAttribute**

Usage : Same as above except Methods are triggered on Game Server Start / Stop.

* **CmdAttribute**

Usage : Targets Classes Implementing ICommandHandler Interface, automatically discover available in-game _slash_ Commands for Player or Privileged Accounts.

    [CmdAttribute("&serverinfo", ePrivLevel.Player, "Shows information about the server", "/serverinfo")]
    public class ServerInfoCommandHandler : AbstractCommandHandler, ICommandHandler { }

* **DataTable**

Usage : Targets Classes derived from DataObject, registering them as Database Table. DataTable class are used to auto-create a Database Table at startup, obeying _DataElement_ / _PrimaryKey_ / _Relation_ Attributes to build the table definition.

    [DataTable(TableName = "TownCrierMessages")]
    public class TownCrierMessage : DataObject { }

_Warning_ : TableName has to be Unique through all Project, when building your own module try to use some prefix to prevent collision.
