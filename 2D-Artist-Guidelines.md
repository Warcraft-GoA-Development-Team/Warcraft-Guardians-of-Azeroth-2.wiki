A collection of sources, tips, and styles for 2D Artists.

# Documenation
- [GoA Artwork](https://docs.google.com/spreadsheets/d/1-fybyGrv5ViCcQUJYkPCHtMCRZ4F87yt4mhrd2WH4Rk/edit?usp=sharing), a list of artworks used, their authors and status.

# Tools
- [Game Icons](https://game-icons.net/), a site with free game icons of any kind! Very useful!

# CoA Workflow
1) Open the work directory, `Warcraft-Guardians-of-Azeroth-2\gfx\coat_of_arms\colored_emblems`.
2) Create an image file, 512x512 pixels.
3) Every CoA has 3 colors: blue, cyan, and magenta defined in HSV format, **NOT RGB**. You're free to change V, the value, it will allow you to create shadows and light.
  - Blue, 240H, 100S, 50V, the 1st color.
  - Cyan, 150H, 100S, 100V, the 2nd color.
  - Magenta 330H, 100S, 100V, the 3rd color.
<details>
<summary>Example</summary>

![](https://i.imgur.com/o6jFxlW.png)
</details>

4) To make sure your CoA is visible, try to fit it in this mask so it touches the black borders. At the same time, it should be centered around the image center.
Note: Due to the bottom being cropped badly, you may make so the lowest part of the icon touches the lowest black border.
<details>
<summary>Mask</summary>

