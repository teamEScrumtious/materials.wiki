# Working model

### How about this?  
_Do we want to have a separate item for the shopping list, or just pull data from the RIs for each day?  I think we can probably just pull the data, since there'll only ever be one shopping list, right?_

This is updated for what I've implemented in the SQL.
~ Nathan Koster

Recipe(ID, name, prepInstructions, bookmarked, servings)  
Ingredient(ID, name, type)  
Note(ID, recipeID, content)  
RI -aka RecipeIngredient- (ID, recipeID, ingredientID, unit, quantity)  
Dish(ID, recipeID, servings, date)