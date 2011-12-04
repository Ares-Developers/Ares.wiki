# Harvester Features and harvesting Weapons
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
Make new harvester Features here are some Examples :
[HARV]
-Harvester.Leaking=Y/N ; does this Harvester lose ore or leak it on the ground when intered in the Over Storage States ?
-Harvester.Leaking.Rate=900 ; leak's by 1 point when frame reaches the disred number and countinoues leaking until it reach the level of the normal storage 
-Harvester.Over.Storage.min=41 ; minimum Over Storage level
-Harvester.Over.Storage.max=60 ; Maximum Storage Level
-Harvester.AutoAquire=Y/N ; dose this harvester more than the normal Level on your command ?
-Harvester.Reverse=Y/N :dose the harvester Convert the Storage Ore into money
Over time ?
-Harvester.Reverse.Rate=900 ; convert ore by 1 point when frame reaches the disred number and countinoues converting until it's full empty
-Sotrage=40
-Primary=Rapid20mm
-Secondary=Harvisting

[Harvisting]
Damege=0
Rang=3
Harvisting.Weapon=Y/N
Warhead=HarvestWH
Projectile=InvisibleLow

[HarvestWH]
Animlist=Dig
CellSpread=1 ; if this is more than on 1 the harbester will harvest more than one cell of ore

## Specification details
### Goals
* This needs to be filled by a supporter/drafter of this specification.

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=1706) by T-90/t-90
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/harvester-features-and-harvesting-weapons)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/harvester-features-and-harvesting-weapons)