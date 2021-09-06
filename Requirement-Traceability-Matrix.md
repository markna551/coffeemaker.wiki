|Requirement ID| Requirements |Tested Case ID|Status|
|-- |------|------------|------|
| 1 |Add a Recipe|T06, T07|T06 fail, T07 pass|
| 2 |Delete a Recipe|T08, T09|T08 fail, T09 pass|
| 3 |Edit a Recipe|T10, T11|T10 fail, T11 pass|
| 4 |Add Inventory|T01, T02, T03|T01 pass, T02 pass, T03 fail|
| 5 |Check Inventory|T14, T15, T16, T17, T18, T19, T20, T21, T22, T23, T24|T14 pass, T15 pass, T17 pass, T18 pass, T19 pass, T20 pass, T21 pass, T22 pass, T23 pass|
| 6 |Purchased Beverage|T16, T24, T25, T26, T27, T28|T16 fail, T24 pass, T25 pass, T26 pass, T27 pass, T28 pass|

# Description
###  1. Add a Recipe 
Only three recipes may be added to the CoffeeMaker. A recipe consists of a name, price,
units of coffee, units of milk, units of sugar, and units of chocolate. Each recipe name must
be unique in the recipe list. Price must be handled as an integer.

### 2. Delete a Recipe
A recipe may be deleted from the CoffeeMaker if it exists in the list of recipes in the
CoffeeMaker. The recipes are listed by their name. Upon completion, a status message is
printed and the Coffee Maker is returned to the waiting state.

### 3. Edit a Recipe
If it exists in the list of recipes in the
CoffeeMaker. The recipes are listed by their name. After selecting a recipe to edit, the user
will then enter the new recipe information. A recipe name may not be changed. Upon
completion, a status message is printed and the Coffee Maker is returned to the waiting
state.

### 4. Add Inventory
Inventory is added to the current inventory in the CoffeeMaker. The types of inventory 
in the CoffeeMaker are coffee, milk, sugar, and chocolate. The inventory is measured in integer units. Inventory
may only be removed from the CoffeeMaker by purchasing a beverage. Upon completion, a
status message is printed and the CoffeeMaker is returned to the waiting state.

### 5. Check Inventory
The units of each item in the inventory are displayed. 
Upon completion, the Coffee Maker is returned to the waiting state.

### 6. Purchased Beverage
The money must be an
integer. If the beverage is in the RecipeBook and the user paid enough money the
beverage will be dispensed and any change will be returned. The user will not be able to
purchase a beverage if they do not deposit enough money into the CoffeeMaker. A user's
money will be returned if there is not enough inventory to make the beverage. Upon
completion, the Coffee Maker displays a message about the purchase status and is
returned to the main menu.
