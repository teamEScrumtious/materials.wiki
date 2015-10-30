### Working model, NOT COMPLETE

Recipe(ID, name, prepInstructions, notes, bookmarked)

Ingredient(ID, name)

RI (ID, recipeID, ingredientID, unit, quantity)

  

### How about this?  
_Do we want to have a separate item for the shopping list, or just pull data from the RIs for each day?  I think that if we don't want to have to reconstruct it each time the user wants to view it, we should probably create a shopping list relation..._  

Recipe(ID, name, prepInstructions, bookmarked)  
Note(RecipeID, content)  
Ingredient(ID, name)  
RI (ID, recipeID, ingredientID, unit, quantity)  
Day(ID, weekDay, date)  
Meal(DayID, RecipeID)  
