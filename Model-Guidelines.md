A collection of different sources and guides that can help you.

# Tools
- [Substance Painter Export Settings for the Various CK3 Shaders](https://forum.paradoxplaza.com/forum/threads/resource-owls-ck3-portrait-modding-corner-cancelled-indefinitely-sorry.1414725/)
- [Discord, Shader Pack for Maya](https://discord.com/channels/735413460439007241/735413460766163113/797828458037379082)
- [WoW.Export](https://wow.tools/export/), we don't mind using WoW assets if they fit CK3 style, so you may need it to export WoW assets. Here is [Youtube Tutorial](https://www.youtube.com/watch?v=ybcq2C93i2k).
- [Portrait Editor](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Portrait-Editor), a great tool to test and check in-game models.

# Guidelines
- [CK3 Wiki, 3d Models](https://ck3.paradoxwikis.com/3D_models), explains how CK3 handles models, link possible tools, and _**EXPORTERS**_, this is important.
- [The Great Big Guide to EVERYTHING Paradox Graphics](https://docs.google.com/document/d/17knnrF_RzaVFo_s66360m7rCypSH6yMTymA8B0jpTog/edit), a very detailed guide, but it's made for HoI4 and Stellaris, but share many concepts with CK3. It will explain how you `properties` textures work. Using Blender.
- [Youtube, From Blender to Crusader Kings III: complete process tutorial](https://www.youtube.com/watch?v=ZqXxbS0cRsM&list=PLbyLM76Mffqxfo5dnTf8ZHjBbogKpTh7e), shows how to stick the model to the character and make it work in-game. Using Blender.
- Don't go over...
  - 2500 triangles for on-map models.

# Character Model Guidelines:
- Clothes and legwear should have fat and dwarf blendshape meshes in the same folder as the main models.
- Check `Warcraft-Guardians-of-Azeroth-2\.artist_resources\model bodies` if you need a model for designing clothes and headgear.
- Don't go over...
  - 7500 triangles for clothes.
  - 5000 triangles for headgears.
  - 4000 triangles for capes.
- If you create a complex blend shape or animation for some race, consider splitting it into a few parts. Like instead of creating one blend shape for "orcish face", you create 3 genes: tusk, high nostril, long ear genes. This will allow using these genes in the future for other races and will add customization options.
- Male and female versions have different rigs. Transfering meshes from one sex to another (like making male clothes into female clothes), don't forget you have to change the rig.

# Mesh Save Guidelines:
We copy the vanilla saving style thus...
- The file should have one object with one mesh and one material. If the model is not a blendshape, you need a rig, a modifier with a link to the rig, vertex groups.
- Names:
  - Object: `<File Name>`
  - Mesh: `<File Name>Shape`
  - Material: `PDXmat_<File Name>Shape`

<details>
<summary>Images</summary>

![](https://i.ibb.co/mSh5b0s/image.png)

</details>
P.S. It's based on Blender.

# File Save Guidelines:
We copy the vanilla saving style thus...
- Models are in `Warcraft-Guardians-of-Azeroth-2\gfx\models`. There are subfolders for portraits, clothes, cloaks, etc. Portrait models must be separated from each other in folders.
- Portrait file names must follow this format:
  - `.asset`: `wc_<Path>.asset`
  - `.mesh`: `wc_<Path>.mesh`
  - Diffuse textures: `wc_<Path>_diffuse.dds`
  - Normal textures: `wc_<Path>_normal.dds`
  - Specular/properties textures: `wc_<Path>_properties.dds`

The `Path` is a combination of every folder name in the path. For example, files in `male_cloaks\secular\western\royalty_01` are named `male_cloaks_secular_western_royalty_01`.

# File Save Formats:
- `.dds`: `DXT5` compression, with mipmaps