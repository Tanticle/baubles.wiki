Having an item in a bauble slot is nice and all, but wouldn't it be so much fun to be able to actually _see_ it on your body? For that purpose, Baubles 2 provides a simple renderer interface with `IBaubleRenderer` that provides pre-transformed render methods for all body parts of the player without the need to consider rotation and poses.

**Tip:** When launching the game through the modding environment, a `Toggle Baubles Debug Renderer` keybind is available. This maps to `Shift + B` by default, and will toggle the rendering of an overlay on the (now semi-transparent) player model, marking the pose origins for the different model parts. This mapping can also be remapped under the "Miscellaneous" keybind category.

## Registration
Before a renderer is considered by Baubles 2, it needs to be registered by the implementing mod. As with all rendering-related things in Minecraft, this has to be done on the client. Baubles 2 exposes the `BaublesEvent.RendererRegistration` for this purpose. Other than that, one must only provide the `ResourceLocation` of the item, as well as an instance of the renderer.

Here is a simple example:
```java
@EventBusSubscriber(modid = "baubles_example", bus = EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)
public static final class ModBusSubscriber {

    @SubscribeEvent
    public static void onBaublesRendererRegistration(final BaublesEvent.RendererRegistration event) {
        event.registerRenderer(ID, new BaublesRenderer());
    }
}
```

**Fun Fact!** You can register a renderer for a bauble item that is not implementing any special behaviour using the IBauble interface or capability. If you want a regular ring, belt or amulet that shows up on your player and does nothing else, you can do that! 

## The `IBaubleRenderer` Interface
The renderer interface is compromised out of 2 distinct parts:
* The actual renderer interface that need to be implemented.
* An ever-evolving static inner `Helper` class that provides all sorts of helpful transformations, math and debug renderer functionality.

There are a total of 4 render methods, you can probably guess what each of them do by their name alone: `renderHead`, `renderBody`, `renderArm` and `renderLeg`. All of these methods will follow the transformations of the base player model, regardless of where those transformations come from. The following facts should be considered when implementing them:

* The origin point of the pose stack for each of these methods is centered on the bottom face of their respective model part.
* The `renderArm` and `renderLeg` method provide a `HumanoidArm` and `HumanoidLeg` enum respectively, indicating whether it is the right of left limb.
* The `renderArm` method also provides a `isThinModel` flag for whether the player uses the Steve or Alex model.
* All render methods provide the `BaubleRenderContext` containing the currently rendered bauble `ItemStack` and `BaubleType` slot, and any custom data one might need and populate themselves. The current `AvatarRenderState` is also provided. Those can be used to render a bauble differently based on item components and in what slot it is present, the avatar's state and custom data.

Finally, it also contains the `prepareRenderState` method to encapsulate any data needed to render the bauble properly via a `BaubleRenderContext`. However, while the 4 render methods are all optional and only need to be implemented when one wishes to have the bauble render something on those parts of the `Avatar`, this method must always be implemented. Carefully read the next section for more info on...

## The `BaubleRenderContext`
Due to changes to how rendering works starting in 26.1, the `Avatar` entity, the current `Level` etc. can no longer be directly accessed during the rendering itself. Instead, one must now provide a `BaubleRenderContext` in the renderer that encapsulates all data necessary for the rendering of the bauble. If one needs additional data, they must create a custom data class extending the abstract `BaubleRenderContext`, then construct, populate and return it in the `IBaubleRenderer#prepareRenderState` method. This method provides the currently rendered `Avatar` entity (which can be either a `Player` or a `Mannequin`), the currently rendered bauble `ItemStack` and `BaubleType` slot and the current `Level`. This object is then passed back into the individual render methods and can be used.

Alternatively, if no additional data is required, one may simple return `BaubleRenderContext#create` which only requires the bauble `ItemStack` and `BaubleType` slot to construct a default implementation of `BaubleRenderContext`.