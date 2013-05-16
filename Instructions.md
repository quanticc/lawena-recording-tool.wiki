Just extract the .rar in whichever folder you like. Start Steam and then double click **lawena.jar** to run the tool.

The first time you run it, it will ask you to locate your tf2 directory. It's the one located in "\Steam\steamapps\common\team fortress 2\tf". Choose it and click on the "Open" button. After that, it will ask you to select a directory to store your movie files (everything you record). You can manually edit 'settings.lwf' with the notepad. To use a custom HUD for recording, copy said HUD's resource and scripts folders into "\hud\custom" and then choose Custom HUD in the HUD settings. To use a custom skybox for recording, copy said skybox's .vtf files (not the .vmt files) into "\Skybox" before launching lawena and the tool will automatically detect it and generate a preview for it.

### Recommendations

* Make a backup of your **cfg** and **custom** folders, just in case.
* If you ever need to change the tf or movie directory, simply delete **tfdir.lwf** from your lawena folder and the next time you start the tool, it will ask you again for these folders. 

### Keybindings

The tool provides the following bindings:

* **Numpad Plus** - Switch to third person
* **Numpad Minus** - Switch back to first person
* **Numpad 2** - Back view (only in third person)
* **Numpad 8** - Front view (only in third person)
* **Numpad 5** - Toggle camera distance (only in third person)
* **Numpad 0** - Toggle camera pitch (only in third person)
* **Numpad 1** - Back-Left view (only in third person)
* **Numpad 4** - Left view (only in third person)
* **Numpad 7** - Front-Left view (only in third person)
* **Numpad 3** - Back-Right view (only in third person)
* **Numpad 6** - Right view (only in third person)
* **Numpad 9** - Front-Right view (only in third person)
* **N** - Locks viewmodels so that if they were enabled when you press the key, they stay on and can't be disabled, and viceversa. This setting is overridden by restarting TF2
* **M** - Locks default crosshair so that it cannot be changed. This setting is overridden by restarting TF2
* **R** - Enables/disables ragdolls.
* **UP ARROW** - Increases the recording frame rate
* **DOWN ARROW** - Decreases the recording frame rate
* **P** - Starts recording a series of .tga files and their respective .wav file. Each series is named XY_ where X is a letter and Y is a number between 1 and 15. This same key stops recording. All .tga and .wav files are recorded to the folder of your choosing. 