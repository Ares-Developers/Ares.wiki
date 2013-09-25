# The AttachEffect system

This page was written as a step-in documentation until the system doesn't hit trunk and thereby the Ares manual.

***

## Changes after Ares 0.4

Added:

**AttachEffect.ForceDecloak** - boolean, defaults to false: if set, unit will be forced to decloak when the AE gets applied (useful for nondamaging anim-based AttachEffects).

**AttachEffect.DiscardOnEntry** - boolean, defaults to false: if set, the AttachEffect will be removed when the unit is removed from map (entering a building or another unit). Otherwise it'll work like the footnote of this page.

***

## Specification

The AttachEffect system was designed as a spiritual successor to NPatch's Upgrade logic, but unlike that one, it was aimed to not be limited only to superweapons. AttachEffect tags can be applied to both the Big Four and Warheads, unless stated otherwise.

AttachEffect tags are the following:

**AttachEffect.Animation** - AnimationType : the animation which should be played on the unit affected.
_NB: this animation gets hardcoded (ignoring LoopCount value) to endlessly loop while the effect is alive._

**AttachEffect.Duration** - integer: the duration of the effect in frames. Use -1 for infinite.

**AttachEffect.Cumulative** - boolean, defaults to false: If set to true, unlimited amount of this type of AttachEffect from this warhead can be on the target (it is stackable). If false, then only one instance of this type of the AttachEffect can be on a single unit and that one instance gets expanded. Defaults to false.

**AttachEffect.AnimResetOnReapply** - boolean, defaults to false: If this type of AttachEffect is not stackable, this flag resets the animation on every time of reapplying.

**AttachEffect.TemporalHidesAnim** - boolean, defaults to false: If TechnoType with this type of AttachEffect applied on it is affected by warhead with Temporal=yes and this flag is set to true, the animation is removed until the TechnoType is freed from the effect of the warhead.

**AttachEffect.SpeedMultiplier** - float, defaults to 1: multiplier to speed while the AttachEffect lasts

**AttachEffect.ArmorMultiplier** - float, defaults to 1: multiplier to armor while the AttachEffect lasts

**AttachEffect.FirepowerMultiplier** - float, defaults to 1: multiplier to firepower while the AttachEffect lasts

**AttachEffect.Cloakable** - boolean, defaults to false: specifies if the affected unit should be cloakable while the effect lasts.

**AttachEffect.Delay** - integer, only gets read in TechnoType: defines how many frames should pass between a recreation of the AttachEffect of the unit itself.

AttachEffect behave exactly like IvanBombs, their state doesn't change while in a transport, while under a temporal effect and so on.