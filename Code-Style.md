Hello! In this article, you will find the code style that we use for writing events, decisions, traits, etc. It is advisable to follow this style so that other developers can have an easier time interpreting your code.


# Whitespace
Whitespace is a coding concept that defines blank areas of code, which provide structure and intelligibility. PDXScript requires code symbols (keywords, objects, and operators) to be separated by one space, and namespaces and object definitions to be separated by a newline. However, it is imperative that developers follow whitespace conventions to ensure readability of code. 

Whitespace in GoA2 code consists of: Spaces, Tabs (defined as 4 spaces), and Newlines (a line break)

_Empty lines_ are a newline with no code or comment inside. It is a developer's choice whether to fill empty lines with tabs to their indentation level.

### Indentation Levels
An indentation level is a set of one or more tabs that follows a newline. Indentation levels define areas of code and the indentation level should match the number of open brackets enclosing any given code statement. Every statement within a bracket should be on a new line of code, and every bracketed code statement should create a new indentation level after its open bracket. There are a few allowed exceptions to this, compounding exceptions could result in revision requests at code review: 
- Single line limit or trigger statements
  - `limit = { faith = faith:naarism }`
  - `trigger = { always = no }`
- Single line scopes for accessing an object property or trigger (`.` accessor is preferred where possible). NOTE: Nesting these is explicitly discouraged but often done anyway.
  - `holder = { has_trait_with_flag = titanforged_class }`
  - `activity_location.culture = { has_graphical_steppe_culture_group_trigger = yes }`
- Parameterized Code calls
  - `wc_event_chance_to_expose_secret_effect = { MAGICTYPE = order VALUE = 15 }`
- Stat and Trait lists in excessively long historical or template character files. NOTE: This is generally an artifact of an automatic generator and is explicitly discouraged
  - `martial=6 diplomacy=7 stewardship=7 intrigue=7 learning=6`
  - `trait=education_intrigue_4 trait=education_magic_1 trait=trusting trait=arrogant trait=zealous trait=gluttonous trait=rowdy`
  -  note that the lack of spacing before and after equals signs is also explicitly discouraged
Close brackets should be at the same indentation level as their corresponding open bracket.

### Newline Spacing
- Objects (such as triggers, effects, events, etc) should be separated by 1 empty line of space, no more no less. Sets of objects requiring more visual separation should be separated by a comment. 
- Logic and Control blocks (ie if statements) should have one empty line at the beginning and end for maximum readability
- Comments that explain objects or blocks of code should have an empty line before them but none before the code they describe. Otherwise if they explain one line they should have a tab between them and the code.
- Comments that section off code should have two empty lines before and one after.
- Namespaces are defined at the beginning of Event files. They should have no empty lines before them unless they follow a comment describing the file in which case they should have one empty line of space. Two empty lines should separate them from events.

### Removing or Altering Whitespace
Do not remove or alter whitespace in your pull requests.

# Order of Lines
1. There should be gaps (empty lines) between the numbered groups written below. In essence, all conditions in the same number group will occur together in one code block.
2. Inside new [Scopes](https://ck3.paradoxwikis.com/Scopes), the order begins anew.
<details>
<summary>Example</summary>

```
is_ai = yes

is_ruler = yes

any_courtier = {
	is_ai = yes

	is_ruler = yes
}
```
</details>

## [Triggers](https://ck3.paradoxwikis.com/Triggers)
1. `has_dlc`, `is_alive`.
2. `is_ai`, `is_adult`, `is_incapable`, `is_imprisoned`.
3. `is_ruler`, `is_landed`, `is_independent_ruler`, `is_mercenary_company`, `is_holy_order`, Government triggers, tier triggers, `is_at_war`.
4. `character`, `in_diplomatic_range`.
5. Cooldowns, attempt limits, and other blockers.
6. Being type (`being_` traits) , race (`creature_` traits), religion, culture, other traits.
7. Wealth, piety, prestige, and user variables.
8. Other conditions.

<details>
<summary>Example</summary>

```
is_alive

is_ai = yes
is_adult = yes

is_independent_ruler = yes

NOT = { has_character_modifier = invited_student_society_cooldown }

trait = creature_troll
religion = religion:loa_group

# Other conditions
age > 45

any_courtier = {
	is_mercenary_company = yes
	
	is_adult = yes
	
	prestige > 1000
}
```
</details>

## [Commands](https://ck2.paradoxwikis.com/Commands)
1. `save_scope_as`, `set_variable`, and other saves/sets that will be needed further in effect.
2. Cooldowns, attempt limits, and other blockers.
3. Being type (`being_` traits), race (`creature_` traits), religion, culture, other traits.
4. Wealth, piety, prestige, and user variables.
5. Other effects.
6. Event firing (`trigger_event`).
7. `death`

<details>
<summary>Example</summary>

```
save_scope_as = target_test

culture = culture:gilnean

death = { death_reason = death_execution killer = root }

random_courtier = {
	add_character_flag = placeholder_ongoing_flag
	
	add_gold = 1500

	trigger_event = TEST.10
}
```
</details>