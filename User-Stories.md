# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
      * I would like to be able to enter my email, username, and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, so that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form, so that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and obvious Demo User button on the  `/login` page to allow me to visit the site as a guest without signing up or logging in.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a `/` page, so that I can easily log out to keep my information secure.

## Boards
### Create Boards
* As a logged in user, I want to be able to create boards for myself
  * When I'm on the `/` page:
    * There is a button that I can click so I can add a new board.
      * This will create a new board and redirect me to "board/:id"

### Viewing My Boards
* As a logged-in user, I want to be able to view a list of all my boards at "/" home page
   * If I click on one of the boards in the list, it will redirect me to the selected board at "/board/:id" 

### Updating Boards
* As a logged-in user, I want to be able to edit my board's title by clicking an edit button.
  * When I'm on the `/board/:id` page:
    * I can click an edit button for my board

### Removing Boards
* As a logged in user, I want to be able to remove my boards by clicking a Delete button associated with the board

## Lists
* As a logged in user, I want to have full "create, read, update, and delete" (CRUD) functionality with my lists
  * When I'm on the `/board/:id` page:
    * I can create and name a new list
    * I can edit their title or remove the list with its cards (in a modal window)

## Cards
* As a logged in user, I want to have full CRUD for my cards
  * When I'm on the `board/:id` page:
    * I can view all the lists associated with the board and create a card for the list
    * I can edit and delete cards on the list (this will be a modal window)

## Checklists
* As a logged in user, I want to have full CRUD for my checklists
  * When I'm on the `/board:id` page:
    * I can view all the cards associated lists associated with the board and create a checklist inside of a card
    * I can edit and delete checklists in the card (this will be a modal window)

## Bullets
* As a logged in user, I want to have full CRUD for my bullets
  * When I'm on the `/board:id` page:
    * I can view all the checklists associated with cards associated with lists associated with the board and create a bullet.
    * I can edit and delete bullets in a checklist in a card (this will be a modal window)

## BONUS
* Dark mode
* Bar graph for # cards in each list
* Permit multiple users on a board