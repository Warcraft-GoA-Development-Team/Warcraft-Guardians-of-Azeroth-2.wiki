Hello! Here you will find tips or not very strict rules that we follow to make our work easier. _**You may not read guidelines not related to your work.**_

CK3 Wiki has [Modding Articles](https://ck3.paradoxwikis.com/Category:Modding) explaining many modding subjects. Read the ones related to your work.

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