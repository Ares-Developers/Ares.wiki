# Customizable "Airstrike Confirmed" voice
This specification was automatically generated from a feature request imported into Ares's LaunchPad bugtracker.
If you are interested in fleshing out this feature, please update this page.

## Original Request
The title basically says it all, but it would be cool to be able to customize the voice/sound that is played when the planes that are summoned by an "Airstrike" type weapon (like Boris' laser designator) arrive.

## Specification details
### Goals
* This needs to be filled by a supporter/drafter of this specification.

### Suggestions / Notes
* This needs to be filled by a supporter/drafter of this specification.

### Implementation
Ares supports to customize airstrike related voices. These flags can be defined on the designator unit like Boris and the aircraft (the designator's flags take precedence). If a flag isn't set on any of those, the respective [AudioVisual] flag is used. To disable an airstrike voice, set it to an empty sound.

[TechnoType]VoiceAirstrikeAttack= (soundmd entry) Specifies the voice played when the airstrike is called in and the team enters the map.

[TechnoType]VoiceAirstrikeAbort= (soundmd entry) Specifies the voice played when the designator unit is killed before the aircraft had a chance to fire.

## See also
* [Original request](http://bugs.renegadeprojects.com/view.php?id=279) by Professor_Tesla/professor-tesla
* [Imported request at LaunchPad](https://bugs.launchpad.net/ares/+bug/customizable-airstrike-confirmed-voice)
* [Blueprint meta-data at LaunchPad](https://blueprints.launchpad.net/ares/+spec/customizable-airstrike-confirmed-voice)