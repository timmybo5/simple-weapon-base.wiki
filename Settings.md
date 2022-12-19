SWB provides some base settings that you can toggle.

* `swb_sv_showhud`: Enable HUD for all clients
* `swb_sv_autoreload`: Reload weapons automatically when shooting if empty
* `swb_sv_customization`: Enable the customization menu (Q)
* `swb_sv_debug_bullets`: Shows physical bullet path and distance

To toggle these settings you can use `ConsoleSystem.Run` on the server side.
```
public WarboxGame()
{
  ConsoleSystem.Run("swb_sv_customization", 0);
}
```