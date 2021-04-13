We use [_**This Tool**_](https://forum.paradoxplaza.com/forum/threads/tool-map-filler-for-ck3.1425283/page-2), so take a look. It should explain a lot before starting.

After you place the tool in some folder, you have to open `config.properties` and edit `moddirectory` and `installdir` paths to your like on this example:
<details>
<summary>Images</summary>

![](https://i.ibb.co/ySf1yp6/image.png)

</details>

Also, you should enable [_**Debug Mode**_](https://ck3.paradoxwikis.com/Console_commands#Debug_mode)

## Steps to add provinces:
- First, open `Warcraft-Guardians-of-Azeroth-2\map_data\provinces.png`.
- Open `Warcraft-Guardians-of-Azeroth-2\_mapFiller\provinceDef.xls`.
- Add new colours on the map (try to stick to one colour pallet per region). Better don't do more than one region at a time. Otherwise, your work may become a mess.
   - The average province size is 40x40 - 30x30 pixels.
   - We recommend using _**GIMP**_.
      - If using _**Photoshop**_, make sure you only use _**Pencil Tool**_ (and _**Pencil Mode**_ on Eraser) so there's no anti-aliasing. All colors must be uniform with hard edges. Verify all your files are saved as either 24- or 32-bit PNG _(right-click -> Properties -> Details -> Bit  depth)_.
   - Don't use tools except for _**Pencil**_ and _**Bucket Fill**_ with _**Dissolve**_ Mode.
   - I recommend drawing outlines (black line - baronies, white line - counties) on separate layers first.

<details>
<summary>Outlines</summary>

![](https://i.ibb.co/pxBBGYz/image.png)

</details>

<details>
<summary>Picking Colour</summary>

![](https://i.ibb.co/nfsm1mN/image.png)

</details>

- Copy the colour you just added to `provinceDef.xls`. You can add this at the end or in between of other provinces in case you add a province to an existing region.
  - Make sure you copy colours in RGB 0-255 format.
  - Try to keep the original provinces. Don't remove them completely from the map. It may cause conflicts and errors in the future.

<details>
<summary>Images</summary>

  ![](https://i.ibb.co/4VQq7mY/image.png)

</details>

- After copying, set province ID (the B column), lieges, culture, religion, etc. _**DO NOT**_ use the same name for titles of the same rank (barony and barony, county and county).
  - For names, you may take a look at [This Site](https://www.fantasynamegenerators.com/world-of-warcraft.php). I use character names for provinces, yes.
  - Don't forget that you can run the tool and open the game to see intermediate results. It may be needed.
  - Each county should have 3-4 baronies. If it's a highly-developed province, it may have 4-5 baronies.
  - Name baronies short, using 1 or 2 words. Avoid names like Forest of Shadows. Words in the name must start with a capital letter.
  - If the province is tribal (U is capital holding), it must have only one tribe.
  - If the province isn't tribal, it shouldn't have 3 castles or cities. There should be diversity.
  - Don't rename the existing counties. If you want another name for them, you can override their names in `Warcraft-Guardians-of-Azeroth-2\localization\replace\english\wc_title_replacements_l_english.yml`.
  - To find our what ID is free to use, open `map_data\definition.csv`, scroll to the bottom. You will find the last used ID so higher numbers are free to use.

<details>
<summary>Images</summary>

![](https://i.ibb.co/hDB71kH/image.png)

</details>

- When everything is ready, run the tool, open the game and test it.

<details>
<summary>Images</summary>

![](https://i.ibb.co/b1H76ZB/image.png)
![](https://i.ibb.co/vH5Yj9S/image.png)

</details>

## Pushing to GitHub
Separate this into 2 commits:
- The first one contains only `provinceDef.xls` without writing _**GDC**_ in the commit comment.
- The second one contains `provinces.png` and generated contents with _**GDC**_ written in the commit comment.

## Troubleshooting
_**Trouble:**_
Province names disappeared from `definition.csv`.

_**Solution:**_
Most likely you have some colours undefined. Check `Documents\Paradox Interactive\Crusader Kings III\logs\error.log`. Look for `Undefined colors:` message.

_**Trouble:**_
The game crashes.

_**Solution:**_
Most likely titles of the same rank (barony and barony, county and county) have the same name. Check `Documents\Paradox Interactive\Crusader Kings III\logs\error.log`. Look for `gamestate.cpp:2739` error.