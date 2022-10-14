# Installing WIP

Using the base into your own gamemode can be done by:
1. Implementing the PlayerBase class into your player class `partial class MyPlayer : PlayerBase` 
   and calling the PlayerBase constructor on your player constructor `public MyPlayer() : base() {}` 
3. If you want the Deathmatch HUD (scoreboard, inventory, killfeed) you'll need to initialize it in your game constructor 
```
using Deathmatch.Hud;

public partial class ExampleGame : Sandbox.Game
{
    public DeathmatchHud UI;

    public ExampleGame()
    {
        if (IsServer)
        {
            UI = new DeathmatchHud();
        }
    }
}
```