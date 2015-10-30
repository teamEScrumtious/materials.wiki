# Working model

### How about this?  
_Do we want to have a separate item for the shopping list, or just pull data from the RIs for each day?  I think we can probably just pull the data, since there'll only ever be one shopping list, right?_  

Recipe(ID, name, prepInstructions, bookmarked, servings)  
Note(RecipeID, content)  
Ingredient(ID, name, type)  
RecipeIngredient (ID, recipeID, ingredientID, unit, quantity)  
Day(ID, weekDay, date)  
Meal(ID, DayID, title)  
MealRecipe(MealID, RecipeID, servings)  
