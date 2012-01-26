# Comparison with other YR Hacks and Patches
This page can be used to list and explain the differences between Ares and other YR hacks and patches. Ares's own bugfix- and feature-lists are present in the manual, so this page should focus on instances where the same fundamental feature differs between two patches, or features present in other patches that Ares does not contain yet.

## NPatch
### Differences in similar Features
* Global: Most differences in similar features are related to coding, how the tags work, named etc.
* EMP and Iron Curtain for warheeads: NPatch uses the _Damage_= tag to control how long the affected unit will stay affected. Ares use new tags and not the damage tag to control this, allowing units to damage and use EMP/Iron Curtain at the same time. Ares can also use negative values which removes the effect. NPatch disallow this.
* Sides: 
	- NPatch allow custom EVA voices for new sides while Ares force new sides to use Yuri's EVA
 	- Ares use no hardcoded filenames(for flags etc) while NPatch does
* Custom armor types: Ares custom armor feature is much stronger than NPatchs equivalence feature as it allow default values for the "verses" and much more. Ares custom armor logic can also work as the NPatch Immunity logic.
* Prerequisite: In NPatch, you can have max three different prerequisites for a techno type. Ares however have no limit.
* Customizable laser thickness: _LaserThickness_ in Ares is very limited and do not allow lasers thicker than the prism towers "big" laser. In NPatch can you extend the thickness as thick as you like.

### Features missing from Ares
* Chrono Factory (unit is delivered by chronoshift)
* DropPod Factory (unit is delivered by drop pod)
* Paradrop Factory (unit is delivered by paradrop)
* Non-VTOL Aircraft
* Command line switch to output list of missing string table entries
* Custom crew for specific units
* Radiation types
* Bounty
* Unit upgrade morphing with veterancy
* Custom weapon cursors
* Bespoke Main Menu
* TechLevel slider
* Toggle Power can replace click-repair
* Super weapons: 
 * DropPod
 * EMPulseCannon
 * Hunterseeker
 * SpySat
 * Upgrade
