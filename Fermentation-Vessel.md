Fermentation Vessels are workstation blocks crafted from Ceramic Clay and are used to ferment ingredients into new resources.

<img src="https://github.com/Heccology/Bountiful-Cuisine-Wiki-Assets/blob/main/images/fermentation_vessel.gif" width="200" height="200">

To ferment an item, a Fermentation Vessel should be filled with water using a Water Bottle, along with the item. Fermenting can take approximately 5 minutes, with a sound effect alerting the process has completed. When a Fermentation Vessel has finished fermenting, it will become slightly stained.

Some recipes require a container to fill the result with, either a Glass Bottle or Jar. A message will appear if a player is not using the correct container. 

## Recipes
Spider Eye = Fermented Spider Eye

Orange or Lemon = Citrus Essence

Apple = Apple Cider Jar

Plum = Plum Cider Jar

Hoary Apple = Hoary Cider Jar

Elderberries = Elderberry Wine Bottle

Lapisberries = Lapisberry Wine Bottle

Honey Bottle = Mead Bottle

## Technical Notes

Custom fermentation recipes can be registered using `addRecipe` method the FermentationRecipes class.

Recipes can also use a custom container item using the fourth parameter (can be null if none is needed). A unique warning message will be used for different items, which can be translated using the key `warning.bountifulcuisine.fermentation_vessel.[COLLECTOR ITEM ID]`

Also, if an input item for a fermentation recipe should have a remaining item (for example, Glass Bottles from a Honey Bottle), the second parameter can be used to do so (can be null if not needed).

An example of how fermentation recipes can be registered can be found [here](https://github.com/Heccology/Bountiful-Fares/blob/main/src/main/java/net/hecco/bountifulfares/util/ModRegistries.java).