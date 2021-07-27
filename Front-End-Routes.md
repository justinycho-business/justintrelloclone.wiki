# User-facing routes

## `/`

* `GET /`
This is a splash page that displays an attractive gif of trello, as well as a navigation bar with login/signup, logout, "My Boards" buttons. 



## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`


## `user/:id/boards`

This page displays a list of all of the user's boards in our database, as well as a navigation bar with login/signup, logout, "My Account" buttons. From this page a user can access the individual `/board/:id` page.

* `GET /board/:id`

## `/board/:id`

This page displays an individual board with associated lists, as well as a navigation bar with login/signup, logout, "My Account" buttons. If time allows, there will be a graph displaying amount of cards for each list.

* `modal /lists/:id`

## `/lists/:id`

This modal window will allow a logged in user to view/edit/remove a list and its cards

* `GET /list/:id`

## `/card/:id`

This modal window will allow a logged-in user to view/edit/remove a card and its checklists

* `GET /checklist/:id`

## `/checklist/:id`

This modal window will allow a logged-in user to view/edit/remove a card and its checklists

