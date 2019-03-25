### Pending

Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### Users
* GET /api/users - returns the user information 
* POST /api/users - sign up
### Session
* POST /api/session - log in
* DELETE /api/session - log out
### Groups
* GET /api/groups - list all groups based on search information
* GET /api/groups/:id - shows a specific group
* POST /api/groups - creates a group
* PATCH /api/groups/:id - edits a group
* DELETE /api/groups/:id - deletes a group
### Events
* GET /api/events - list all events based on search information
* GET /api/events/:id - shows a specific event
* POST /api/events - creates an event
* PATCH /api/events/:id - edits an event
* DELETE /api/events/:id - deletes an event