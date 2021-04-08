Hello! Here you will find tips or not very strict rules that we follow to make our work easier. _**You may not read guidelines not related to your work.**_

CK3 Wiki has [Modding Articles](https://ck3.paradoxwikis.com/Category:Modding) explaining many modding subjects. Read the ones related to your work.

# General Guidelines:
1. If you want to commit changes that **aren't yours**, **are completely generated**, **moved from one place to another** or contain a lot of **deleted lines**, **commented out lines**, please **TRY TO** write in "_**(GDC)**_" at the end of your commit message.
2. **TRY TO** talk to reviewers! When you fix a bug or implement a feature mentioned in the review, say to everyone on GitHub it's fixed or implemented!
3. **TRY TO** add `wc` at the beginning of non-vanilla files (created for this mod), so we can distinguish which files are related to the mod. Examples: `wc_third_war_events.txt`, `wc_event_modifiers.txt`.
4. **PLEASE** read [these GitHub Text Tricks](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/wiki/Text-Tricks-on-GitHub). They will help in communicating on GitHub.
5. I recommend using [Total Commander](https://www.ghisler.com/download.htm) to search for text within files. This is useful when you need to find all the references.

# Scripting Guidelines:
1. We **RECOMMEND TO** use Notepad++ for scripting. In [these Notepad Tricks](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/wiki/Notepad-Tricks) you will find the download link and some tricks.
2. We **RECOMMEND TO** follow [this Code Style](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Code-Style) so it's easier to read our code.
3. When you create some new script like an event, decision etc., **TRY TO** leave a comment so other developers can know context.
4. If you change vanilla lines, **TRY TO** write comment `# Warcraft` before these lines and highlight it by making gaps (empty lines) before and after the mod lines.
<details>
<summary>Example</summary>

```
prisoner = no

# Warcraft
culture = gurubashi
trait = creature_troll

trait = greedy
```
</details>

4. We **RECOMMEND TO** read [the Debug Article](https://ck3.paradoxwikis.com/Console_commands#Debug_mode) to find bugs easier. After you enable the Debug mode, errors will be reported in `C:\Users\<User>\Documents\Paradox Interactive\Crusader Kings III\logs\error.log`

# Culture Names/Dynasties guidelines:
1. If your culture uses lore names **TRY TO** separate them from others like this:
<details>
<summary>Example</summary>

```
# Names
# Order:
# Arathi lore names (ancient humans)
# Azerothian lore names
# Random names
male_names = {
	Anduin Thoradin Antonius Kelsing Ignaeus Lordain Meryl

	Barathen Llane Landan Varian Ello Crispin Hogan Farrin Robin Rafe Role Catriona Sirra Medivh Nielas Gavinrad Abercrombie Moroes Attumen Edwin Bazil Klaven Gregor Aldous Bolten Morelan Remington Baurles
	
	Acton Adair_Adair Adam_Adam Adrien Aedis_Aedis Alcott Aldwin_Aldwin Allan_Allan Allison_Allison Alyn_Alyn
	Ander_Ander Ang_Ang Angus_Angus Anson_Anson Argos_Argos Arnold_Arnold Arthur_Arthur Augustus_Augustus
	Bailey Barks Barnett Baros_Baros Barrett Bazzil_Bazzil Behsten_Behsten Ben_Ben Benjamin
	Bernard_Bernard Bert Bradney Brand Brandon_Brandon Brennan Brentan Brian_Brian Brodie Bruce
	Bruno Bryan_Bryan Carrington Carson Casey Chapman Chilton_Chilton Darrel Darrius Declan Dickinson
	Dwayne Dwenn Dwite Dwyght Earl Edwardson Egerton Elbridge Emmyrson Fitch_Fitch Fitzgerald_Fitzgerald
	Gaiman_Gaiman Gavin Hesse_Hesse Hyatt Jackson Jagger Jaiden Johan Joseph Kayden Keegan Kenelm Kerwin_Kerwin Kristoff_Kristoff Lauffer_Lauffer
	Maxim Milton Neal Newall Newbold Newton Nico Osbert Parr Payton Philip Raff Ralph Randy Redfield Redmund Redwald Rell Renato Rhett Ripley Robben Rowan Ruben
	Ryan Sandon Sean Shayne Simon Spenser Stefan Stuart Sullivan Sydell Taylor_Taylor Thorne Tito Tristen Wade Welborne Whittaker Wilson Winward
}
female_names = {
	Decindra Mereldar
	
	Varia Taria Tiffin Althea Keira Dorothea Eliza Vanessa
	
	Alexandra_Alexandra Alicia_Alicia Alma_Alma Alison_Alison Akyssa_Alyssa Amber_Amber Anastasia_Anastasia Angela_Angela
	Aysa_Aysa Ardwyn_Ardwyn Alexa Alize Amanda Ann Ansley Ariana Asha Ayanna Beatrix Bela Bellatrix
	Bree Brigitte Bethany_Bethany Betty_Betty Camilla Carletta Carolaine Cecil Constance_Constance Celina Celsa Carla_Carla Cesaria
	Catarina_Catarina Catherine_Catherine Catrina_Catrina Clerice Clover Caledra_Caledra Creada Dagena Deidra Edwina Elaine Elenor
	Elisa Ellen Ember Eva  Fastrada Felita Finnula Framberta Frolaica Frotlina Genovefa Gilian Gillian Gisela Gwen Halley
	Hannah Idonea Isobel  Isolde Jaezel Jazel Jillia Jaxon_Jaxon Josphine June Kali Kelsey Kenata Landina Lantsida Eliza Liz
	Lizbeth Luana Lucille Lucretia Madelgarde Marcia Marcovefa Marjory Martinga Melania Mercy Mierelle Mirelle Morberga Nials Noira Noreen
	Parella Parker Ramona Rigunth Rose Rothaide Rubia Sarias Severina Sybil Theda Theodelinda Ursyn Velvet Zarise
}
```
</details>

# Event Guidelines:
1. **TRY TO** name [Event Namespaces](https://ck2.paradoxwikis.com/Event_modding#ID_and_namespace) like this: `WC + 3-2 Letters of Abbreviation`. For examples, the namespace of `wc_third_war_events.txt` is `WCTHW`.

# Character Guidelines:
1. If you plan to add new characters, we **RECOMMEND TO** take a look at [This How To Create Dynasty](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/wiki/How-to-create-dynasty-or-characters) guidelines.
2. **TRY NOT TO** make character attributes higher than 25 (35 maximum). Having a higher value than this breaks certain vanilla events and balance.
3. How to assign DNAs and create character's looks are explained [Here](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-To-Assign-DNAs-(Portraits)-To-Characters).

# Province/Title Guidelines:
1. How to add provinces is explained [Here](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-add-provinces).

# Model Guidelines:
1. They have [Their Own Page](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Model-Guidelines).

# Ethnicity Guidelines:
1. They have [Their Own Page](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Ethnicity-Guidelines).

# Localization Guidelines:
1. [A Wiki Page](https://ck3.paradoxwikis.com/Localization) explaining how localization works.
2. **TRY TO** add new localization at the end of the file.
3. **TRY TO** to write the localization of decision names, modifier names, event titles, trait names etc. while following these rules:
   - Capitalize nouns, verbs and adjectives. Example: `Use Poisonous Gas`, `Conjured Food for Poor`.
   - Skip articles:
     - Except `the` article when it is the only object in the world or a proper noun.
     - Unless the article is important to the meaning.
     - Examples: `Subdue Void Creature`, `Increases §GDeath Knight Level Up Chance§!`, `Restore the Empire of Zul`, `Join the Black Empire`, `All Means to an End`.
   - Write them as short and as concise as possible.
4. Don't change `localization\english\wc_custom_titles_l_english.yml`. It's a generated file. If you want to override localization from it, add it into `localization\replace\english\wc_title_replacements_l_english.yml`. If you work on other language translation, you don't need to copy the `wc_title_replacements` file because you may just copy the `wc_custom_titles` file.
5. Don't move the existing localization lines.
6. If you change the line, increment its index, the number after `:`. It's done to keep all different languages up to date. If the English line has a bigger index than the German line, it means the German line needs to be updated.