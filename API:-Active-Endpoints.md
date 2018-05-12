# API: Active Endpoints
  
## Recipes  
GET /users/:id/recipes  
GET /users/:user_id/recipes/:id  
GET /recipes --> gets all recipes   
POST /users/:id/recipes  
PUT /users/:user_id/recipes/:id  
DELETE /recipes/:id  

JSON format for GET and POST requests is as follows:
`{    
    recipe {   
      "title": (name),     
      "summary":(summary),   
      "instructions": (summary),   
      "ingredient_recipes_attributes": [ { "id": (id), "name":(name), "measure":(measure) }, ... ]   
    }  
}`  
   
## Users   

GET /users  
GET /users/:id  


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