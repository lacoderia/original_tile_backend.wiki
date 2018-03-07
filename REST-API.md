#General
##Response  
The response for all services follows the JSON API standard with the following structure:  
- {"resource":{"attribute":"value"}} OR
- {"resources":[{"attribute":"value"},{"attribute":"value"}]} OR
- {"errors":[{"id":"identifier","title":"description"}]}

Examples:  

`{"user":{"id":1, "first_name":"Arnulfo", "last_name":"Quimare", "email":"usuario_prueba@email.com", "classes_left":2,"last_class_purchased":"2016-03-09T21:33:54.386Z","picture":"url","uid":"XID3423423"}}`

`{"errors":[{"id":"not_found","title":"Not found record not found"}]}`

#Services  
## Authentication  
### Login  
POST /users/sign_in  
Logins a user  
**Parameters:**
- user = a user object
    - email (string)
    - password (string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active}   
- headers: {access-token, uid, client, expiry, token-type}   

### Logout  
GET /logout  
Logs out a user  

### Session  
GET /session   
Obtains the logged user's session, if there's any  

**Parameters(obtained by sign up or sign in):**  
- headers: {access-token, uid, client, expiry, token-type}   

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits}  

### Password recovery  
POST /users/password   
Sends the request for password recovery  
**Parameters:**  
- utf8 = with value "V" (string)
- user = a user object
    - email (string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, active}     
- token

### Password change  

The reset password e-mail will include the link: to http://n-bici.com?reset_password_token=[TOKEN]. The form should be submitted following these parameters:   

PUT /auth/password   
Changes the password  
**Parameters:**  
- utf8 = with value "V" (string)
- user = a user object
    - reset_password_token (string)
    - password (string)
    - password_confirmation (string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, active}   

###Register
POST /users/sign_up   
Registers a new user. NOTE: It does not log in a user automatically, the user needs to be activated by the admin.  
**Parameters:**
- internal = a boolean outside the user object, to know if it comes from an internal or external source
- user = a user object
    - first_name (required, string)
    - last_name (required, string)
    - email (required, string)
    - country (required, string)
    - city (required, string)
    - state (required, string)
    - reference (string)
    - password (required, string)
    - password_confirmation (required, string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, active}   
- headers: {access-token, uid, client, expiry, token-type}   

##Tile Types  

###Get Tile Types
Get /tile_types   
Gets the tile types available   
**Parameters:**
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- tile_types: [{key (string), value(string), centimeters(float), inches(float), shape(string)}]   

##Tiles  

###Get Tiles by Tile Type
Get /tiles/by_tile_type   
Gets the tiles available by tile type.    
**Parameters:**
- tile_type: string    
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- tiles: [{id, image, tile_type, active}]   

##Colors

###Get available Colors  
Get /colors   
Gets the available colors
**Parameters:**
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- colors: [{id, name, hex_value, active}]   

##Projects

###By logged in user
Get /projects/by_user   
Gets the saved projects by user.   
**Parameters:**
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- projects: [{id, url, name, filename}]   

###Save
Post /projects/save   
Save a new projects for the user.   
**Parameters:**
- headers: {access-token, uid, client, expiry, token-type}
- name: the project's name  
- url: the filename or url in which it is stored  

**Result data structure:**  
- project: {id, url, name, filename}   

###Delete
Delete /projects/[project_id]   
Delete a project for the user and returns the projects left.   
**Parameters:**
- headers: {access-token, uid, client, expiry, token-type}
- project_id: path parameter, project_id (integer)

**Result data structure:**  
- projects: [{id, url, name, filename}]   
