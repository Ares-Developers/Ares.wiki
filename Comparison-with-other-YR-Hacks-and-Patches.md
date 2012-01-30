# Comparison with other YR Hacks and Patches
This page can be used to list and explain the differences between Ares and other YR hacks and patches. Ares's own bugfix- and feature-lists are present in the manual, so this page should focus on instances where the same fundamental feature differs between two patches, or features present in other patches that Ares does not contain yet.

## NPatch
### Differences in similar Features
* **General**: Most differences in similar features are related to coding, how the tags work, how they are named etc.
* **EMP and Iron Curtain for Warheads**: NPatch uses the _Damage_= tag to control how long the affected unit will stay affected. Ares use new tags and not the damage tag to control this, allowing units to damage and use EMP/Iron Curtain at the same time. Also possibly for this reason, Ares EMP & Iron Curtain Warhead logic does not work with animation Warheads, whereas in NPatch they do. Ares can also use negative values which removes the effect. Such feature does not exist in NPatch.
* **Sides**: 
	- NPatch allows custom EVA voices for new sides, while Ares forces new sides to use third side EVA.
 	- Ares uses no hardcoded filenames for various country-related graphics (flags etc.) while NPatch does.
 	- NPatch only allows one additional side (NPatch Special Edition) or three additional sides (NPatch Autumn Edition, according to documentation). Ares allows one to add 16 fully working sides.
* **Custom armor types**: Ares custom armor feature is much flexible and easier to use than NPatch equivalent, as it allows _Verses=_ values to default to those of an another armor type, custom or not. Custom armor types can also work as an substitute to NPatch Immunity logic in most cases.
* **Prerequisite lists**: In NPatch, you can have maximum of three different prerequisite lists available for a TechnoTypes. Ares supports practically infinite amount of such lists on a single TechnoType.
* **Customizable laser thickness**: _LaserThickness_ in Ares is very limited and does not allow lasers thicker than the Prism Tower 'big' laser. In NPatch can you extend the thickness as thick as you like, altough the laser drawing code hasn't been improved and bigger lasers look 'flat'.

### Features missing from Ares
* Chrono Factory (unit is delivered by Chronoshift).
* DropPod Factory (unit is delivered by drop pod).
* Paradrop Factory (unit is delivered by paradrop).
* Non-VTOL Aircraft.
* Command line switch to output list of missing string table entries.
* Custom crew for specific units.
* Custom Radiation types.
* Bounty.
* Unit upgrade morphing with veterancy.
* Custom weapon cursors.
* Bespoke Main Menu.
* TechLevel slider.
* Toggle Power can replace click-repair.
* Super weapons: 
 * DropPod
 * EMPulseCannon
 * Hunterseeker
 * SpySat
 * Upgrade

### Bugfixes present in NPatch, but not in Ares
* Global variables work with save files.
* _[Radiation] -> RadColor=_ red & blue color values no longer hardcoded on snow theatre maps.

## NPatch Extended
**Note: Almost everything detailed above in 'NPatch' section still applies here as well.**
### Differences in similar Features
* **Damaging/killing occupants inside buildings**: NPatch Extended offers a simplified version of this feature, where Warhead will only either kill one occupant or all of them in one hit. _CellSpread_ is also factored in, which would mean that with larger _CellSpread=_ values, the building is affected multiple times by the same Warhead in one shot. In Ares this feature is much more customizable, with percentage chances and multipliers determining the chance of an occupant being killed.
* **Warhead ripple effect**: In NPatch Extended the ripple effect radius is always same as the one displayed when using Psychic Dominator. In Ares, the radius can be specified.
* **OpenTopped=yes vehicles & experience**: In NPatch Extended you have a simple boolean flag on VehicleType, which makes the passengers gain all the experience from kills instead of the vehicle, unless the infantry inside are already at elite stage or have _Trainable=no_ set. Ares offers much larger degree of control over how much experience is shared between the vehicle and passenger and under what circumstances.
* **Alternate water voxels for VehicleTypes**: In NPatch Extended this feature is based on Siege Chopper _IsSimpleDeployer=yes_ logic, enabling usage of turrets with such vehicles. In Ares, it works more like the same feature in Tiberian Sun, where turrets are not supported.

### Features missing from Ares
* Converting VehicleTypes to another via deploy function
* Ability to force AI respect BuildLimit=.
* Mind-controlled units sharing a defined percentage of their gained experience with controller.
* Looping _IsGattling=_ weapon systems.
* Ability to define up to 5 firing offsets for burst-fire weapons using _AlternateFLHX=_.
* Ability to force TechnoType to use their weapon _ROF=_ as a delay between burst-fire weapon shots.
* Warhead screen shake effect can be limited to the visible portion of screen instead of the whole map.
* Screen shake effects that only apply when weapon is fired, limited to the visible portion of screen and can be used together with the normal Warhead shake effect.
* Ability for certain Warheads to prevent triggering InfantryType _DeathWeapon=_.
* Custom scatter radius for _Inaccurate=yes_ projectiles.
* Ability to prevent Warheads with high _CellSpread=_ values from affecting airborne targets.
* Can define cloak/uncloak sound events on per TechnoType basis for _Cloakable=yes_.
* Ability to force AI to build N instances of a BuildingType instead of just one.
* Ability to specify separate _ROT=_ value for VehicleType turrets.
* Customizable _Airburst=yes_ weapon _Cluster=_ amount.
* Non-crashable AircraftTypes.

### Bugfixes present in NPatch Extended, but not in Ares
* Issuing stop command to an unit with a weapon that has _Burst=_ value greater than 1 during firing no longer resets the burst counter.
* Units are no longer immune to damage while being repaired at shipyards.
