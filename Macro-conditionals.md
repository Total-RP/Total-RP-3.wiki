Macro conditionals let you define multiple behaviours for an Automation action based on conditions on your character at any given point.

The format of a macro conditional is the following: `[condition] value_if_true; value_if_false`.

You can put conditions next to each other to indicate all conditions must be true for the first choice. For example, `[condition1][condition2] value_if_true; value_if_false` will return `value_if_true` only if `condition1` AND `condition2` are met.

You can also chain conditions on the second choices. For example, `[condition1] value_1; [condition2]value_2; value_3` will return
- `value_1` if `condition1` is true
- `value_2` if `condition1` is false and `condition2` is true
- `value_3` if both `condition1` and `condition2` are false

## Available macro conditionals

A list of default macro conditionals is available [on Wowpedia](https://wowpedia.fandom.com/wiki/Macro_conditionals).

In addition to those conditionals, you can use the following custom Total RP 3 conditionals (*Non-English clients can use either the English version or the localized version shown in the addon*):

- `[afk]`: Checks if the character is AFK
- `[altform]`: *(Worgen/Evoker only)* Checks if the character is in their **human** form (Example: `[altform] Human Profile; Worgen Profile`)
- `[character:*CharacterName*]`: Checks if the current character is called CharacterName (in-game name)
- `[dnd]`: Checks if the character is DND
- `[instance]`: Checks if the character is in an instance
- `[location:*Zone Name*]`: Checks if the zone in the minimap text is Zone Name
- `[profile:*ProfileName*]`: Checks if the current profile (as it appears in the Profiles list) is called ProfileName
- `[pvp]`: Checks if the character has PvP enabled
- `[realm:*RealmName*]`: Checks if the current character is on the RealmName realm
- `[rpstatus:ic]` or `[ic]`: Checks if the character is In Character
- `[rpstatus:ooc]` or `[ooc]`: Checks if the character is Out of Character
- `[warmode]`: Checks if the character has war mode enabled
