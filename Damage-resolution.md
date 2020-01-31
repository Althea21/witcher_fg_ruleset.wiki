> :information_source: _introduced in version beta 0.4_

You can roll damage after a successfull attack or using the modifiers to activate critical, location, strong attack, ...
![Modifiers](https://docs.google.com/drawings/d/e/2PACX-1vSLBnzJEbLjL8xWMcCDpv7-G6-B2O8x7nJadSpawedrbCt36hUA45WIFh8sglmPx-W-y_PXdpNabDAJ/pub?w=692&h=437)

When rolling damage while you're targeting an opponent, all needed parameters will be automatically taken into account and damage resolved according to this chart (Source - reddit : [Colored Flowchart](https://drive.google.com/file/d/1VMTenfkHGN0bu3T6l1eec11cduXvXbRt/view) (by [Jasontherand](https://www.reddit.com/user/jasontherand)) : 

![damage chart](https://docs.google.com/drawings/d/e/2PACX-1vTzzTZLLrxmniL470xDksm0mImzNyMNV38tD_WtwLuh3T0_MlB5WoXsQqjYDXk9zhk7tTYEr2bG_iVD/pub?w=836&h=685)

## Location
If the attack is not aimed (no aiming modifier check), then location will be rolled automatically. This is also true for critical location.

## Armor
Armor is includd in damage resolution depending on location. If final damages exceed armor SP, it will be reduced by 1.
### Special case : soft spot
Some monsters have a soft spot in their armor, reducing SP in that location and cancelling damage resistances.
To enable this, you need to check the "Soft spot" damage modifier manually **before** rolling the damages. It will be effective only if target has a "soft spot X" vulnerability (where X is the new SP).

## Resistances and vulnerabilities
Damages types, as well as armor and npc resistances, and vulnerabilities, need to be correctly configured to be included in damage calculation. (See [this page](https://github.com/Althea21/witcher_fg_ruleset/wiki/Damage-type,-Resistances,-Vulnerabilities-encoding) for more information)

## Planned evolutions
Will be added in later updates : 
* On going damages (bleeding, poison, ...) as well as oil damages/resistances/vulnerability, 
* Multiple location damages (bombs, ...)
* Spell damages automation

