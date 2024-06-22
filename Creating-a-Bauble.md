## Choosing an implementation
Baubles 2 provides two ways of giving items specific behaviour of how they interact with the mod. Those being:

* A simple `IBauble` interface that can be implemented into the item class itself. This is recommended if your mod has a hard dependency on Baubles 2, and it will never be missing.
* The ``baubles:bauble`` ItemCapability, which implements the IBauble interface. An item needs to provide this capability when queried, and is the recommended option when Baubles 2 is _optional_, as it can simply be ommited if the mod is not found.

Regardless of which option is choosen, the implementation remains the same.