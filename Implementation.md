# Content Description
* Attachments _(optional)_
  * A few default attachments
* Code
  * deathmatch_dep _(optional)_
    * Inventory
    * Scoreboard
    * Inventory
  * swb_base **(required)**
    * Core functionality
  * swb_css, swb_explosives, swb_weapons _(optional)_
    * Example weapons
* Fonts _(optional)_
  * UI fonts
* Materials _(optional)_
  * Used for customization and UI
* Particles _(optional)_
  * Used for the example weapons
* Shaders _(optional)_
  * Used for the example weapons and attachments
* Sounds _(optional)_
  * Used for the example weapons
* Weapons _(optional)_
  * Example weapons

# Installing WIP

Using the base into your own gamemode can be done by:
1. Implementing the PlayerBase class into your player class `partial class MyPlayer : PlayerBase` 
   and calling the PlayerBase constructor on your player constructor `public MyPlayer() : base() {}` 
3. If you want the Deathmatch HUD (scoreboard, inventory, killfeed) you'll need to initialize it in your game constructor 
```
public Game()
{
  if ( IsServer )
    {
      new DeathmatchHud();
    }
  }
}
```