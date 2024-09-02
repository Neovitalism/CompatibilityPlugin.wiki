# Quest Types
| `type:` | Description | `variable:` |
|-|-|-|
| `breed-pokemon` | This quest is progressed when an egg matching the Spec Identifier is collected. | [SpecIdentifier](#spec-identifiers) |
| `catch-pokemon` | This quest is progressed when the player catches a Pokémon matching the Spec Identifier. | [SpecIdentifier](#spec-identifiers) |
| `defeat-trainers` | This quest is progressed when the player defeats a trainer. | "all", "extras", "not-extras" |
| `evolve-from` | This quest is progressed when the player evolves a Pokémon matching the Spec Identifier. | [SpecIdentifier](#spec-identifiers) |
| `evolve-to` | This quest is progressed when the player evolves a Pokémon into a Pokémon matching the Spec Identifier. | [SpecIdentifier](#spec-identifiers) |
| `hatch-pokemon` | This quest is progressed when the player hatches a Pokémon matching the Spec Identifier. | [SpecIdentifier](#spec-identifiers) |
| `kill-pokemon` | This quest is progressed when the player defeats a Pokémon matching the Spec Identifier.| [SpecIdentifier](#spec-identifiers) |
| `level-pokemon` | This quest is progressed when the player levels a Pokémon matching the Spec Identifier. | [SpecIdentifier](#spec-identifiers) |
| `pick-apricorn` | This quest is progressed when the player picks an Apricorn specified by the Apricorn Identifier. | [ApricornIdentifier](#apricorn-identifiers) |
| `pick-berry` | This quest is progressed when the player picks a Berry specified by the Berry Identifier. | [BerryIdentifier](#berry-identifiers) |
| `take-picture` | This quest is progressed when the player takes a picture of a Pokémon matching the Spec Identifier. | [SpecIdentifier](#spec-identifiers) |

# Identifiers
## Spec Identifiers
Spec identifiers are the most powerful of the Identifier types, able to specify any Pokémon down to the T. Spec identifier tags are not case-sensitive. Some specs have special rules, and some can only be used in certain quest types, specified in their descriptions if applicable. Multiple spec identifiers may be specified at once by separating them with a comma. For example, `p=ponyta,p=rapidash,shiny` will check if the Pokémon is a shiny Ponyta or Rapidash. All spec identifiers are found in the chart below. Remove all spaces from any entries. To solely check for any Pokémon, use "type=any", otherwise if no species is specified it will automatically check any Pokémon.
| Spec | Values | Description |
|-|-|-|
| `AB=` | [abilityName] | Checks if the Pokémon has an ability by this name. Using more than one of this spec acts as "OR". |
| `Boss=` | [bossName], "any" | Checks if the Pokémon is a boss of the specified type. Using more than one of this spec acts as "OR". Only usable in `kill-pokemon` and `take-picture` quest types. "Any" will simply check if the Pokémon is a boss. |
| `Form=` | [formName] | Checks if the Pokémon is the given form. Using more than one of this spec acts as "OR". |
| `Gen=` | [generationNumber] | Checks if the Pokémon is from the given generation. Ignores forms. Using more than one of this spec acts as "OR". |
| `Gender=` | "Male", "Female", "Genderless" | Checks if the Pokémon is the given gender. Only pays attention to the last gender entry, only one is allowed. |
| `HiddenAB` | | Checks if the Pokémon has its hidden ability. |
| `Legendary` | | Checks if the Pokémon is Legendary or Mythical. |
| `Legendary=Only` | | Checks if the Pokémon is Legendary only. |
| `Mythical` | | Checks if the Pokémon is Mythical. |
| `Nature=` | [natureName] | Checks if the Pokémon has the specified nature. Using more than one of this spec acts as "OR". |
| `OT=` | "True", "False" | True checks if the player is the Pokémon's original trainer. False checks if the player isn't the Pokémon's original trainer. |
| `Palette=` | [paletteName] | Checks if the Pokémon has the specified palette. Using more than one of this spec acts as "OR". |
| `Parent` | | Checks the parents instead of the offspring for the `breed-pokemon` type. |
| `PKRS` | | Checks if the Pokémon has pokerus. |
| `P=` | [pokemonName] | Checks if the Pokémon is of the specified species. Using more than one of this spec acts as "OR". |
| `Shiny` | | Checks if the Pokémon is shiny. |
| `Status=` | "Burned", "Frozen", "Asleep", "Poisoned", "Paralyzed" | Checks if the Pokémon has the given status effect. Using more than one of this spec acts as "OR". |
| `Type=` | [typeName], "any" | Checks if the Pokémon has the given type. Using more than one of this spec acts as "OR". |
| `UltraBeast` | | Checks if the Pokémon is an Ultra Beast. |
| `Unbreedable` | | Checks if the Pokémon is unbreedable. |
| `Uncatchable` | | Checks if the Pokémon is uncatchable. |
| `Untradeable` | | Checks if the Pokémon is untradeable. |
| `Wild=` | "True", "False" | Checks if the Pokémon has an owner or not. |

## Apricorn Identifiers
Apricorn identifiers are the different colours of Apricorns (not case-sensitive), that's it. All options are "Red", "Yellow", "Blue", "Green", "Pink", "White", "Black", and "Any". You can specify multiple apricorns by adding a comma between each, like so: "red,blue,green,yellow".

## Berry Identifiers
Berry identifiers are simply the name of any berry, not case-sensitive, like "Sitrus", "aguav", or "oRaN". You can specify multiple berries by adding a comma between each, like so: "sitrus,aguav,oran". You can simply put "any" to specify any berry. 
