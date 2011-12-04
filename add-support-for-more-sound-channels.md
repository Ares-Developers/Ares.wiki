# Add support for more sound channels
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
On an 5.1 system, YR uses only the front left and the front right channels as sound output, the others are silent.


##### ADDITIONAL INFORMATION  #####
This doesn't need Pro Logic or other complicated stuff. IMO a following script is enough (first is left channel, second is right, values are percentages) (a similar script is used by my ffdshow to remix 2.0 input into the 5.1):
Center (0,75; 0,75)
SideL (0,75; 0)
SideR (0; 0,75)
BackL (0,5; 0)
BackR (0; 0,5)
Back Center (used by old Surround) (0,5; 0,5)
Subwoofer (0,75; 0,75)

## Specification details
### Goals
* This needs to be filled by a supporter/drafter of this specification.

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=1548) by Zimmermann Gyula/graiondilach
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/add-support-for-more-sound-channels)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/add-support-for-more-sound-channels)