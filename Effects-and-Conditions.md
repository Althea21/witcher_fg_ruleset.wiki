> :information_source: _introduced in version beta 0.6_

PC and NPC can suffer different effects and conditions that affects their skills. It can cause ongoing damages (fire, poison, ...) or increase/decrease their capacities (blinded, prone, ...)

From version 0.6, some of these effects and conditions are now taken into account and automated in the combat tracker.

You can see the conditions available by opening the effects window :

![effect dialog](https://docs.google.com/drawings/d/e/2PACX-1vTBgzTNcNtDuWHHY1wmbjhxCizZo-BU8sdjKW5gUvg2yqKjCKQyJdMVX3YowpmnTs6F_whDIIMkShcJ/pub?w=824&h=535)

⚠️ For now the "custom" side of the effects dialog is useless.

### Apply an effect
You have to way of applying a condition to a specific target : 
- if the target is the current character in the combat tracker, simply clocking on the button will apply the effect.
- you can also drag the button of the wanted effect on the desired target in the combat tracker

Once effect is applied all bonus/malus and damages will be handled automatically each round if needed. A message is displayed in the chat box to explain the consequence of the effect each time it's needed : 

![effect messages](https://docs.google.com/drawings/d/e/2PACX-1vQoLJwrldzHytxSSNfDO2sDOieYpvHa9yGrXb6pMjKOJfXgrAw1pr24Ru826lQOZudn8-SHIqEdJS89/pub?w=353&h=277)

### Effect duration
When you first apply an effect, its default duration is 0, it means it never expires.
You can set a specific duration (in round) that will be automatically decrease in the combat tracker each round until expiration (it will then be removed).

### Managing effects in the combat tracker
You can manage effects in the combat tracker by clicking on the effect button of the character you want : 

![effect details](https://docs.google.com/drawings/d/e/2PACX-1vSp08N64gUrN8Nb6o_hcpEn2VYWorB2ZvmSQgNmjQKjz9yQhxCh7jUMkihTS95lK9_ZQmFxj_sdVIaw/pub?w=546&h=552)

You can change its duration, visibility, remove it, ... (Core RPG functionnality)