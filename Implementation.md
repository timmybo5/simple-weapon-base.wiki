# Installing WIP

Using the base into your own gamemode can be done by:
1. Player
    * If you want to base your player on the demo player class with all animators and controllers setup then extend your player class with the 
      `SWB_Player.PlayerBase` class and `SWB_Base.ISWBPlayer` interface.
         * `MyPlayer : PlayerBase, ISWBPlayer`
    * If you want to make your own player base compatible then you only need to implement the `SWB_Base.ISWBPlayer` interface.
         * `MyPlayer : ISWBPlayer`

2. If you want the demo HUD (scoreboard, inventory, killfeed) you'll need to initialize it in your game constructor 
```
using SWB_HUD;

public partial class ExampleGame : Sandbox.Game
{
    public HUD UI;

    public ExampleGame()
    {
        if (IsServer)
        {
            UI = new HUD();
        }
    }
}
```