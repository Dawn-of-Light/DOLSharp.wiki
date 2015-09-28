# Gamer Server Scripts (with Super Powers)

Game Server Scripts is a the mechanism we use in DOL Server for Dynamically Compiled Modules, relying on C# compiler to gather source files in server's script directory and build a binary DLL without using a Development tool chain.

You should find the base *./scripts* directory at root path of your DOL Server Setup, already containing some dynamically loaded C# scripts that extends "Core" capabilities with some Startup Behavior or other Database Migration if needed.

DOL Server can rely on Attribute Searching to automatically load external resources from Game Server Scripts and add in-game features without any changes to Server "Core" classes.

Any time you want to modify or add some features to your own Game Server you should try to build your changes into a Game Server Scripts module, to allow easier distribution and keep in sync with DOL Revision Repository for easier update merges.