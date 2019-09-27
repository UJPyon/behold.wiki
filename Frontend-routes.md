## Frontend Routes

The components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /home
  * HomeComponent 
    * ProjectIndex 
    * SearchForm
* /search
    * SearchForm
* /user/:id
  * UserShow
    * ProjectIndex
      * ProjectIndexItem
* /projects/:id
  * ArtworkIndex
    * ArtworkItem
  * CommentsIndex
    * CommentItem
  * Appreciations

