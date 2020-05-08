> :information_source: _introduced in version beta 0.4_

This page explains how to properly encode damage type, resistances and vulnerabilities for them to be correctly applied to the target. This applies to anything that deals or receive damage (weapons, magic, armor, npc, ...)

* [Damage Type](#damage-type)
* [Special Case : Meteorite](#special-case--meteorite)
* [Special Case : Silver Damage](#special-case--silver)
* [Resistances and Vulnerabilities](#resistances--vulnerabilities)


## Damage Type
When encoding damages you must specify which type it is if you want the resistances and vulnerabilities to work properly. When editing a damage you always have a "Type field". Here's the list of supported damages type : 

Damage Type | Encoding
------------|---------
Piercing | P
Slashing | S
Bludgeoning | B
Exploding | E
Fire | fire
Freeze | freeze 
Poisonning | poison
Bleeding | bleed
Elemental (magic) | Element(X) where X can be one of : fire, air, water, earth or mixed
Silver | silver (see [below](#special-case--silver-damage))

:information_source: You can specify several type by using coma (,) as separator (example : S, P)

## Special Case : Meteorite

Meteorite is an effect that must be checked while editing the weapon : 

![Meteorite effect](https://docs.google.com/drawings/d/e/2PACX-1vQ5fg0ZUoTdIquQLqyhkYYTo7DQUrSX-deqcuZpyuqT-A_RbZu7umOuN-q8L6Q3tol5BT_9nYSn1ef6/pub?w=396&h=644)

Meteorite susceptibility is based on the target nature (see [Options](https://github.com/Althea21/witcher_fg_ruleset/wiki/Ruleset-Options#house-rule--silver-vulnerability-management)). 

## Special Case : Silver

Here's how to properly encode silver damage.

> :warning: In case, you're editing a NPC sheet, first check it is unlocked (the padlock at the top right corner must be open. If not, click on it to unlock sheet)

In the combat tab of your character (or NPC) sheet, open the weapon details by clicking on the "i" icon at the end of the line.

Say your weapon sword is the basic witcher's silver sword that makes 1D6+2 damage and 3D6 silver damage. Edit the damage list and add a first damage item. Drop 1D6 in the dice field, add "2" to the bonus field (don't forget melee bonus using the stat bonus cycler). The damage type for this one must be "P, S" (aka piercing and slashing).

Add a second damage item and now drop 3D6 in the dice field. This time, Type must be "Silver, P, S"

Here's what you should eventually have :

![Silver sword sample](https://docs.google.com/drawings/d/e/2PACX-1vQUmB_AIMF2GG7Fbgktr1HvMKddyT1opuM3Xen8ZZfJUmd2idebbE7P9T1mdhEJHA9JaZrW0QIh5nxK/pub?w=672&h=721)

When rolling damage, the silver damage dice will be shown in lighter gray and the chat result will show each damage type result separately : 

![Silver Damage](https://docs.google.com/drawings/d/e/2PACX-1vRRRAxRgGFEB7U_rXOFiV1IBVCEBKeYIntI2GRAyHoJ70ncQAKzgXjRjpEs7td0Ddil-xC6f0a6xBy0/pub?w=405&h=126)

The silver damage will be taken into account only when damaging a silver vulnerable opponent.
Silver susceptibility is based on the target nature (see [Options](https://github.com/Althea21/witcher_fg_ruleset/wiki/Ruleset-Options#house-rule--silver-vulnerability-management)). 


## Resistances & Vulnerabilities
When encoding resistances and vulnerabilities you must specify which type it is if you want the damage resolution to work properly. Here's the list of supported resistance and vulnerabilities type : 

Damage Type | Encoding
------------|---------
Piercing | P
Slashing | S
Bludgeoning | B
Exploding | E
Fire | fire
Freeze | freeze 
Poisonning | poison
Bleeding | bleed
Elemental (magic) | Element(X) where X can be one of : fire, air, water, earth, mixed or all
[Soft spot](https://github.com/Althea21/witcher_fg_ruleset/wiki/Damage-resolution#special-case--soft-spot) | soft spot X (where X is the new SP)

Silver and/or meteorite susceptibility are not handled this way but is inherent to the target nature (see [Options](https://github.com/Althea21/witcher_fg_ruleset/wiki/Ruleset-Options#house-rule--silver-vulnerability-management)). 

:information_source: Oil vulnerabilities will be added in a later update
