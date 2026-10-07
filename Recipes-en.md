[English](Recipes-en) | [简体中文](Recipes)

# Recipes

## Choose an integration approach

Use Minecraft's recipe system and client display data for standard crafting, smelting, smoking, stonecutting, and similar recipes. JIV already provides those categories; do not duplicate their registration.

For custom machines or independent display data, define an `IRecipeType<T>` and `IRecipeCategory<T>`. For unusual recipes that still belong to crafting, smithing, or brewing, consider a [vanilla category extension](Advanced-en).

## Recipe type and data

```java
public record DemoRecipe(Identifier id, ItemStack input, ItemStack output) {
    public static final IRecipeType<DemoRecipe> TYPE =
        IRecipeType.create("examplemod", "demo_processing", DemoRecipe.class);
}
```

`IRecipeType<T>` identifies a JIV category; it differs from Minecraft's `RecipeType<T>`. Give it a unique UID and keep `T` consistent across the category and registered data. Share one constant across recipe, category, station, and transfer registration.

`IRecipeType.create(vanillaRecipeType)` creates an `IRecipeHolderType<R>` for an existing Minecraft type. Its data is `RecipeHolder<R>`. Creating the type alone does not register a category or collect recipes.

Minecraft's current client displays use `SlotDisplay` and a resolution context. Determine whether your data comes from those displays or your own server synchronization; do not assume every server recipe object is available on the client. Fixed demonstration data only illustrates registration.

## Categories and slots

`AbstractRecipeCategory<T>` sets the type, title, icon, width, and height in its constructor. Implement `setRecipe` to declare the layout:

```java
@Override
public void setRecipe(IRecipeLayoutBuilder builder, DemoRecipe recipe,
                      IFocusGroup focuses) {
    builder.addInputSlot(8, 10).setStandardSlotBackground().add(recipe.input());
    builder.addOutputSlot(76, 10).setStandardSlotBackground().add(recipe.output());
}
```

Coordinates are relative to the recipe layout. Include ingredient backgrounds and extra controls in its dimensions. `setRecipe` also builds lookup data: drawing an item only in `draw` does not make it searchable.

| `RecipeIngredientRole` | Meaning |
| --- | --- |
| `INPUT` | Consumed input; used in usage lookups |
| `OUTPUT` | Result; used in recipe lookups |
| `CRAFTING_STATION` | Required but not consumed |
| `RENDER_ONLY` | Displayed but excluded from recipe lookup indexing |

Slots accept `ItemStack`, `ItemLike`, `Ingredient`, `SlotDisplay`, or a custom `(ingredientType, ingredient)` through `.add(...)`. `.addItemStacks(list)` provides rotating alternatives. Two simultaneously consumed items require two input slots, rather than two alternatives in one slot.

Prefer `.add(display)` for a `SlotDisplay`: JIV resolves it with the slot context and preserves interpreter semantics. For manual resolution, use `builder.getContextMap()`.

## Register categories, recipes, and stations

These calls belong to different callbacks and use different registration types:

```java
// registerCategories
registration.addRecipeCategories(
    new DemoCategory(registration.getJivHelpers().getGuiHelper()));

// registerRecipes; recipes is List<DemoRecipe>
registration.addRecipes(DemoRecipe.TYPE, recipes);

// registerRecipeCatalysts
registration.addCraftingStation(DemoRecipe.TYPE, Items.FURNACE);
```

The crafting-station method takes the **recipe type first**. Replace the furnace with your machine's block item. Station registration provides an entry point; it does not change machine logic or register transfer support.

## IDs, bookmarks, and codecs

Provide a stable ID for custom recipe data:

```java
@Override
public Identifier getIdentifier(DemoRecipe recipe) {
    return recipe.id();
}
```

The ID supports recipe information and bookmark restoration. Do not generate a random ID on each load. `RecipeHolder` uses its own ID by default; other data defaults to `null`. The default codec can find recipes by ID, but large or complex categories can provide a dedicated codec to avoid slow lookup.

## Linked alternatives

For alternatives such as `[oak planks, spruce planks]` producing `[oak stairs, spruce stairs]`, link the slots:

```java
builder.createFocusLink(inputSlot, outputSlot);
```

Linked slots must contain the same number of alternatives in corresponding order. `onDisplayedIngredientsUpdate` can calculate complex display overrides, but those overrides do not become lookup entries. Declare searchable inputs and outputs in `setRecipe`; use `addInvisibleIngredients(role)` for indexed values that should not be drawn.

## Extras and tooltips

`createRecipeExtras` creates per-layout text, scrolling regions, and controls. `draw` handles additional rendering using `GuiGraphicsExtractor`. A category is shared across recipes; keep recipe-specific mutable UI state in per-layout objects.

Use `addRichTooltipCallback` for slot tooltips and category `getTooltip` for other regions. To add a simple description in `registerRecipes`:

```java
registration.addIngredientInfo(Items.STONE,
    Component.translatable("examplemod.jiv.info.stone"));
```

Source: [IRecipeCategory](https://github.com/EakerZT/JustItemsViewer/blob/main/src/main/java/eakerzt/jiv/api/recipe/category/IRecipeCategory.java), [IRecipeLayoutBuilder](https://github.com/EakerZT/JustItemsViewer/blob/main/src/main/java/eakerzt/jiv/api/gui/builder/IRecipeLayoutBuilder.java), [IRecipeRegistration](https://github.com/EakerZT/JustItemsViewer/blob/main/src/main/java/eakerzt/jiv/api/registration/IRecipeRegistration.java).

## Per-page limits and screen extensions (unreleased)

Override `getMaxRecipesPerPage()` to cap visible recipes, for example `return 1` for a 3D preview. Values below one become one; the default is unlimited. Register `IRecipeScreenExtension` with `IRecipeExtrasBuilder.addScreenExtension()` inside `createRecipeExtras`. See [Recipe-screen extensions](Recipe-Screen-Extensions-en) for title, coordinate, input capture and native panel contracts. Changing category dimensions invalidates cached layouts at the next layout update. These additions require the updated source build, not the published alpha-1 artifact.

## In-slot fluid amount labels (source API, unreleased)

`IRecipeSlotBuilder.setShowFluidAmount(boolean)` enables or disables a fluid amount label at the slot's bottom-right. It is off by default, independent of fluid fill settings and tooltip capacity. No custom renderer or amount overlay is required.

```java
builder.addInputSlot(20, 40)
    .add(Fluids.WATER, 10000)
    .setFluidRenderer(16000, true, 16, 32)
    .setShowFluidAmount(true);
```

This displays `10K`, fills the tank at 10,000 / 16,000, and retains amount/capacity tooltips. The option also works with the default 16-by-16 fluid renderer. Pass `false` to disable it again; configuration order does not matter.

- Reads the currently displayed fluid, following candidate cycling and display overrides.
- Uses NeoForge mB without a unit suffix. Values below 10,000 remain exact; larger values use truncated integer `K/M/G/T/P/E` abbreviations. Tooltips retain precise amounts.
- White shadowed text aligns bottom-right and scales down to fit the slot dimensions.
- Empty slots, non-fluids and non-positive amounts draw no label. Item stack counts are unchanged.
- Does not replace a custom overlay. Draw order: ingredient, custom overlay, fluid amount, candidate badge, hover foreground.
- This is a presentation option; ingredient indexing, consumption and server quantities are unchanged.

The published Maven Central `0.0.1-alpha-1` artifact does not include this method. Compile and run with a source build containing it.
