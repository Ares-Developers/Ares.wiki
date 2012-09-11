This specification proposes an extension to the already existing _SW.AITargeting_ flag available for all Superweapons, that controls how the AI will use such superweapon.

## Details

Currently the specification contains idead for four new AI targeting type values, listed below with their proposed effects.

**heal_infantry** - Fires the superweapon at the largest group of friendly InfantryTypes with their current strength farthest from the maximum.
**repair_units** - Fires the superweapon at the largest group of friendly VehicleTypes with their current strength farthest from the maximum.
**repair_buildings** - Fires the superweapon at the largest group of friendly BuildingTypes with their current strength farthest from the maximum.
**repair_building** - Fires the superweapon at a single friendly structure with itäs current strength farthest from the maximum.

All of them should obey RequiresTargets/House