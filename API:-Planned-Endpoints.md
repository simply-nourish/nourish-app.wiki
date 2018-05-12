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