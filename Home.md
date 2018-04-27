# Working Notes:
- Ingredients can only be accessed in bulk via their category. In terms of the API, this means that a client cannot not directly issues a request for all ingredients. This is likely reflective of how the app will be used, but we can discuss alternatives if this is not acceptable.
- We need to devise a way to express the relationship between 'recipes' and 'ingredients' in the API.
  - Current thought: build a /ingredient_recipes join table, with:
    - recipe_id (fk reference to recipes)
    - ingredient_id (fk reference to ingredients)
    - amount (float)
    - unit_of_measure (fk reference to a unit_of_measure table?)
  - API endpoints would then be: /ingredient_recipes/...


# API: Active Endpoints

## Ingredients and Ingredient-Categories

GET    /ingredient_categories/:ingredient_category_id/ingredients  
POST   /ingredient_categories/:ingredient_category_id/ingredients  
  
GET    /ingredient_categories  
POST   /ingredient_categories 
   
GET    /ingredient_categories/:id  
PUT    /ingredient_categories/:id  
DELETE /ingredient_categories/:id  
                      
GET    /ingredients/:id  
PUT    /ingredients/:id  
DELETE /ingredients/:id  
  
## Dietary Restrictions     
                   
GET    /dietary_restrictions                           
POST   /dietary_restrictions                          
GET    /dietary_restrictions/:id                          
PUT    /dietary_restrictions/:id                           
DELETE /dietary_restrictions/:id                       