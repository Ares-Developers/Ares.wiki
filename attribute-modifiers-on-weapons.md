# Attribute modifiers on weapons.
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
Basically, what this would be is some kind of modifier to, for example armour or speed etc. that can be applied to a weapon. I.e. weapon X fires, decreases ROF of enemy unit; friendly unit uses area-effect weapon Y, increases armour of all nearby friendly units. Another way of putting this would be the ability to apply the veteran modifiers in [General] to a weapon or warhead, and that any unit hit by this weapon / warhead will have these modifiers applied.

So, tag-wise, something on the weapon (or warhead) like this:
[Weapon]
ArmorModifier=0.9 (multiplier to armour)
SpeedModifier=0.75 (multiplier to speed)
ROFModifier=1.5 (multiplier to rate of fire)
SightModifier=0.8 (multiplier to unit's sight)
DamageModifier=1.0 (multiplier to target's weapon damage)
SelfImmune=yes (in the case of area-effect weapons, does this affect the firing unit)

The modifiers should be 1.0 by default (i.e. nothing modified).
This could be used to create some interesting effects with units, for example a rudimentary recreation of the BfME Leadership logic, which increases the attributes of nearby friendlies.

## Specification details
### Goals
* This needs to be filled by a supporter/drafter of this specification.

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=255) by Nighthawk/nighthawk
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/attribute-modifiers-on-weapons)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/attribute-modifiers-on-weapons)