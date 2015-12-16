![database schema](https://github.com/teamEScrumtious/materials/blob/master/Database_Schema_(1).png?raw=true)

-------------------------------------------------------------------------

Recipe(ID, name, prepInstructions, bookmarked, servings)  
Ingredient(ID, name, type)  
Note(ID, recipeID, content)  
RI -aka RecipeIngredient- (ID, recipeID, ingredientID, unit, quantity)  
Dish(ID, recipeID, servings, date)