### Recipes 

\* Need to determine how auth is factored into these endpoints *  
\* Specifically, how to expose 'public' recipes, but prevent access to 'private' recipes *    
  
GET /recipes   
  
GET /recipes/:id  
PUT /recipes/:id  
DELETE /recipes/:id  
  
GET /recipes/:id returns:  
{  
    "name": (name),  
    "creator": [ {"id:" (id), "name":(first_name), "last_name": (last_name) ],  
    "summary": (summary),  
    "description": (description),  
    "steps": (steps),  
    "ingredients": [ { "id": (id), "name":(name), "measure":(measure) }, ... ],  
    "dietary_restrictions": [ { "id": (id), "name":(name) }, ... ]  
}

If the user is permitted to access that recipe. If not, should return Unauthorized.

### Users  
  
\* Need to determine how auth is factored into these endpoints *    

GET /users  
GET /users/:id  
POST /users  
PUT /users/:id  
DELETE /users/:id  

GET /users/:id returns:  
{  
"first_name": (first_name),  
"last_name": (last_name),  
"email": (email),   
"default_servings": (default_servings),  
"dietary_restrictions": [ { "id": (id), "name":(name) }, ... ]  
}  
  
GET /users/:id/recipes  
POST /users/:id/recipes  
  
GET /users/:id/recipes returns:  
{  
    { "name": (name), "summary": (summary), ... },   
    { "name": (name), "summary": (summary), ... },  
    ...  
}