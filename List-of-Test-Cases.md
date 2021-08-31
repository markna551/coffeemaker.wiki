|ID| Name | Description |Result|Status|
|--|------|------------|-------|------|
|T01|testAddInventory()|Add ingredients to the coffee maker |ingredients get more quantity|pass|
|T02|testAddInventoryException()|Add inventory with malformed quantities|throw an exception|pass|
|T03|testAddInventoryAllPositive()|Add ingredients to the coffee maker with all positive numbers |Cannot add because get an error with sugar can't add with positive integer|fail|
|T04|testMakeCoffee()|Make coffee and the change |Can make a coffee and get correct change|pass|
|T05|testMakeCoffeeWithLackMoney()|Paying less than the value of coffee |Not make and coffee and get money back|pass|
|T06|testAddRecipe()|Add a new recipe to the coffee maker|The system can add recipe more than 3 recipes that shouldn't be|fail|
|T07|testAddSameRecipe()|Add a new recipe that name already exists in coffee maker|The system will not add a recipe that name already exists |pass|
|T08|testDeleteRecipe()|Delete a recipe in the coffee maker|The system doesn't delete recipes correctly, it still has data in that recipe|fail|
|T09|testDeleteNullRecipe()|Delete a empty recipe in the coffee maker|The system return Null when delete a empty recipe|pass|
|T010|testEditRecipe()|Edit a recipe in the coffee maker|The system doesn't edit recipes correctly, the name of the recipe change to empty|fail|
|T011|testEditNullRecipe()|Edit a empty recipe in the coffee maker|The system return Null when edit a empty recipe|pass|
|T012|testGetRecipes()|Get a list of recipes in the coffee maker|The system can connect all lists of recipes |pass|
|T013|testGetNullRecipes()|Get an empty list of recipes in the coffee maker|The system returns Null when getting an empty list|pass|
|T014|testCheckInventory()|Check ingredients in the coffee maker|The system returns the correct quantity of ingredients|pass|
|T015|testCheckInventoryAfterAdd()|Check ingredients in the coffee maker after add ingredients|The system returns the correct quantity of ingredients after ingredients get more quantity|pass|
|T016|testCheckInventoryAfterMakeCoffee()|Check ingredients in the coffee maker after making coffee|When brewing coffee, the ingredients should be reduced, but the coffee will return more |fail| 
