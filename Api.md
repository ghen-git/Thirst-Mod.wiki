Here we are, good luck looking through my code. Here is some helpful info on some of the methods you can use

### Adding thirst to an item via code
You can add hydration and "quenchness" to a drink or an item using the two methods `ThirstHelper.addDrink(Item item, int thirst, int quenched)` and  `ThirstHelper.addFood(Item item, int thirst, int quenched)`. I think the parameter names are self-explanatory, but remember to pass in an `Item` and not an `ItemStack`, as the first parameter.

The player will still be able to overwrite your changes by editing the config.

### The WaterPurity class
This class contains a lot of methods relative to purity.

```java 
addContainer(ContainerWithPurity container)
```
> During the `CommonSetup`, you can call this method to register a `ContainerWithPurity`, meaning an item that has an empty counterpart and can (but not necessarily) harvest water from a water block. 


```java 
ItemStack getFilledContainer(ItemStack container, boolean fromFilled)
```
> Given an `ItemStack`, if the item is a `ContainerWithPurity`, returns the filled equivalent of the water container given in input. The second parameter specifies if the container inputted is the empty or filled version.

```java 
boolean isWaterFilledContainer(ItemStack item)
```
> Returns if the item is a filled water container.

```java 
boolean isEmptyWaterContainer(ItemStack item)
```
> Returns if the item is an empty water container.

```java 
int getPurity(ItemStack item) & int getPurity(FluidStack fluid)
```
> Returns the purity level [0-3] of an `ItemStack` or a `FluidStack`

```java 
boolean hasPurity(ItemStack item) & boolean hasPurity(FluidStack fluid)
```
> Returns whether the item or fluid has a purity value in its tag.

```java 
ItemStack addPurity(ItemStack item, int purity) and FluidStack addPurity(FluidStack fluid, int purity)
```
> Sets the specified purity of the item or fluid by adding it to its tag.

```java 
String getPurityText(int purity)
```
> Returns the text string corresponding to the inputted purity (already translated in the language selected by the player).

```java 
int getPurityColor(int purity)
```
> Returns the decimal color value corresponding to the inputted purity.