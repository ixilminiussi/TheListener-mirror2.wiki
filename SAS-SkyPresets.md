Sky presets are juste a set of values stored in a Data Table (located in `/All/Game/super-adjustable-sky/Data/DT_Skys`)

_More settings can be added on demande, ask me (Albedo)_

* **'Preset Name'** - Just the row name - String- not even in the structure.

* **Storm Ammount** - Float - (r: 0:1) - ammount of storm in the sky. Will allow make the thunder spawn (NYI)

* **Sky Coverage** - Float - (r: -1:inf) - ammount of clouds on the sky.

* **Wind Intensity** - Float - (r: 0:inf) - ammount of wind, clouds start rly visibly moving at 0.8

* **WindMap** - Texture - NYI

* **Precipitation** - Float - (r: 0:inf) Ammont of thing falling from the sky (See with fx artists)

_Note : i strongly recommand doing a meeting with all the FX artist to see if this value should have a normal range of 0-100 or 0-1. Currently the setting is multiplied by 100 before being passed to the FXs (to fit a 0-1 range and match niagara spawn rate)_





* **Sun Intensity** - Float - (r: 0:inf) Intensity of the dirlight of the sun.

* **Sun Color** - Color - Color of the dirlight of the sun.

* **SunSourceAngle** - Float - (r: 0:inf) Source Anle of the dirlight of the sun.

* **SunSoftSourceAngle** - Float - (r: 0:inf) Soft Source Anle of the dirlight of the sun.

* **SunAngle** - Vector - Angle of the sun





* **Moon Intensity** - Float - (r: 0:inf) Intensity of the dirlight of the moon.

* **Moon Color** - Color - Color of the dirlight of the moon.

* **MoonSourceAngle** - Float - (r: 0:inf) Source Anle of the dirlight of the moon.

* **MoonSoftSourceAngle** - Float - (r: 0:inf) Soft Source Anle of the dirlight of the moon.

* **MoonAngle** - Vector - Angle of the moon



* **SkylightIntensity** - Float - (r: 0:inf) - Intensity of the Skylight

* **SkylightColor** - Color - Color of the skylight light


* **Fog height** (Misspled Hight) - Float - (r : -inf:inf) z position of the exponetial height fog.

* **Fog Density** - Float - (r : 0:5) - Density of the fog.





