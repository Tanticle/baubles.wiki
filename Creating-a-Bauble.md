## Choosing An Implementation
Baubles 2 provides two ways of giving items specific behaviour of how they interact with the mod. Those being:

* A simple `IBauble` interface that can be implemented into the item class itself. This is recommended if your mod has a hard dependency on Baubles 2, and it will never be missing.
* The ``baubles:bauble`` ItemCapability, which implements the IBauble interface. An item needs to provide this capability when queried, and is the recommended option when Baubles 2 is _optional_, as it can simply be omitted if the mod is not found.

Regardless of which option is chosen, the implementation remains the same.

## Defining Behaviour
A bauble implementation is composed out of only 5 methods. These methods can be implemented however a developer wishes, with all of them being defaulted to "no behaviour" if not implement. All of them provide the same 3 arguments:
* The `BaubleType`, an enum which defines the slot this method is currently evaluated on. This may be interesting to you if your bauble can be put into multiple slots.
* The ItemStack, the bauble ItemStack currently being evaluated.
* The Player, the current holder of the `BaubleType` and ItemStack, interacting with both.

| Method Name | Purpose |
|-------------|---------|
| `onWornTick` | Called every tick when the bauble stack is present within a bauble slot. |
| `onEquipped` | Called when the bauble stack is put into a bauble slot. |
| `onUnequipped` | Called when the bauble stack is removed from a bauble slot. |
| `canEquip` | Determines whether the bauble stack can be put into a bauble slot. |
| `canUnequip` | Determines whether the bauble stack can be removed from a bauble slot. |

**Note:** With the exception of `canEquip` and `canUnequip`, which are only executed on the server, all methods are fired on both the client and the server.

Alternatively, Baubles 2 also exposes 3 different events that can be used to execute logic on a bauble slot and its associated ItemStack. Those events are `BaublesEvent.Equip` and `BaublesEvent.Unequip`respectively. Both are only fired on the server and can be cancelled to abort the action that triggered it. In addition to that is also the `BaublesEvent.WornTick` event which is fired every tick for every slot currently containing an ItemStack. This particular event is fired on both the server and the client. Lastly, all 3 events provide the current `BaubleType` slot, the current `ItemStack`` and the player holding the ``IBaubleHolder`` attachment.

**Note:** The events are fired before the associated functions in the `IBauble` interface are called. Therefor, if the ``Equip`` or ``Unequip`` events are cancelled, these methods will not be called.

## Determining Slots
Finally, a bauble that cannot be put into a bauble slot is somewhat worthless. As such, the valid bauble slots for this specific bauble need to be specified. This is done via tags in a simple datapack. For more information on that, see [Datapack Configuration](https://github.com/Tanticle/baubles/wiki/Datapack-Configuration).

Alternatively, `DataComponents` can be used to define what slots are valid for the given bauble. The ``DataComponentType`` for the bauble component can be found in the root class of ``Baubles``, and represents a ``List<BaubleType>`` of valid slots.

**Tip:** For data generation, the ``Baubles#Tags`` inner class contains all TagKeys for easy usage.