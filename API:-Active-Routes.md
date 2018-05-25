# API: Active Endpoints
  
## Recipes  
GET /users/:id/recipes  
GET /users/:user_id/recipes/:id  
GET /recipes --> gets all recipes   
POST /users/:id/recipes  
PUT /users/:user_id/recipes/:id  
DELETE /recipes/:id  

JSON-formatted responses to GET requests are as follows:
```
{    
  "id" : "(id)",  
  "title" : "(title)",       
  "summary" : "(summary)",     
  "instructions" : "(instructions)",     
  "ingredient_recipes" : [ 
              { "measure" : "(measure)", 
                "amount" : "(amount)", 
                "ingredient" : { "id" : "(id)", "name" : "(name") }  
              }, ... ],
  "dietary_restrictions" : [ { "id" : "(id)", "name" : "(name)" }, ... ]
  "user" : { "id" : "(id)", "name" : "(name)" }    
}
```  

POST requests should be formatted in JSON as follows: 
   
```
{    
  "recipe" : { 
    "title" : "(title)",       
    "summary" : "(summary)",     
    "instructions" : "(instructions)",     
    "ingredient_recipes_attributes" : [ 
                                          { 
                                            "measure_id" : "(measure_id)", 
                                            "amount" : "(amount)", 
                                            "ingredient_id": "(ingredient_id)" 
                                          }, ... 
                                       ],
    "dietary_restriction_recipes_attributes" : [ 
                                                   {"dietary_restriction_id" : "(id_1)"}, 
                                                   {"dietary_restriction_id" : "(id_2)"}, ... 
                                               ]
}
```  

PUT requests must also be nested under a "recipe" key, but do not require all fields to be present

## Users   

GET /users  
GET /users/:id  

## Auth (see [the devise_token_auth docs](https://maicolben.gitbooks.io/devise-token-auth/content/docs/usage/))

POST  /auth  (user account creation)  
DELETE /auth (user account deletion)  
PUT /auth (user account modify)  
  
POST auth/sign_in (user sign-in)  
DELETE auth/sign_out (user sign-out)  
  
Example account creation with JSON:  

```
(POST /auth)
{
  "nickname" : "(nickname)",  
  "first_name" : "(first_name)",       
  "last_name" : "(last_name)",  
  "default_servings" : "(default_servings)",  
  "image" : "(image)",  
  "email" : "(email)",
  "password" : "(password)",
  "password_confirmation" : "(password)",
  "confirm_success_url" : "(url)"    
}
```

Note that a successful account creation / sign-in will return the following fields in the response header:
```
access-token
client
uid
```

You'll need to save these and include them in subsequent requests to remain authenticated.

## Ingredients and Ingredient-Categories

GET /ingredients  <-- get all ingredients
  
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