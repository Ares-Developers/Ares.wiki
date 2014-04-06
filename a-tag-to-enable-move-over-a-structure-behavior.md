# A tag to enable "move over a structure" behavior
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
Currently, there are two ways to enable movement through (or over) a structure - LaserFence=yes or Firestorm.Wall=yes. One could want to use such for a land mine or some kind of underground structure.

First one will make the building immune to weapons and in case it has a weapon/death weapon it will force an electro infantry death animation.

Second one is an important logic to sacrifice and some would possibly want to have both firestorm and a land mine objects can move over.

Unless someone has an idea for a workaround, I'd like to request a new tag for buildings to enable such behavior.

## Specification details
### Goals
* Uncoupling Firestorm.Wall passable behavior from the Firestorm feature
* Replacement for Tiberian Sun's IsLimpetMine

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

### Implementation
[BuildingType]IsPassable= (boolean, defaults to no): Whether the cells the building occupies can still be entered or stood on by vehicles and infantry.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=1549) by Speeder/speederyr
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/a-tag-to-enable-move-over-a-structure-behavior)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/a-tag-to-enable-move-over-a-structure-behavior)