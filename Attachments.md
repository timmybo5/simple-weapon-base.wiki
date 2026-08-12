**Attachments are capable of changing model bodygroups and parent external models at the same time.**

## Base types
A few types of base attachments are provided by default, you can always find the available types here:

![image](https://github.com/timmybo5/simple-weapon-base/assets/4988198/2fde15aa-61e9-40f1-a376-59c1025babb5)

* `SightAttachment` — ironsights/red dots, controls aim-down-sight behaviour via `AimInfo` (see below)
* `Scope2DAttachment` — 2D sniper scopes
* `SilencerAttachment` — muzzle attachments
* `LaserAttachment` — laser sights
* `RailAttachment` — mounting rails for other attachments (e.g. a rail that lets you then attach a sight)

## Creating attachment components
All the base attachment classes are abstract, you have to create a new class and derive it in order for it to show up in the component list.
Every attachment component needs a unique name (this is the identifier used to match them), then you can choose to use bodygroups, external models, or both at the same time (e.g: remove the weapon ironsights when you want to attach a scope)

```csharp
[Title( "Reflex Sight" )]
public class ReflexSightBG : SightAttachment
{
	public override string Name => "Walther MRS Reflex";
	public override string IconPath => "attachments/swb/sight/reflex/ui/icon.png";
	public override string BodyGroup { get; set; } = "sight";
	public override int BodyGroupChoice { get; set; } = 1;
	public override int BodyGroupDefault { get; set; } = 0;

	[Property]
	public override AimInfo AimInfo { get; set; } = new AimInfo()
	{
		SpreadModifier = -1f,
		AimInFOVSpeed = -1f,
		AimOutFOVSpeed = -1f,
		Sensitivity = 0.5f,
		PlayerFOVZoom = 1.1f,
	};
}
```

`SightAttachment` (and `Weapon` itself) expose aim-down-sight behaviour through a single `AimInfo` object instead of separate properties. Any field left at `-1` falls back to the weapon's default. The main fields are:
* `Sensitivity` — input sensitivity multiplier while aiming (lower is slower, `0` to disable)
* `SpreadModifier` — spread multiplier to apply while aiming
* `ViewModelFOV` — view model FOV while aiming
* `PlayerFOVZoom` — optical magnification applied to the player camera while aiming (e.g. `1.3` = 1.3x zoom)
* `AimInFOVSpeed` / `AimOutFOVSpeed` — how fast the aim transition plays in/out

More examples can be found here: https://github.com/timmybo5/simple-weapon-base/blob/master/code/DemoAttachments.cs

## Add attachment to weapon
You can now add your newly created component to your weapon object

![image](https://github.com/timmybo5/simple-weapon-base/assets/4988198/2e0a8a2e-f2e3-4ca2-99b9-4616018c1079)

## Equipping attachments
Equipping an attachment by code is instant and you can do so with the following code:

```csharp
var attachment = weapon.Attachments.Find( a => a.Name == "Walther MRS Reflex" );
attachment.EquipBroadCast();
```

To unequip you just call:
```csharp
attachment.UnEquipBroadCast();
```