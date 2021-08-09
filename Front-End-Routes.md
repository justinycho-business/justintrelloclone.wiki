# User-facing routes

## `/`

* `GET /`
This is a splash page that displays an attractive gif of trello, as well as a navigation bar with login/signup, logout, "Home/My Boards" buttons. 
When logged in, this page displays a list of all of the user's boards in our database, as well as a navigation bar with login/signup, logout, "Home/My Boards" buttons. From this page, a user can access their individual `/board/:id` pages.



## `/login`

### Log in page

This page displays a log in form

## `/signup`

This page displays a signup form.


## `/board/:id`

This page displays an individual board with associated lists with associated cards, as well as a navigation bar with login/signup, logout, "My Account" buttons. If time allows, there will be a graph displaying amount of cards for each list.

* `modal for board edit/delete`
* `modal for list edit/delete`

## `modal for card edit/delete`

This is where you will be able to interact with checklists and bullets (full CRUD) 



