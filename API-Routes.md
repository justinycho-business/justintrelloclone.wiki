This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User
A user can login and sign up to the website.

* GET /api/users/:id
* GET /api/auth
* POST /api/auth/login
* GET /api/auth/logout
* POST /api/auth/signup

## Boards
A logged-in user may have full CRUD features for their boards without causing a refresh/redirect.

* DELETE /api/board/delete-board/:boardid
* PUT /api/board/changename-board/:boardid
* PUT /api/board/change-list-order/:boardid
* POST /api/board/create-board/:boardid
* GET /api/board/user/:userid  -- will load boards associated with the user
* GET /api/board/:boardid -- will get the board and lists associated

## Lists
A logged-in user may have full CRUD features for their lists without causing a refresh/redirect. This is mainly done in the api/board because lists are displayed in boards 

* DELETE /api/board/delete-list/<int:listid>
* PUT /api/board/changename-list/<int:listid>
* PUT /api/list//change-card-order/<int:listid> -- if card is switched in same list
* PUT /api/list/change-card-order-both -- when drag and drop into a different list, 2 lists need to be reordered
* POST /api/board/create-list/<int:boardid>
* GET /api/list/:id will load cards associated with the list

## Cards
A logged-in user may have full CRUD features for their card without causing a refresh/redirect.

* DELETE /api/list/delete-card/<int:cardid>
* PUT /api/list/change-name-card/<int:cardid>
* POST /api/list/create-card/<int:listid>
* GET /api/card/:id will grab checklists associated with the card

## checklist
A logged-in user may have full CRUD features for their checklists without causing a refresh/redirect.

* DELETE /api/card/delete-checklist/<int:checklistid>
* PUT /api/card/change-name-checklist/<int:checklistid>
* POST /api/card/create-checklist/<int:cardid>
* GET /api/checklist/:id will load bullets associated with the checklist

## bullet
A logged-in user may have full CRUD features for their bullet without causing a refresh/redirect.

* DELETE /api/checklist/delete-bullet/<int:bulletid>
* PUT /api/checklist/change-content-bullet/<int:bulletid>
* PUT /api/checklist/change-completed-bullet/<int:bulletid> -- for progress bar purposes
* POST /api/checklist/create-bullet/<int:checklistid>