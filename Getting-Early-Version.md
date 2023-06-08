As you may already know, we have a public Github repository from which you can download early versions of our mod. Here's how to go about it.

### Step 1: Installing GitHub Desktop

1) Install [GitHub Desktop](https://desktop.github.com/) with the installer.
2) Just skip the registration.

<details>
<summary>Images</summary>

![](https://media.moddb.com/images/articles/1/270/269180/auto/cPyLvVlLt0FmXkzOqQ3SunWNGlrVrNB_Z5v8.png)

</details>

### Step 2: Cloning the Repository

3) Click on _**Clone Repository**_ (**Ctrl+Shift+O,** if you're already in the main menu and don't see this window like on the screenshot below).

<details>
<summary>Images</summary>

![](https://media.moddb.com/images/articles/1/270/269180/auto/74bOl-0fQOCZADWqBwBx7WDio1jQ1YbTrUjI.png)

</details>

4) Click _**URL**_ and copy/paste in the following:

```Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2```

5) When choosing a location for the repository, choose…

```C:\Users\<User>\Documents\Paradox Interactive\Crusader Kings III\mod```

6) Check your _**Local path**_, it must show…

```C:\Users\<User>\Documents\Paradox Interactive\Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2```

❗ **ATTENTION!** There must be your username instead of `<User>`. Plus, don't forget that "Users" and "Documents" folders may be translated into the language of your OS.

<details>
<summary>Images</summary>

![](https://media.moddb.com/images/articles/1/270/269180/auto/kcK5jHd3zzQ1099nvaSC4Bab_tm8IcKCJXcf.png)

</details>

7) Click _**Clone**_ and wait till the cloning is finished.

### Step 3: Enabling the Mod

8) _**Copy and paste**_ (do not _cut_ and paste!) `Warcraft-Guardians-of-Azeroth-2.mod`, located in the just downloaded `Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2` folder, into the `Crusader Kings III\mod` folder.

❗ **ATTENTION!** At this point you have to have a `Warcraft-Guardians-of-Azeroth-2` folder and a `Warcraft-Guardians-of-Azeroth-2.mod` file in `C:\Users\<User>\Documents\Paradox Interactive\Crusader Kings III\mod`. Check them to confirm you can do the next step.

#### ℹ️ **April 12 2023 Notice**: If you are trying to access the `1.8.2` version of Guardians of Azeroth 2, you have to click on **Current branch** and change to the `1-8-1-update` branch.

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/78575425/231512716-5f9fa85b-8682-4627-b1f9-921404b265cb.png)

</details>

9) Open the launcher, click Manage Mods or Add Mods, check _**Warcraft: Guardians of Azeroth Reforged**_.

<details>
<summary>Images</summary>

![](https://camo.githubusercontent.com/bc3b909832bd4019c8f41341bda93255a7fb407be21cc9ee3f683fd88a6970b1/68747470733a2f2f692e6962622e636f2f344678566a7a342f696d6167652e706e67)

</details>

10) Done!

# Troubleshooting

Q1 - I don't see the mod in the launcher.

A1 - The launcher can't locate the .mod file.

1.1 - Check that you COPIED&PASTED `.mod` and have two `Warcraft-Guardians-of-Azeroth-2.mod` files.
One in `C:\Users\<User>\Documents\Paradox Interactive\Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2`.
And the second one is in `C:\Users\<User>\Documents\Paradox Interactive\Crusader Kings III\mod`.

1.2 - If you have your documents on another hard drive.
For example, if you have your documents in `D:/Documents`, then the launcher will search for mods on that drive - your path to the mod should be not
`C:\Users\<User>\Documents\Paradox Interactive\Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2`,
but `D:\Documents\Paradox Interactive\Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2`.
Change `path` in the `.mod` file as described in A2, except the path should be
`D:/Documents/Paradox Interactive/Crusader Kings III/mod/Warcraft-Guardians-of-Azeroth-2`
instead of `C:/Users/<User>/Documents/Paradox Interactive/Crusader Kings III/mod/Warcraft-Guardians-of-Azeroth-2`

Q2 - The vanilla game launches when I select the mod/I can't select the mod in the launcher.

A2 - There are problems with the `path` inside the `.mod` file or you have other version of the mod installed.

2.1 - Manually change the `path` line in
`Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2.mod`
by opening the file with a notepad to
`path="C:/Users/<User>/Documents/Paradox Interactive/Crusader Kings III/mod/Warcraft-Guardians-of-Azeroth-2"`

2.1.5 - If it didn't helped

Create a new mod in the launcher (all installed mods -> upload mod -> create a mod)

<details>
<summary>Images</summary>

![](https://cdn.discordapp.com/attachments/751109648869752954/937126013274583130/unknown.png)

</details>

Open newly created `.mod` file with any text file editor, like notepad

Also, open `Crusader Kings III/mod/Warcraft-Guardians-of-Azeroth-2.mod` with any text file editor

Copy path line from the newly created mod and use it as a replacement to the path line in the `/mod/Warcraft-Guardians-of-Azeroth-2.mod` file

Change the mod folder name in the pasted path (the word at the end of the path, before this " bracket) from whatever you named the new mod to `Warcraft-Guardians-of-Azeroth-2`

<details>
<summary>Images</summary>

![](https://cdn.discordapp.com/attachments/751109648869752954/937128594356989992/unknown.png)
![](https://cdn.discordapp.com/attachments/751109648869752954/937128594566696981/unknown.png)

</details>

2.2 - If you have any not standard English characters in the username, such as Cyrillic script, Chinese characters or even letters like á, č, è, and so on, then create a GitHub folder in your C: drive and move the mod folder to it, so the end path for the mod folder would be `C:/GitHub/Warcraft-Guardians-of-Azeroth-2`.
Manually change the `path` line in
`Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2.mod`
by opening the file with a notepad to
`C:/GitHub/Warcraft-Guardians-of-Azeroth-2"`

2.3 - If you have another version of the mod i.e., you have the mod from Steam Workshop installed, remove it as it will conflict with the github version.

Q3 - The game crashes when I try to select a ruler

A3 - Same as A1.1