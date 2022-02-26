Here we share guidelines and info sources for the map modding.

# File Formats
- `colormap.dds`: no compression, RGB8 format, generate mipmaps

# Tips
- In `heighmap.png`, the water level starts on 14 RGB.
- To see `special_building` locators, you have to start the game normally and then open `map_editor` via the console command.
- `heighmap.png` can be edited via any image editor like GIMP or Photoshop. It's useful when you need to overlap a map you're using as a reference. _**BUT**_ be careful overlapping. Proportions of our continents don't always fit the WoW.

# Important Rules
- Due to you working on the same images, _**THERE MUST BE ONLY ONE WIP TERRAIN BRANCH**_. This is done to avoid conflicts. _**ASK YOUR TEAMMATES FOR THE CURRENT WIP TERRAIN BRANCH.**_
- You must _**Commit**_ and _**Push**_ your changes right after you make them. This is done to avoid conflicts with other cartographers.
- You must _**Fetch**_ and _**Pull**_ changes before starting work. This is done to avoid conflicts with other cartographers.
- Make sure you don't work on the map at the same time. Ask other cartographers if they have unpushed changes.

# Guidelines
- Your main tool is the [In-Game Map Editor](https://ck3.paradoxwikis.com/Map_modding#Getting_Started), your main goal is to make Azeroth pretty!
- [Map Modding](https://ck3.paradoxwikis.com/Map_modding), explains how to tweak pretty much every part of the map, but if you have questions, feel free to ask the team.
- [How to Add Provinces](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-Add-Provinces), if you don't mind drawing (you don't need art skills) new provinces.
- Using the [Debug Mode](https://ck3.paradoxwikis.com/Console_commands#Debug_mode) and clicking _**Reload Textures**_ in the console, you can reload files like `colormap.dds`.
- `colormap.dds` allows to color textures to make regions with unique colors like red deserts of Durotar or Badlands.
- We don't base our mountain ranges on WoW. They exist there for the gameplay reason of separating quest locations. Mountains in CK3 isolate realms and hurt game dynamics and shouldn't be welcome.
- Don't make tress of high density. They make the game lag when you look at it so players are forced to disable trees at all.


# Tools
- [GIMP](https://www.gimp.org/), a free image editor that allows you to edit pretty much every file format.
- Photoshop, if you have it and got used to it, it works too. To edit `.dds` file you will need this [NVIDIA Plug-in](https://developer.nvidia.com/nvidia-texture-tools-exporter).
- [Interactive WoW Map](https://wow.tools/maps), a tool that allows you to look at Azeroth from above.

# Auto Nudge Settings
WIP