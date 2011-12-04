# Give new sides a voice(EVA.Tag=)
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
Right now, the new sides in Ares dont have a voice, they are mute!
EVA.Tag= exists in manual, but not in the DLL.

Example(my version):

evamd.ini:
[EVA_ConstructionComplete]
Text=Construction Complete.	
Russian=csof048
Allied=ceva048
Yuri=cyur048
Alien=al048
Priority= LOW

rulesmd.ini
EVA.Tag= Allied|Russian|Yuri|Alien (these are available, you can add as many as you like)

If set to Alien, it would load all Alien= tag in each section in evamd.ini and use them for EVA.


##### ADDITIONAL INFORMATION  #####
DCoder is aware that the new sides dont have a voice, but wont implant this unless  this get some support. So vote if you dont want to have mute sides!

## Specification details
### Goals
* This needs to be filled by a supporter/drafter of this specification.

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=1687) by YR M0ddEr/yr-m0dder
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/give-new-sides-a-voice-eva.tag)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/give-new-sides-a-voice-eva.tag)