You can implement demo functionality by following the steps below.

## Modularity
Almost all base parts are separable (swb_shared is always needed).
* Weapons only: `swb_base` + `swb_shared`
* Weapons with player controller: `swb_base` + `swb_player` + `swb_shared`
* Weapons with player and demo HUD: `swb_base` + `swb_player` + `swb_hud` + `swb_shared`
* `swb_editor` is optional and only needed if you want to use the Offset Editor tool (see below)

## Weapon
To create a new weapon simply create a new gameobject and attach the `Weapon` component, after you are done editing save this as a prefab.

![image](https://github.com/timmybo5/simple-weapon-base/assets/4988198/813c1417-a7e4-49ac-acee-b3d07ff99e35)

## Weapon Registry
Before you can use weapons you need to register them, create a new gameobject in the scene root and attach the `WeaponRegistry` component.
Then add the created weapon gameobject to the `Weapon Prefabs` property.

Once setup you can now use the following code to access the weapon to check its properties or clone it.
```
var weaponRegistry = Scene.Components.GetInChildren<WeaponRegistry>();
var weaponGO = weaponRegistry.Get( className );
var weapon = weaponGO.Components.Get<Weapon>( true );
```

![image](https://github.com/timmybo5/simple-weapon-base/assets/4988198/44bfcca8-c247-4de4-aa5c-2131872d59f9)

## Weapon Settings
The base offers a few settings to easily customize, your scene is required to have a `WeaponSettings` component in its root (host-controlled, synced to clients).

![image](https://github.com/timmybo5/simple-weapon-base/assets/4988198/7991c8d6-aec5-4134-986f-a6f645c5adf0)

* `Customization` (default `true`) — enables the weapon customization menu (`Q`)
* `AutoReload` (default `true`) — automatically reloads a weapon when trying to shoot with an empty clip
* `AimAssist` (default `true`) — enables controller aim assist

## Offset Editor
The `swb_editor` module adds a `swb_editor_offsets` console command which opens a model editor for calculating the position/rotation offsets used for running, aiming down sights, customizing, and other weapon animations. [Demo video.](https://www.youtube.com/watch?v=j5jRZZDgej8)

## Player
* If you want to base your player on the demo player class with all animators and controllers setup then extend your player class with the 
  `SWB.Player.PlayerBase` class.
	 * `MyPlayer : PlayerBase`
* If you want to make your own player base compatible then you only need to implement the `SWB.Shared.IPlayerBase` interface.
	 * `MyPlayer : IPlayerBase`

## HUD
If you want the demo HUD (scoreboard, inventory, killfeed) you'll need to add it to your player root panel, the provided PlayerBase does this with a property. 

![image](https://github.com/timmybo5/simple-weapon-base/assets/4988198/6de1c549-5c5f-4ef0-a10a-5f99cc5a0c43)
