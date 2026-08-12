**Every weapon's bullet behaviour is controlled by a `ShootInfo` object on the weapon component (set per-weapon in the prefab), and applies to both bullet types the base supports: hitscan (instant) and physical (bullet drop & drag).**

## Basic bullet stats
* `Damage` — damage per bullet
* `Force` — impact force applied on hit
* `HitFlinch` — how much the hit target flinches
* `Spread` — weapon spread
* `Recoil` — weapon recoil

## Penetration & Ricochet
* `Penetration` (default `false`) — allows a single bullet to pass through and continue hitting further targets (up to a maximum of 10 penetrations per bullet). Currently this only applies to player targets — it doesn't punch through world geometry like walls (materials such as glass/water are recognized internally for future penetration support, but aren't wired up to the shoot logic yet).
* `Ricochet` (default `true`) — allows a bullet to bounce off a qualifying surface when it hits at a shallow/grazing angle. Qualifying surfaces: `metal`, `wood`, `ceramic`, `plastic`, and `default`.
* `RicochetAngle` (default `30`°) — the maximum angle (measured from the surface plane) at which a ricochet can occur; lower values mean only very shallow grazing hits will bounce.
* `RicochetChance` (default `0.33`) — the chance (0–1) that an eligible grazing hit actually ricochets.
* `MaxRicochets` (default `3`) — the maximum number of times a single bullet can ricochet.

To enable penetration or tune ricochet behaviour for a weapon, edit its `ShootInfo` properties on the weapon prefab — nothing else needs to be set up.