![](https://i.ibb.co/4jjsQQz/coa-mask.png)
</details>

5) Save it in the work directory, in `.dds` format.
6) Implement it in-game using [CoA Tips](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/2D-Artist-Guidelines#coa-tips) or call a coder.

# CoA Tips
- [Coat of Arms Modding](https://ck3.paradoxwikis.com/Coat_of_arms_modding), a full guide to adding new CoAs for dynasties or titles.
- To make a title CoA work in-game you should add this template in `common\coat_of_arms\coat_of_arms\00_wc_landed_titles.txt`:
<details>
<summary>Template</summary>

```
k_gnomeregan = { #Put title name from common\landed_titles\01_landed_titles.txt
	pattern = "pattern_solid.dds" #Plain background
	color1 = rgb { 80 60 125 } #Background color
	colored_emblem = {
		texture = "ce_gnomeregan.dds" #Name of image file
		color1 = rgb { 210 155 115 } #"Blue" color
		color2 = rgb { 75 55 65 } #"Cyan" color
		color3 = rgb { 120 80 110 } #"Magenta" color
	}
}
```
</details>

- To make a dynasty CoA work in-game you should add this template in `common\coat_of_arms\coat_of_arms\wc_dynasties.txt`:
<details>
<summary>Template</summary>

```
10000 = { # Put dynasty ID from common\dynasties
	pattern = "pattern_solid.dds" #Plain background
	color1 = rgb { 80 60 125 } #Background color
	colored_emblem = {
		texture = "ce_gnome_eagle.dds" #Name of image file
		color1 = rgb { 210 155 115 } #"Blue" color
		color2 = rgb { 0 255 144 } #"Cyan" color
		color3 = rgb { 120 80 110 } #"Magenta" color
	}
}
```
</details>

- You can force specific cultures or faiths to use specific colors (like green for Kul Tirans). First, declare new named colors in `common\named_colors\wc_colors.txt`. Go to `common\coat_of_arms\template_lists\color_lists.txt`. You will see 2 big blocks, `normal_colors` (usually dark ones) and `metal_colors` (usually bright ones). The same or similar colors can't be on both lists.

# Trait Icon Guidelines:
- Trait background are in `Warcraft-Guardians-of-Azeroth-2\.artist_resources\icons\traits`.

# Save Formats:
- `.dds`, 3D textures: `DXT5` compression, with mipmaps
- `.dds`, transparent: `DXT5` compression, without mipmaps
- `.dds`, non transparent: `DXT1` compression, without mipmaps
- `.dds`, small images, 150x150 and less: no compression, without mipmaps

# Styles:
## Lifestyle Tree Background
In [GIMP](https://www.gimp.org/) choose _**Colours > Levels...**_

<details>
<summary>Images</summary>

![](https://cdn.discordapp.com/attachments/751109648869752954/821367836080996402/unknown.png)

</details>

Click _**Auto Input Levels**_, set _**White Output**_ to 125.

<details>
<summary>Images</summary>

![](https://cdn.discordapp.com/attachments/751109648869752954/835220193172258876/unknown.png)

</details>

Open _**Filters > Blur > Gaussian Blur**_, set _**Size**_ to 15.

## Innovation Icon
In [GIMP](https://www.gimp.org/) choose _**Filters > Artistic > Oilify**_.

Use Default resettings except for _**Mask Radius**_ set to 2.

<details>
<summary>Images</summary>

![](https://i.ibb.co/5kRcpd5/image.png)

</details>

## Doctrine Icon
In [GIMP](https://www.gimp.org/) choose _**Filters > Blur > Gaussian Blur...**_.

Set _**Size X**_ and _**Size Y**_ to `1`.

## Artifact Icon

By MemeWizard, ping me if you have questions or want me to do icon
I'll be using [GIMP](https://www.gimp.org/) to make them

Firstly, lets try to remove one dimension from the model and make icon more 2D-like

Lock the alpha layer and Filter->Artistic->Oilify the image to remove superfluous details.
Use whatever "mask radius" that you think looks good and maximize "exponent" and "number of intensities" to make image less blurry and more sharp.

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155742829-e792f58c-7069-4220-891c-79d5d726f504.png)
![image](https://user-images.githubusercontent.com/46576860/155743227-4098114d-dc5a-4bed-9ee2-cc63e77e8161.png)

</details>

Use Filter->Artistic->Cartoon or Filter->Enchance->Sharpen to add cartoon-like black line
No exact values, play with it until it's enough, add it or not depending on how it looks

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155744591-39f91435-0759-4303-aeab-70e688fdc4db.png)

</details>

Grab an icon from `\game\gfx\interface\icons\artifact` and use colour->Brightness-contrast to set it similar brightness level

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155745582-53e604fd-fe94-44e3-ad8a-4c44e853a0a2.png)

</details>

Use unified transform tool (and flip tool, if necessary) and size them down to the artifact size.

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155746111-ac7ad3c4-c673-4f7c-8fa7-0b2f90da19bd.png)

</details>

Use paintbrush tool and ctrl+click to pick colours and smudge tool to remove light reflections where they looks weird.
Use Colors->Colorize to change parts color to make it looks more simplistic.

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155839347-14ca3eea-1faf-4e08-a025-14bcabaea2e5.png)

</details>

Use 1-2 pixel wide paintbrush tool with black (and smudge tool) or darker variations of colours to highlight important parts

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155841024-e2cc48ae-a1f4-4026-a018-54db9932a3e5.png)

</details>

Create black outline

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155841370-9897a9f1-96d7-4157-8858-16578c7c2e77.png)
![image](https://user-images.githubusercontent.com/46576860/155841692-acbc5af0-ca24-4464-8a86-9bff041cfafb.png)
![image](https://user-images.githubusercontent.com/46576860/155841728-5a337c12-cf22-4b90-96a3-cf6017cbe79d.png)
![image](https://user-images.githubusercontent.com/46576860/155841749-48555df3-17ea-4a07-b70c-8b4df7e0fdab.png)

</details>

Create gold (cec9a1) outline if it is a unique artifact

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155841370-9897a9f1-96d7-4157-8858-16578c7c2e77.png)
![image](https://user-images.githubusercontent.com/46576860/155841692-acbc5af0-ca24-4464-8a86-9bff041cfafb.png)
![image](https://user-images.githubusercontent.com/46576860/155841917-27a54410-c483-4b5b-bee3-504988b5b334.png)
![image](https://user-images.githubusercontent.com/46576860/155841928-fd6427bc-88d8-4b55-bfe7-3bd66d58a3a8.png)

</details>

That should be more or less done.

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155841962-0e393887-1f67-46fd-9bac-dcb122d59070.png)

</details>

Don't forget about asking other people's opinions about the result, because it's actually really easy to miss some obvious details while working on other details or the whole image.

<details>
<summary>Images</summary>

![image](https://user-images.githubusercontent.com/46576860/155849612-b1a5e5e9-4c6f-46ff-a818-d62fd0a2ba45.png)

</details>