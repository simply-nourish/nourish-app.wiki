# Database Schema
Updated 4/28/18  
fk = foreign key  
pk = primary key  

## Primary Tables

### Users
- id (pk)
- first_name (string)
- last_name (string)
- email (string)
- password_digest (string)
- default_servings (int)

### Recipes
- id (pk)
- creator_id (fk reference to Users)
- summary (string)
- description (string)
- steps (string)

### Ingredients
- id (pk)
- name (string)
- ingredient_category_id (fk reference to IngredientCategories)

### IngredientCategories (e.g., grocery store aisle: "Dairy", "Produce")
- id (pk)
- name (string)

### DietaryRestrictions
- id (pk)
- name (string)

### Meals
- id (pk)
- type (enumerated: breakfast, lunch, dinner, snack)
- recipe_id (fk reference to Recipes)
- servings (int)

### MealPlans
- id (pk)
- user_id (fk reference to Users)
- name (string)

### ShoppingLists
- id (pk)
- user_id (fk reference to Users)
- name (string)

### Measures
- id (pk)
- name (string)

## Join Tables 
\* = alphabetized per Rails convention

### UserFavorites
- user_id (fk reference to Users)
- recipe_id (fk reference to Recipes)

### Restriction_User (User dietary restrictions)*
- user_id (fk reference to Users)
- restriction_id (fk reference to Restrictions)

### MealPlan_Meal
- meal_id (fk reference to Meals)
- mealplan_id (fk reference to MealPlans)

### Ingredient_ShoppingList (Shopping list ingredients)*
- list_id (fk reference to ShoppingLists)
- ingredient_id (fk reference to Ingredients)
- amount (float?)
- measure_id (fk reference to Measures)

### Ingredient_Recipe (Recipe ingredients)*
- ingredient_id (fk reference to Ingredients)
- recipe_id (fk reference to Recipes)
- measure_id (fk reference to Measures)
- amount (float?)

### Recipe_Restriction (Recipe dietary restrictions)*
- recipe_id (fk reference to Recipes)
- restriction_id (fk reference to DietaryRestrictions)
