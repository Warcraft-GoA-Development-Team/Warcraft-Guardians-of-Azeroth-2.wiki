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
A2 - There are problems with the `path` inside the `.mod` file.

2.1 - Manually change the `path` line in
`Crusader Kings III\mod\Warcraft-Guardians-of-Azeroth-2.mod`
by opening the file with a notepad to
`path="C:/Users/<User>/Documents/Paradox Interactive/Crusader Kings III/mod/Warcraft-Guardians-of-Azeroth-2"`