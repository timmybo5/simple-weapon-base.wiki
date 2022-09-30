## Ammo types

New ammo types can be added by extending the AmmoTypes class in the `SWB_Base` namespace.

```
namespace SWB_Base
{
    public partial class AmmoTypes
    {
        public static AmmoType CustomType => new(99, "Custom");
    }
}
```
