**CURRENTLY, CITIZENS IS NO MORE COMPATIBLE WITH KARMA 1.14.0. THIS FEATURE WILL BE BACK LATER**

Citizens NPCs are not real players, then they can't get or lose kama on fights. Howether, you can set an certain amount of karma on the NPCs in order to reward or punish players killing them.

While NPCs does not have karma as specified below, they will be ignored on fights.

To put an amount of Karma to the citizen, select the NPC with 
* `/npc sel ID` (or `/npc sel` while looking an npc)
Then set the amount of karma you want with
* `/npc metadata set Karma <double>`

Be careful, set 0 karma will not make them ignored on fights again: you have to REMOVE the metadata entirely with:
* `/npc metadata remove Karma`