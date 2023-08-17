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