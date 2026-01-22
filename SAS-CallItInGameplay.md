**This Page will focus on how to call new weather in gameplay**
_(very simple)_

First you will need to have a reference to the `BP_SuperAdjustableSky` of your level (blueprint print error if more than one are in the level).
The blueprint is located at `/All/Game/super-adjustable-sky/BP`


Then just call the event `Change Sky`

<img width="482" height="233" alt="image" src="https://github.com/user-attachments/assets/fc6636da-59e2-4479-9a38-4597c173691e" />

`Sky Name` -String- is the name of the preset to be called. (Stored in `/All/Game/super-adjustable-sky/Data/DT_Skys`)

`Over Time` -Float- is the ammont of time the BP has to blend between the previous preset and the one you are sending.

_Also see [Sky Presets](SAS-SkyPresets)_
