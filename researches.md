# Researches
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
I was thinking about an idea to give a new bit of life to the Prerequisite mechanic. Researches, unlike upgrades you don't apply them to buildings and they don't need a construction yard. Feel Free to tinker with the idea. After building it would either blackout (to show it's been researched) or disappear, these would be put in the armory tab below superweapons. (since you can move defenses to structures)

[General]
DefaultEVAResearch=ResearchComplete
ResearchBlackout=yes/no

[StealthResearch]
UIName=Name:StealthRes
Cameo=StealthIcon
Cost=200
Prerequisite=GATECH
NegativePrerequisite=MindResearch

[MindResearch]
UIName=Name:MindRes
Cameo=MindIcon
Cost=350
Prerequisite=GATECH,GAMINDTECH (Mind Control Immune Research Center)
NegativePrerequisite=StealthResearch

[UNIT]
...
Upgrades=yes
Upgrade1Research=StealthResearch
Upgrade1Unit=SUNIT
Upgrade2Research=MindResearch
Upgrade2Unit=MUNIT
...

[UNIT2]
...
Prerequisite=GATECH,StealthResearch
...

This allows unlocking of units via research and upgrades the unit with new properties.

## Specification details
### Goals
* This needs to be filled by a supporter/drafter of this specification.

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=609) by Bug Importer/bug-importer
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/researches)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/researches)