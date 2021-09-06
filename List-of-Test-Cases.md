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
|T10|testEditRecipe()|Edit a recipe in the coffee maker|The system doesn't edit recipes correctly, the name of the recipe change to empty|fail|
|T11|testEditNullRecipe()|Edit a empty recipe in the coffee maker|The system return Null when edit a empty recipe|pass|
|T12|testGetRecipes()|Get a list of recipes in the coffee maker|The system can connect all lists of recipes |pass|
|T13|testGetNullRecipes()|Get an empty list of recipes in the coffee maker|The system returns Null when getting an empty list|pass|
|T14|testCheckInventory()|Check ingredients in the coffee maker|The system returns the correct quantity of ingredients|pass|
|T15|testCheckInventoryAfterAdd()|Check ingredients in the coffee maker after add ingredients|The system returns the correct quantity of ingredients after ingredients get more quantity|pass|
|T16|testCheckInventoryAfterMakeCoffee()|Check ingredients in the coffee maker after making coffee|When brewing coffee, the ingredients should be reduced, but the coffee will return more |fail| 
|T17|testAddNegativeChocolate()|Check Chocolate in the coffee maker after add with negative number|It cants add and throw Exception|pass|
|T18|testAddNegativeCoffee()|Check Coffee in the coffee maker after adding with negative number|It cants add and throw Exception|pass|
|T19|testAddNegativeMilk()|Check Milk in the coffee maker after adding with negative number|It cants add and throw Exception|pass|
|T20|testAddStringChocolate()|Check Chocolate in the coffee maker after add with string |It cants add and throw Exception|pass|
|T21|testAddStringCoffee()|Check Chocolate in the coffee maker after adding with string |It cants add and throw Exception|pass|
|T22|testAddStringMilk()|Check Chocolate in the coffee maker after adding with string |It cants add and throw Exception|pass|
|T23|testAddStringSugar()|Check Chocolate in the coffee maker after adding with string |It cants add and throw Exception|pass|
|T24|testMakeNullCoffee()|Make coffee with null recipe|It cants make and give your money back without any change|pass|
|T25|testMakeCoffeeOutOfInventory()|Make coffee when coffee is out of stock|It cants make and give your money back without any change|pass|
|T26|testMakeChocolateOutOfInventory()|Make coffee when coffee is out of stock|It cants make and give your money back without any change|pass|
|T27|testMakeMilkOutOfInventory()|Make coffee when milk is out of stock|It cants make and give your money back without any change|pass|
|T28|testMakeSugarOutOfInventory()|Make coffee when sugar is out of stock|It cants make and give your money back without any change|pass|
