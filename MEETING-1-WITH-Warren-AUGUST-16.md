## Message system options
* sendgrid -api: will have code snippet or library (this is more complex than 2nd option)
* HTML -mail2 (simplest) 

* if group wants to, we can make an in-app messaging system but otherwise, refer to the options above 

## General Notes 
* building MVP (think demo) 
* the core idea of app is that users can make their items, favourite, buy and sell 
* Will use R as a login but not as proper read in demo. 
* Have 1 person logged in on one window as buyer an one logged in as seller during demo
* 

## Routes
* can remove almost all user routes
* choose one for favourite: req body or req param

## Questions
* Can use PUT over Patch 
* use boolean instead of ENUM in items table
* Can leave password column in user table but will not use in demo 

#### Naming Conventions
* make sure we decide as a team what we are naming everything and that it all matches 

#### Database choices
* need to update database to support image carousel
* if that is chosen, need to implement jquery to make it spin
* otherwise update wireframe

#### wireframe update choices 
* can make CSS to make mail2 link look like a button to feel more natural and remove contact seller page
