### Working model, NOT COMPLETE

Recipe(ID, name, prepInstructions, notes, bookmarked)

Ingredient(ID, name)

RI (ID, recipeID, ingredientID, unit, quantity)

  

### How about this?  

Recipe(ID, name, prepInstructions, bookmarked)  

Note(RecipeID, content)  

Ingredient(ID, name)  

RI (ID, recipeID, ingredientID, unit, quantity)  

Day(ID, weekDay, date)  

Meal(DayID, RecipeID)