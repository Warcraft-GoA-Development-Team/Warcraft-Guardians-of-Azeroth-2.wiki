# Documentation:
- [GoA2 Portraits](https://docs.google.com/spreadsheets/d/1Cf0FGh_iNoyDsIwceDkL_Fr4B7_rOZKaa0QbzLNqmYQ/edit?usp=sharing), a spreadsheet of our historical characters, their DNAs, and other information. (**Note**: Character Designers need to contact [@ercarp](https://github.com/ercarp) on Discord to gain access to editing the spreadsheet.)
- [PureRef](https://www.pureref.com/) is a useful tool for compiling reference images, especially if you have more than one monitor.

# Guidelines:
On this page, we will explain how to copy DNAs from the Ruler Designer and move them into the game files so the historical characters have pre-scripted look:
1) Find a character in the GoA2 Portraits spreadsheet that you would like to create. **You can also add new characters to the spreadsheet, just make sure they exist in-game. Follow the formatting used in the rest of the spreadsheet to keep things neat and tidy.**
2) Before you get to work, it is recommended to peruse the **Tips** section at the bottom of the page.
3) Open the Ruler Designer and create the look of a historical character.
   - In the [Debug mode](https://ck3.paradoxwikis.com/Console_commands#Debug_mode), you will see `SHOW UGROUPED` button with hidden genes.
4) Once done, hit _**Copy DNA**_.

<details>
<summary>Images</summary>

![](https://i.ibb.co/WpCTf9M/image.png)

</details>

3) Open any text editor like [Notepad++](https://notepad-plus-plus.org/downloads/) or [Visual Studio Code](https://code.visualstudio.com/).
4) Paste your DNA there. You will see something like this:

<details>
<summary>Images</summary>

![](https://i.ibb.co/xf30hkW/image.png)

</details>

5) Copy the `genes` enclosed block. If you use Notepad++, it will highlight where this block opens and closes once you click near a brace like on the screenshot above. **YOU MUST COPY THE ENTIRE BLOCK, FROM THE `genes` TO THE CLOSING BRACE.**
6) Open the suitable file (each race has its own file there) in `Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2\common\dna_data` with any text editor.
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
   - **Notepad++** and **Visual Studio Code** also have a function to search through the files within an entire folder.
10) Find the block of your character and put `dna = <Character_name_here>_dna` inside. Remember the character ID. You will need it later.

<details>
<summary>Character ID and DNA data</summary>

![image](https://user-images.githubusercontent.com/78575425/189137601-d24cb01c-cf1a-415a-9caa-d19e586c2e38.png)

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
14) Inside these files, find the beard/hairstyle section you want. Inside `weight`, put a modifier in this format where `<Your Character Trigger>` is the name of the trigger you created early:

<details>
<summary>Format</summary>

```
modifier = {
	add = 200
	<Your Character Trigger> = yes
}
```

</details>

  - **Note**: If adding DLC1 haircuts, include [`has_fp1_dlc_trigger = yes`](https://i.imgur.com/DpyLQTI.png), raise the weight to 300, and [make sure there's also a non-DLC option](https://i.imgur.com/EuatwY4.png) available with the default weight of 200.

  15) Done! Open the game to see if the character looks right.
  16) If everything looks correct, update the spreadsheet with all the essential information about the portrait you just created.

# Tips:

1. If you use the default CK3 Ruler Designer, it is recommended that you review your finished portraits using the [Debug Portrait Editor](https://ck3.paradoxwikis.com/Console_commands#Enabling_debug_mode) to make sure they look correct from all angles. [A character may look fine from the front but wonky from the side.](https://i.imgur.com/2AcZwP1.png)
11. When creating portraits of characters closely related to each other, it is recommended that you use their relative's DNA as a base. This ensures there's a general resemblance between the characters. (For example, Malfurion was created by working on top of Illidan's DNA.)
12. It is recommended that you work on your portraits with hair and facial hair disabled to ensure you get the best possible view of their head shape and facial characteristics. These are all features that will be inherited by their children in-game, so it's important.
13. When working using the Debug Portrait Editor, you can set the animation to `pregnant:pregnant_basic` to stop the character from moving around. This makes it easier to work on details.
14. If you want, you can also change the Environment in Debug Portrait Editor to view your character under different lighting conditions. However, the default lighting is perfectly fine.