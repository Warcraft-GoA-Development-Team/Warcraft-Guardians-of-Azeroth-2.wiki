Hello! In this article, you will find the code style that we use for writing events, decisions, traits, etc. It is advisable to follow this style so that other developers can have an easier time interpreting your code.

# Order of Lines
1. There should be gaps (empty lines) between the numbered groups written below. In essence, all conditions in the same number group will occur together in one code block.
2. Inside new [scopes](https://ck3.paradoxwikis.com/Scopes), the order begins anew.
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
5. Flags/traits/modifiers working as cooldowns, attempt limits, and other blockers.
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
1. `show_scope_change`, `save_event_target_as`.
2. Flags/traits/modifiers working as cooldowns, attempt limits and other blockers.
3. Being type (`being_` traits) , race (`creature_` traits), class (`class_` traits), mana effects (`remove_<5-1>_mana_effect`, `add_<5-1>_mana_effect`), religion, culture, other traits.
4. Wealth, piety, prestige, society currency, offmap currency and user variables.
5. Other effects.
6. Event firing (character_event etc.).
7. `death`

<details>
<summary>Example</summary>

```
save_event_target_as = target_test

add_trait = class_warlock_6
remove_3_mana_effect = yes
culture = gilnean

death = { death_reason = death_execution killer = ROOT }

random_courtier = {
	show_scope_change = yes
	
	set_character_flag = placeholder_ongoing_flag
	
	wealth = 1500

	character_event = { id = TEST.10 }
}
```
</details>

## [Modifiers](https://ck2.paradoxwikis.com/Modifiers)
Utilize the order given in [this article](https://ck2.paradoxwikis.com/Modifiers) while leaving a gap between modifiers similar to how they are sectioned off. For example, there should be a gap between **"Character Attribute Modifiers"** and **"Realm Modifiers"**.

<details>
<summary>Example</summary>

```
diplomacy = 2
combat_rating = 10

demesne_size = 2
vassal_limit = 1

build_cost_modifier = 0.2

vassal_opinion = 10
general_opinion = 10
```
</details>