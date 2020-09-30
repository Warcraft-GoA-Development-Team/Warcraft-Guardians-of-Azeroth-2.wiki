We use [_**This Tool**_](https://forum.paradoxplaza.com/forum/threads/tool-map-filler-for-ck3.1425283/page-2), so take a look. It should explain a lot before starting.

Also, you should enable [_**Debug Mode**_](https://ck3.paradoxwikis.com/Console_commands#Debug_mode)

## Steps to add provinces:
- First, open `Warcraft-Guardians-of-Azeroth-2\map_data\provinces.png`.
- Add new colours on the map (try to stick to one colour pallet per region). Better don't do more than one region at a time. Otherwise, your work may become a mess.
- Save everything, open the game.
- It should report in `Documents\Paradox Interactive\Crusader Kings III\logs\error.log` which colours on the map are undefined. Thus you will find out colour tags you just added.
- You may copy these colour tags and past in a new file where we will do some magic using Notepad++:
   - Click _**Search > Find > Replace**_.
   - Switch _**Search Mode**_ to _**Extended**_.
   - Find `)` and replace it with `\n`.
   - Find `(` and replace with nothing.
   - Find ` ` (space) and replace with `\t`.
- Now you can copy these colour tags to `Warcraft-Guardians-of-Azeroth-2\_mapFiller\provinceDef.xls`. Copy colour tags at the end or somewhere in between in case you add provinces to an existing region (so all region provinces will be together).
- After copying, set province IDs (the B column).
- 