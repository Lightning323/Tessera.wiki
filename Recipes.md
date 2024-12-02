# Crafting Recipes
* We use a list of entries instead of HashMap. This is easier to decode and read in JSON format
* When we want to get a recipe from a grid of items, we iterate over the entire list, looking for matches
   * (If this turns out to be a performance issue, we can create a HashMap of String[] -> CraftingRecipe. This will have to be dynamically generated based on the content of the original ArrayList, and should be completely private)
* If we want to get the list of available recipes based on a output, we do the same thing but in reverse
* In the UI, Recipes with tags will cycle through possible outcomes over time
 
## Tags and wildcards for recipes
* A recipe input can include tags, The tag looks like this: `#tag`
* Any item with that matching tag is equal to it in the recipe
* With this strategy, we can mismatch items to produce a more convenient crafting system


