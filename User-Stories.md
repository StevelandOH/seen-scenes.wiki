# User Stories

## User Authentication
* As an unauthorized user, I want to be able to login to the website via a form, so I can access my private information.

### Questions
* Will the user enter a username or an email address to login?
  * User will enter valid email or username and password
* What routes should we use for login?
  * User will log in via /login route
* Where should the user be redirected after login?
  * The user will be redirected to their dashboard after login
* What happens if the user doesn't exist yet?
  * The user will be told the account doesn't exist
  * The user will be asked if they want to create an account
  * If the user would like to create an account with that information it will redirect them to the /register route with their input 
     information pre filled in
* What happens if a user enters the wrong password?
  * The browser will display a 'wrong password' alert
* Should this story include a reset their password?
  * The user will be able to reset their password at their whim
* Should logging in use session-based or use token-based authentication?
  * For now we'll be using token-based auth
* Will the user enter a username and an email address to signup?
  * Yes the user will enter both a username and valid email to signup
* Will we confirm their password during signup?
  * The user will be asked to re-enter their password when signing up
* What routes should we use for signup?
  * The /register route will be used for signup
* Where should we be redirected after signup?
  * The user will be redirected to the films page and be prompted to start their collection
* What if the user with the username or email already exists?
  * The user will receive an alert that the respective field already exists
* What happens if the user enters the wrong password confirmation?
  * The user will receive an alert that the password fields don't match
* How will the demo user have access to the site?
  * The user will have access to the demo user on the login page
* How will the user logout?
  * The user will have a logout button on the navbar once they have logged in

## Films 
* As an unauthorized/authorized user I want to be able to view the catalog of movies so that I can browse the site's selection.

### Questions
* What happens when someone clicks on a movie?
  * The user will be redirected to the individual movie page (/movies/:id)

## Reviews
* As an unauthorized user I want to be able to see the reviews of an individual movie so that I can view the opinions of others.
* As an authorized user I want to not only see other reviews but also write a review so that I can leave my opinion alongside others.

### Questions
* How does a user leave a review?
  * The authorized user would have a textarea and submit button available on the individual movie page.

## Search
* As a user I want to be able to search the catalog of movies to find a specific movie of my choosing via the navbar.

## ThumbsUp / ThumbsDown
* As an authorized user I want to be able to thumbs up/down so that I can like/dislike a movie. 

## Dashboard Profile
* As an authorized user I want to have a page that displays my interests(watchlist, reel and likes)