# Documentation:
- [GoA Portraits](https://docs.google.com/spreadsheets/d/1Cf0FGh_iNoyDsIwceDkL_Fr4B7_rOZKaa0QbzLNqmYQ/edit?usp=sharing), a spreadsheet of our historical characters, their DNAs, and information.
- [Height Conversion](https://docs.google.com/spreadsheets/d/1FdPTeaHegaMOoimYUPWNuMl69vcJ6F-2vBmc1ZuxH3g/edit?usp=sharing), a spreadsheet that converts a lore height into a relative height that can be used in CK3 genes.

# Guidelines:
On this page, we will explain how to copy DNAs from the Ruler Designer and move them into the game files so the historical characters have pre-scripted look:
1) Open the Ruler Designer and create the look of a historical character.
   - In the [Debug mode](https://ck3.paradoxwikis.com/Console_commands#Debug_mode), you will see `SHOW UGROUPED` button with hidden genes.
2) Once done, hit _**Copy DNA**_.

<details>
<summary>Images</summary>

![](https://i.ibb.co/WpCTf9M/image.png)

</details>

3) Open any text editor like [Notepad++](https://notepad-plus-plus.org/downloads/).
4) Paste your DNA there. You will see something like this:

<details>
<summary>Images</summary>

![](https://i.ibb.co/xf30hkW/image.png)

</details>

5) Copy the `genes` enclosed block. If you use Notepad++, it will highlight where this block opens and closes once you click near a brace like on the screenshot above. **YOU MUST COPY THE ENTIRE BLOCK, FROM THE `genes` TO THE CLOSING BRACE.**
6) Open suitable file (each race has its own file there) in `Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2\common\dna_data` with any text editor.
7) Create a new enclosed block there and copy the `genes` block inside the `portrait_info` block. Here is its basic template:
```
<Character_name_here>_dna = {
	portrait_info = {
		<Copy genes block here>
	}
	enabled=yes
}
```

<details>
<summary>Images</summary>

![](https://i.ibb.co/v3mW8W2/image.png)

</details>

8) Scroll down to the end of the `genes` block, you will find the `clothes` line there. Delete it. Otherwise, your character may end up wearing bedchamber clothes.

<details>
<summary>Images</summary>

![](https://i.ibb.co/f93TGXJ/image.png)

</details>

9) `<Character_name_here>_dna` is the name of your DNA data, we will use it soon. Open `mod\Warcraft-Guardians-of-Azeroth-2\history\characters`. That's where all the characters are listed. Search for your character name in these files either using Windows search or [Total Commander](https://www.ghisler.com/download.htm).
10) Find the block of your character and put `dna = <Character_name_here>_dna` inside. Remember the character ID. You will need it later.

<details>
<summary>Character ID</summary>

![](https://i.ibb.co/bXJG2ZX/image.png)

</details>

11) Since 1.3.0, to assign hairs (or beards), you have to do a little scripting (to make it easier and cleaner, you may use [Advanced Tools Like Notepad++](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Coder-Guidelines#tools). Visit `Warcraft-Guardians-of-Azeroth-2\common\scripted_triggers\wc_his_character_triggers.txt` and create a new trigger there with this format:

<details>
<summary>Format</summary>

```
is_<Character Name in Lower Case>_trigger = {
	exists = character:<Character ID>
	this = character:<Character ID>
}
```

</details>

12) In the same file, put your new trigger in `is_any_historical_character_trigger`, inside the `OR` block.
13) Visit these files in `Warcraft-Guardians-of-Azeroth-2\gfx\portraits\portrait_modifiers`: `00_beards_scripted_characters.txt` and `00_hairstyles_scripted_characters.txt`.
14) Inside these files, find the beard/hairstyle section you want. Inside `weight`, put a modifier in this format where `<Your Character Trigger>` is the name of the trigger you created early.:

<details>
<summary>Format</summary>

```
modifier = {
	add = 200
	<Your Character Trigger> = yes
}
```

</details>

15) Done! Open the game to see if the character looks right.