# User Story 1: Login/Sign Up
* As a general user, I would like to be prompted to effortlessly sign in & sign up.
> display a clear section on page for login/registration buttons

> save new users that sign up for future sessions
* As a new user, I would like a clear way to create an account.
> be prompted to sign up to use site features(non users are limited)
* As an existing user, I would like a clear way to login with my credentials.
> maybe have some plain text near sign up button like "already a member? sign in!"
* As a new user, I would like to be provided with clear error messages that state which inputs are invalid.
> display error for empty field inputs

> display error if password requires special symbols [!@#$%^&*()_+]

> display error if passwords don't match, or display green check if they do match
* As a new farm, I would like to have a clear sign up form that lets me fill out appropriate fields.
> have a button for farmers (make it look more premium than login/signup buttons)

> maybe add a message (ie. have a favicon with text bubble saying "hay farmer!") 
* I would like to include a bio about my farm so customers can learn my back story.
> display the given text once its posted

* I would like to have my city included so customers know where to find me.
> depending on how we do it we can either do it the same way as the bio or use a map api for location

* I would like to have a drop down menu that lets me select produce that I plan on having available.
> design dropdown menu to include produce table

> display certain produce depending on availability
* As an existing user, I would like to be given clear error messages when my username/password is invalid, so that I can correct my errors.
> provide errors for missing/incorrect inputs (empty fields, verify password, special symbols, etc)
* When I finish signing up or logging in, I would like to be redirected to the farm feed page.
> use post method to redirect user to main page once they login


# User Story 2: Farm Feed
* As a customer, when I arrive at the Farm Feed^tm page, I would like to see the most recent posts so that I can know what is available.
> provide clean interface with organized columns/etc

> chronologically order posts and have a cap (ex. maximum 10 posts)
* I would like the posts to include a list of available produce from farms.
> display table with rows of produce from farms table

> hide row(s) with quantity of 0
* As a farmer, I would like to have a clear form page so that I can easily create posts.
> using get method, redirect user to a page with empty fields to input for posting

> depending on how we want to do it we can make a simply form page or implement a text editor api(ex. tinyMCE)
* It would be great to have an image to include on my posts so my customers can see what is available.
> have a post method that can upload images using their href
* I would like to display the produce that I have available.
> display rows from produce table
* I would like to have a numeric value that shows how much produce I have available.
> set produce table's rows to all be numbers to keep track of stock
* As a farmer, I would like to be able to edit and delete my posts so that I can have accurate information displayed.
> display edit/delete buttons for each post

> one way we could implement that is add css classes to all the posts to have the buttons
# User Story 3: Search
* As a user, I would like a clear way to search for produce and search for farms
> Have a search bar for the user to easily find

> Have a button next to the search bar and once clicked, display relevant posts

> Have a get method that will match the user's input with the most closely related posts
* I would like to see no more than 10 results on a page
> If the search result retrieves more than 10 results, have a button they can click on to see the next 10 results
* If there are multiple posts that have an identical name, I would like to be shown the most recent ones at the top
> If the search results in multiple rows from the Posts table, order them by createdAt or updatedAt date.
* I would like to have a filter to either search by farms or search by produce
> Either display all of the posts from a certain farm or display all of the posts from a certain produce
* I would like a clear message if there are no results found from my search criteria
> If there are 0 results from the database, display a message to the user

# User Story 4: Comments
* As a user, I would like the ability to comment on posts in the Farm Feed, so that I can let them know what I think.
> I would like this to be an easy process with a clear input field and submit button
> When submitting my comment I would like it to be included at the top of the comment section.
> If there are any errors while submitting my comment, I would like those to be displayed so I can know what the issue was.
> I would like this process to not refresh my whole browser.
* I would like the entire comments section to be collapsable so a single comment thread doesn't dominate the Farm Feed.
> I would like there to be a "view more comments" button so I can see the rest of the comments that are not initially displayed.
> I would like there to be a button that collapses the comments section back to its original one or two displayed comments.
* When seeing the post, I would like to be able to click a comment button that toggles the comment input field on and off.
* After submitting my comment, I would like to have an option to edit or delete my comment.
> After editing or deleting my comment, I would like confirmation that it was a success or error messages that explain what happened.

# User Story 5: Likes