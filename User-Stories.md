# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my firstname, lastname, email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the`/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying posts.
      * So that I can easily log out to keep my information secure.

## Product

### Create Product

* As a logged in user, I want to be able to post a new product.
  * When I'm on the create product modal:
    * I can write and submit a new product.
      * So that I can sell my product to other madridistas.

### Viewing Products

* As a logged in _or_ logged out user, I want to be able to view a selection of products.
  * When I'm on the `/products` page:
    * I can view recently posted products.
      * So that I can read and buy kits.

* As a logged in _or_ logged out user, I want to be able to view a specific product and its associated Reviews.
  * When I'm on the `/product/:id` page:
    * I can view the content of the product, as well as the associated Reviews.
      * So that I can read and interact with other products, and add my own thoughts and memes in the reviews if I have purchased the jersey before.

### Updating products

* As a logged in user, I want to be able to edit my products by clicking an Edit button associated with the product anywhere that product appears.
  * When I'm on the `/product`, `/product/:id` pages:
    * I can click "Edit" to make permanent changes to a product I have posted.
      * So that I can fix any errors I make in my products.

### Deleting Products

* As a logged in user, I want to be able to delete my products by clicking a Delete button associated with the product anywhere that product appears.
  * When I'm on the `/product`, `/product/:id`, pages:
    * I can click "Delete" to permanently delete a product I have posted.
      * So that when I realize I shouldn't have publicly posted something I want to keep, I can easily remove it.

## Review 

### Create Review

* As a logged in user, I want to be able to post new Reviews on somebody else's product.
  * When I'm on the `/product/:id` page:
    * I can write and submit a new Review.
      * So that I can share my thoughts with other people.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a specific Reviews.
  * When I'm on the `/product/:id` page:
    * I can view the content of the product, as well as the associated Reviews.
      * So that I can read and interact with others products, and add my own thoughts in the Reviews.

### Updating Review

* As a logged in user, I want to be able to edit my Reviews by clicking an Edit button associated with the Review.
  * When I'm on the `/product/:id` page:
    * I can click "Edit" to make permanent changes to Review I have posted.
      * So that I can fix any errors I make in my Reviews.

### Deleting Review

* As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the Review.
  * When I'm on the `/product/:id`, page:
    * I can click "Delete" to permanently delete a Review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
