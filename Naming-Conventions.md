Following is a description of our code naming practices. These procedures are in place in order to keep our code aesthetic, readable, and cohesive. Some older code does not conform to these standards. An audit will eventually be carried out to rename files, namespaces, and objects that violate conventions. The most important and widely followed conventions are for Files and Namespaces. Anything that is "suggested" will not be strictly enforced at code review unless it is causing confusion or a bug.

## Snake Case
The basic element of formatting that you will need to know is “snake case”. Snake case means writing out full words in lowercase with spaces replaced by an underscore. 
- Example: This sentence is in snake case. = `this_sentence_is_in_snake_case`

Where they are absolutely necessary, abbreviations should not be separated. 
 

# Files 
- Filenames begin with the prefix `wc_` in order to distinguish them from vanilla files and source files gathered from other mods (with permission), proceeding from there in snake case. Capital letters should not be used.
  - Example: `wc_arcane_magic_effects.txt`

# Namespaces
- Best practice for namespaces should now be a simple snake case
  - Example: "Frozen Throne Events" = `frozen_throne_events`
- If you think a namespace may clash with a vanilla namespace, it is suggested to add the prefix `wc_` before the snake case name
  - Example: "City Events = `wc_city_events`
- Historically, namespaces were named in a capitalized, three letter abbreviated form beginning with the prefix `WC`. This naming convention is acceptable but should now considered deprecated due to a limited combination of namespaces.
  - Example: "Warcraft Race Events" = `WCRAC`

# Named Scopes
- We currently do not have a policy for named scopes, however it is suggested that developers be as specific as possible to avoid overwriting scope. This can cause errors that are hard to debug. Adding a `wc_` prefix for generically named scopes can be helpful if you think bugs in your code might be overwriting scope or have scope being overwritten.

# All other code
- Generally, follow vanilla CK3 conventions including use of snake case and specifying the script object type at the end. Name things as specifically as possible. Specify where the effect will be used if needed. Feel free to leave out certain articles (words like "the" and "an") to maintain concise names. 
  - Example: an effect that gets the next war target for the alternate draenor invasion -> `get_next_alternate_draenor_war_target_effect`
- IMPORTANT: when writing code that will be used alongside vanilla code, add `wc_` in front of the name. This is up to developer preference otherwise; adding the prefix increases mod compatibility but makes code less concise. Use of the prefix for code that runs alongside 
  - Example: an trigger that checks whether a character can be imprisoned -> `wc_can_be_imprisoned_trigger`

## Parameterized Code
- For script objects such as effects that take parameters, our standard practice is to capitalize the parameters.  
- It is suggested to construct the name of the parameterized function so that the parameter reads as part of the function
  - Example: calling an effect that secretly marries two characters -> `secretly_marry_to { SPOUSE = scope:tauren_hottie }`
- If the script object contains multiple parameters, mention of the parameter should be capitalized in the name.
  - Example: calling an effect that creates an artifact with magic -> `create_ARTIFACT_with { MAGIC_TYPE: shadow ARTIFACT: sword }`

# Localization
Localization keys consist of phrases separated by `_` chained with suffixes using `.` for readability and orderliness. Within a localization file, keys should ONLY be used to In the case where a localization key does not correspond directly to an object (ie tooltip keys, custom localization, etc) the localization key should be named according to the object or other code it is localizing and should be unified to other nearby localization elements. 
- Localization files follow similar whitespace rules as `txt` files except that tabs can be considered to consist of a single space.
- Vanilla localization sometimes has a versioning number following the colon separating the value from the key. Do not replicate this unless all other localization in the file has it, in order to be consistent.

## Common Localization Key Types
Where localizations cannot be expected to match an automatically generated key, or explicitly are required to have a key:
- Tooltips: Should contain the suffix `tt`
- Descriptions: Should contain the suffix `desc`
- Names: Should contain the suffix `name` (note: not character names)
- Titles: Should contain the suffix `title`
- Event Options: Should contain the suffix `opt`

## Event Localization
- Structure should begin with the event id 
- Following that should be the key type suffix
  - If the key type suffix is `opt` and there are multiple options, this should be followed by an ordinal suffix:`a` for the first option and continuing alphabetically from there. 
- Next a descriptor or series of descriptors should follow distinguishing multipart or nested localizations.

examples: 
- `forsaken.1004.desc.vassal` -> the description used for forsaken 1005 when the root is a vassal
- `wc_horde_invasion.2901.opt.horde_shaman` -> the localization for the first and only option in wc_horde_invasion.2901 when root is a horde vassal following shamanism
- `wc_horde_invasion.3007.c.blackrock_mountain_holder` -> the localization for the third option in wc_horde_invasion.3007 when the root is the holder of blackrock mountain