# Enhancement to superweapons - multifire and targetself
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
SW.Multifire=yes should cause the super weapon to be fired from all buildings that house the super weapon.
SW.TargetSelf=yes should cause the super weapon to fire with a single click at the SW building.

Example:
[YAPSYT]
SuperWeapon=KillMCImmuneStuff

[KillMCImmuneStuff]
GenericWarhead.Warhead=KillMCImmuneStuffWarhead
GenericWarhead.Damage=10000
SW.Multifire=true ;new flag
SW.TargetSelf=yes ;new flag
AuxBuilding=TECH
RechargeTime=5

When a player owns a battle lab and multiple Psychic Towers, every 5 minutes they can click the SW icon to activate it. In the above example, the KillMCImmuneStuffWarhead is detonated at every psychic tower that player owns.

## Specification details
### Goals
* This needs to be filled by a supporter/drafter of this specification.

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=1360) by Marshall/m-edward
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/enhancement-to-superweapons-multifire-and-targetself)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/enhancement-to-superweapons-multifire-and-targetself)