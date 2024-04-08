Welcome to the K2-D2 User Guide

The K2-D2 is a set of pilot Tools that can replace all Kerbalnaut actions on the vessel.
It mainly plays with Throttles, SAS and Time-Warp to compute the (almost) optimum way to rotate and burn.


The current Version (1.0.0) can 
* [Node](Node.md) : Execute Maneuver Nodes 
* [Lift](Lift.md) : A simple Lift-Off pilot with custom ascent profile. 
* [Landing](Landing.md) : Detect if there is a collision and try to land the closer to this point
* [Dock](Dock.md) : fly by choosing your vertical speed, very costly in fuel. but it creates a full new game play.
* [Attitude](Attitude.md) : tries to maintains attitude in a chosen direction, usefull for planes

# Main Window 

The Main Window can be opened in Flight View and Map Viex Only.

Use `Alt+O` ShortKey to open it or using the AppBar

![MainWindow@0 7x](https://github.com/cfloutier/k2d2/assets/11272483/46d36c00-ce0c-42cf-a019-b65d17d6e992)

The Window can be dragged and the position is saved in settings file

* **Close** : Closes the window.
* **Tabs** : Each tab point to a Pilot. If the pilot is active a green light bar is shown. 
* **Pilot** : Shows selected Pilot controls and settings
* **Settings** : The Settings is opened with the gear Icon. Each Pilot has it's own setting page (if needed). 

The settings are saved in the Mod/foldder (`Kerbal Space Program 2\BepInEx\plugins\K2D2`) if not found on start it will be rebuild.

The full description of each settings is on each Pilot documentation.

The "About" Tab is shown only when settings is on. You can reset the whole settings value there. 
You can also reset the settings of each pilot on it's own tab.
The `Debug Mode` adds many debug line in each pilot console window.
