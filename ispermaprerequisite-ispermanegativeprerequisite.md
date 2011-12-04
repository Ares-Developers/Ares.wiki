# IsPermaPrerequisite / IsPermaNegativePrerequisite
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
In C&C: Tiberian Sun, the Tech Center, once built, could be sold with all additional building options it added remaining buildable. In RA2, this was removed for obvious reasons. However, I would like to request to give buildings (or anything else that might serve as Prereq in RP2) a "IsPermaPrerequiste=" (or "IsPermaNegativePrerequisite=") setting to restore this function if set to "yes". This would allow things like, say, having a facility that launches a RA-style Spy Sat and transforming into another structure upon firing the SW (if the "Transform upon SW fire" feature is put in). The transformation would ensure that the Spy Sat cannot be fired again from the same structure. However, if the structure is destroyed or sold, the player would be able to build a new one and launch the satellite again, which, because having no effect whatsoever, would be a gameplay debuff. However, if using IsPermaNegativePrerequiste=yes on the transformed structure and set NegativePrerequisite= on the original structure to the transformed structure, the player could not build it again, which would improve gameplay (IMO).

Of course, you could also use "IsPermaPrerequisite=yes/no" for both Prereq and NegPrereq, or use a setting PermaPrerequisite= / PermaNegativePrerequisite= on the buildable object itself rather than the object that serves as prereq...

## Specification details
### Goals
* This needs to be filled by a supporter/drafter of this specification.

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=315) by Bug Importer/bug-importer
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/ispermaprerequisite-ispermanegativeprerequisite)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/ispermaprerequisite-ispermanegativeprerequisite)