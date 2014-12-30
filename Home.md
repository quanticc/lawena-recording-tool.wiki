![Lawena Recording Tool](http://i.imgur.com/dlRdaeA.png)

**Version 4.1 Released** Rebuilt included HUDs (killnotices & medic)

**Downloads:** 
[Recommended Release](https://github.com/iabarca/lawena-recording-tool/releases/latest) (v4.1.5 - 24.1 MB zip file)

**Please read our [Instructions and FAQ](../Instructions) before asking for help, also check out the [Known Issues](http://code.google.com/p/lawenarecordingtool/#Known_Issues) below!**

## What's this?

A simple [Java 7+](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html) tool which greatly enhances your TF2 image quality for recording purposes, with surprisingly little performance loss compared to other such configurations. Basic recording support with key bindings to facilitate the recording process.

Easy-to-use and no install required. This tool does not interfere with your regular TF2 configuration, HUD or launch options. Requires [Steam](https://steamcommunity.com/) in order to run.

![Main Window Preview](http://i.imgur.com/kXHsYDu.png)

## Features

* Insane max quality graphics configuration. 
* Recorded files are saved to the directory of your choosing for comfort and order.
* Options to enable/disable various game elements which may be unnecessary in the context of a movie.
* Includes built-in moviehuds with different levels of simplicity.
* Supports custom HUDs/materials/models/etc to add a personal touch to your movies.
* Includes a set of built-in skyboxes, and supports custom skyboxes via simple drag-and-drop.
* SteamPipe folder structure support.
* [VDM](../VDMtutorial) file support for automatic movie recording process.
* [SrcDemo2](http://code.google.com/p/srcdemo2/) support.

## Known Issues

* If you have your own class configs with "bind" command in them, you can lose some of the lawena's own keybindings, because class configs get recorded into the .dem files. Just check out recbindings.cfg and execute the equivalent console command.
* Selecting your own custom/mystuff/cfg files to load into TF2 can cause loss of recording quality and lawena's keybindings.
* Some keybindings might be missing, an alternative is to type "startrecording" into the console, otherwise check out you're not playing a demo that rebinds some keys and if it does, edit recbindings.cfg inside lawena cfg folder accordingly to solve it.
* Custom HUDs can trigger a "Failed to restore files" due to a locked file (Steam/Windows issue?). In case your custom files somehow get misplaced and disappear upon restoring, there are backup archives of your custom files in your tf folder named lawena-user._timestamp_.bak.zip.


## Credits

Graphical .cfg files are almost entirely based on [Chris' maxquality](https://chrisdown.name/tf2/) config, with very slight tweaks (such as disabling multicore rendering to prevent the game from crashing while viewing demos).

Built-in HUDs like Killnotices only and Medic HUD were made for Lawena by [mih](http://steamcommunity.com/profiles/76561198023136325) and they are hosted in this [GitHub repo](https://github.com/Kuw/recordinghuds). Thank you very much.

Most Skyboxes are from [komaokc](http://gamebanana.com/members/submissions/textures/289553) and the rest are from the PLDX recording tool.

This project was started by Montz and is currently maintained by [Quantic](http://steamcommunity.com/id/thepropane). (since June 2013)

In case of issues, questions or feature requests you should [create a GitHub issue](https://github.com/iabarca/lawena-recording-tool/issues). I don't monitor forum threads anymore.

## Version History

Releases through the auto-updater: https://github.com/iabarca/lawena-recording-tool/releases

Latest changes to repository: https://github.com/iabarca/lawena-recording-tool/commits

Older releases by Montz: [VersionHistory here](../VersionHistory)