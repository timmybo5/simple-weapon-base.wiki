# Installing WIP

Using the base into your own gamemode can be done by:
1. Implementing the PlayerBase Interface into your player class `partial class MyPlayer : PlayerBase, ISWBPlayer` 
   and calling the PlayerBase constructor on your player constructor `public MyPlayer() : base() {}` 
3. If you want the demo HUD (scoreboard, inventory, killfeed) you'll need to initialize it in your game constructor 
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