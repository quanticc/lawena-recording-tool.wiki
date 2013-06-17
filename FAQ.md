**TF2 is crashing when it's run from the tool! What can I do?**

First, *Validate* your game cache and retry. It solves almost all crashing issues reported yet. If it persists, contact me in Steam or report an [issue](https://github.com/iabarca/lawena-recording-tool/issues) with the lawena.log file that the tool created and we'll figure it out together.

**When I load a demo my TF2 crashes with this message: "Engine error: Model models/Gibs/wood_gib01e.mdl not found and models/error.mdl couldn't be loaded"**

If you are using version 3.1.1, fix this error by extracting [this](https://www.dropbox.com/sh/lfyio7gxaf1gml3/VmgfVWlY-m/default_cfgs.zip) file to your lawena folder. That error is caused if lawena is missing some default cfg files.

**The tool is asking me for permission to edit my registry! Is this normal?**

Yes, it's the only way to ensure that you recover your previous directx level on tf2. Otherwise, you'll be stuck at dxlevel 98. (the key is HKEY_CURRENT`_`USER\Software\Valve\Source\tf\Settings\DXLevel`_`V1)

**I ran TF2 through the tool, and when I tried to run it normally afterwards, my whole config was gone! What can I do to recover it?**

Just open the tool once again and then close it. That should restore your cfg, hud and sounds to normal. UNDER NO CIRCUMSTANCE SHOULD YOU EVER DELETE FOLDERS WITH NAMES THAT START WITH 'lwrt'.

**The tool is running lots of vbscripts! Is this normal?**

Yes, it's the same script running over and over to check if your tf2 is still running, don't worry.
