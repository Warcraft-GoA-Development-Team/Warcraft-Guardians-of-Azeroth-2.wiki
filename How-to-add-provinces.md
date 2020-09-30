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
- Now we need to find out where our provinces are located, so set them Test names (the F column) and lieges (the H-K columns).
- Save the spreadsheet and run the Map Filler tool.
- Open the game, new provinces should be there and you should be able to see their IDs.
- When we know where provinces are located, it's time to set cultures, religions and lieges in the spreadsheet:
  - For names, you may take a look at [This Site](https://www.fantasynamegenerators.com/world-of-warcraft.php). I use character names for provinces, yes.
  - Don't forget that you can run the tool and open the game to see intermediate results. It may be needed
- When everything is ready, run the tool the last time, open the game and check everything is correct.

