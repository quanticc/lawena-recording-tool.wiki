Collection of commands that help your movie creation process. Lines starting with ``alias`` are used to lock a certain value in case you have a config that tries to overwrite them while your demo is playing.

## Disable tutorial/help prompts
```

## Force gibs/blood
```
violence_agibs 1
violence_hgibs 1
violence_ablood 1
violence_hblood 1
alias violence_agibs ""
alias violence_hgibs ""
alias violence_ablood ""
alias violence_hblood ""
```

## Fix for blocky textures
```
mat_filtertextures 1
mat_filterlightmaps 1
alias mat_filtertextures ""
alias mat_filterlightmaps ""
```

## Fix for buggy jigglebones
```
cl_jiggle_bone_framerate_cutoff 0
alias cl_jiggle_bone_framerate_cutoff ""
```

## Fix for crosshairs while zoomed in
```
// Remove crosshair while zoomed in, use 0 to enable the crosshair while zoomed in
tf_hud_no_crosshair_on_scope_zoom 1
alias tf_hud_no_crosshair_on_scope_zoom ""
```







