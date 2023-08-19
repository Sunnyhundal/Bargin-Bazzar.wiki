## Update: 8/17

| Route name | URL                  | HTTP verb | Description                                 |
|------------|----------------------|-----------|---------------------------------------------|
| Read       | /users/:userId       | GET       | Display a user profile                      |
|            |                      |           |                                             |
| Read       | /items               | GET       | Display a list of all items                 |
| Create     | /items/new           | POST      | Add new item to database, then redirect     |
| READ       | /items/new           | GET       | Display add new item page                   |
| Read       | /items/:itemId/edit  | GET       | Display a edit item page                    |
| Update     | /items/:itemId       | PUT       | Update a particular item, then redirect     |
| Destroy    | /items/:itemId       | DELETE    | Delete a particular item, then redirect     |
|            |                      |           |                                             |
| Read       | /favorites           | GET       | Display a list of favorites                 |
| Create     | /favorites/:id       | POST      | Add an item to favorites, then redirect     |
| Destroy    | /favorites/:id       | DELETE    | Delete an item from favorites, then redirect|

### Questions
* Do we need register form page?
* favorites -- instead of create and edit, create and delete would be ok? 


## Meeting 2

### Users
* B -- GET   /users
* R -- GET   /users/:id
* E -- POST  /users/:id/ or /users/:id/edit
* A -- POST  /users/
* D -- POST  /users/:id/delete

### Items
* B -- GET   /items
* R -- GET   /items/:id
* E -- POST  /items/:id/ or /items/:id/edit
* E -- GET   /items/:id/edit
* A -- POST  /items/
* D -- POST  /items/:id/delete

### Favorites
* B -- GET    /favourites
* A -- POST   /favourites/:id or input, req.body or req.param
* D -- DELETE /favourites/:id/delete