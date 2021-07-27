This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User
A user can sign up for the website.

* POST /api/user/:id

## Boards
A logged-in user may have full CRUD features for their boards without causing a refresh/redirect.

* DELETE /api/board/:id
* PUT /api/board/:id
* POST /api/board/:id
* GET /api/board/:id will load lists associated with the board

## list
A logged-in user may have full CRUD features for their lists without causing a refresh/redirect.

* DELETE /api/list/:id
* PUT /api/list/:id
* POST /api/list/:id
* GET /api/list/:id will load cards associated with the list

## card
A logged-in user may have full CRUD features for their card without causing a refresh/redirect.

* DELETE /api/card/:id
* PUT /api/card/:id
* POST /api/card/:id
* GET /api/card/:id will checklists associated with the card

## checklist
A logged-in user may have full CRUD features for their checklists without causing a refresh/redirect.

* DELETE /api/checklist/:id
* PUT /api/checklist/:id
* POST /api/checklist/:id
* GET /api/checklist/:id will load bullets associated with the checklist

## bullet
A logged-in user may have full CRUD features for their bullet without causing a refresh/redirect.

* DELETE /api/bullet/:id
* PUT /api/bullet/:id
* POST /api/bullet/:id
* GET /api/bullet/:id will load bullet text associated with the bullet