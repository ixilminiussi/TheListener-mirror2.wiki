### This Page will focus on how to use the SAS tool as an artist.

For now, the tool handle 2 separated things, Lighting preset for the sky, and changing niagara settings according to the current preset.

You will need to make sure that you level contain the SAS BP (`/All/Game/super-adjustable-sky/BP/BP_SuperAdjustableSky`)

To Create and display presets, you will nee to run the EUW (EditorUtilyWidget), located at `/All/Game/super-adjustable-sky/Tool/EUW_PresetSaver`

<img width="251" height="448" alt="image" src="https://github.com/user-attachments/assets/b4ce9baa-cf50-415f-a0b4-158014bb2c04" />


## Lighting

### EUW Overview

Once the EUW opened you will need to dock tw windows somwere on your screen.

<img width="260" height="456" alt="image" src="https://github.com/user-attachments/assets/03258892-972c-47a3-9d0e-60c726f1e5b8" />

The first section allow you to switch between existing sections and create new ones.

**To switch to an already existing section, click the black box, a list will show up,**

<img width="285" height="202" alt="image" src="https://github.com/user-attachments/assets/5fdd17ed-25a2-4904-aa1f-b90646883ee9" />

then just click on the one you want to test.

**To create a new one**

First, ofc alter the settings as described bellow.

Then give it a name in the "Type Preset Name Here" sub-section, and click "Add to Data Table.





If everything is connected fine, you should be eable to tweak the sky settings and it will show up in real time, to use it in gameplay, it will be ofc needed to create a preset.

**While working i strongly recommand to have the [Sky Presets](SAS-SkyPresets) Page opened somewhere so you can see what each setting exactly correspond to.**


## FXs

To Have You FXs respond to weather change, you will need to use the wrapper BP located at `/All/Game/super-adjustable-sky/BP/BP_SAS_Fx`.

This blueprint is very simple and only have 2 settings

<img width="495" height="103" alt="image" src="https://github.com/user-attachments/assets/ec9aa654-aadd-455e-b4de-7a65d36bb35c" />

The First one is where you put which niagara system youy want it to use.

The Second one is just a boolean to switch wearever the fx should be disable in low wind conditions.

**To make your niagara usable with the weather**

You curently have -only- two parameter you can get in the niagara, you don't need to chose, you can have eighter or none (why), or only one.
You will need to create those as **_User Parameters_**in you niagara.

`Precipitation` - Ammont of thing falling from the sky (for rain).
`WindAmmount` - Ammount of wind currently blowing.

For more information, please see [Sky Presets](SAS-SkyPresets)

If you need anything more please contact me (Albedo)


