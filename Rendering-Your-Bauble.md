Having an item in a bauble slot is nice and all, but wouldn't it be so much fun to be able to actually _see_ it on your body? For that purpose, Baubles 2 provides a simple renderer interface with ``IBaubleRenderer`` that provides pre-transformed render methods for all body parts of the player without the need to consider rotation and poses.

**Tip:** When launching the game through the modding environment, a "Toggle Baubles Debug Renderer`` keybind is available. This maps to `Shift + B` by default, and will toggle the rendering of an overlay on the (now semi-transparent) player model, marking the pose origins for the different model parts. This mapping can also be remapped under the "Miscellaneous" keybind category.

## Registration
Before a renderer is considered by Baubles 2, it needs to be registered by the implementing mod. As with all rendering-related things in Minecraft, this has to be done on the client. It is recommended to do this at a very early stage, such as the `FMLClientSetupEvent`. Other than that, one must only provide the ResourceLocation of the item, as well as an instance of the renderer.

Here is a simple example:
```java
@EventBusSubscriber(modid = "baubles", bus = EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)
public class Example {
    private static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath("baubles", "ring");

    @SubscribeEvent
    public static void onClientInit(final FMLClientSetupEvent event) {
        Baubles.API.registerRenderer(ID, new ExampleBaubleRenderer()));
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
* The `renderArm` method also provides a `isThinModel` flag for whether the player uses the Steve or Alex model.
* The `renderArm` and `renderLeg` method provide a `HumanoidArm` and `HumanoidLeg` enum respectively, indicating whether it is the right of left limb.
* All render methods provide a `BaubleType` and `ItemStack` for each specific stack present within the players bauble inventory. Those can be used to render a bauble differently based on item components and in what slot it is present.