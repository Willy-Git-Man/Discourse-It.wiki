# Signing up
## Create User
* As a non authorized user I should be able to create an account so that I can have create my own posts, and engage with other posts.
### Acceptance Criteria
* When I navigate to the site, I am directed to a login page with a clear sign up button.
* When I click the sign up button, I am directed to a sign up form to create an account.
* When signing up I should be prompted to enter a username, email address, password, confirm password and a button to submit and redirect to a home page. 

## Log in
* As a registered and authorized user, I want to be able to log into not-Discord website
### Acceptance Criteria
* When I'm on the log in page
    * I would like to be able to log in with an email and password.
    * I would like to be logged in once I submit the log in form.
* If email or password are invalid I will receive an invalid message and prompt with the login form again.

## Log out
* As a registered and authorized user, I want to be able to log out from the not-Discord website, so I can insure my accounts safety.
### Acceptance Criteria
* When I'm logged in a log out button will appear in the navigation.
* If I click the log out button I will be redirected to the home page and my session will end.


# Channels
## Create Channel
* As a registered user, I want to be able to create my own channels on the website, so I can create a space for others to communicate in.
### Acceptance Criteria 
* When I'm logged in there will be a "Create Channel" button.
* When I click the button I am directed to a form that will take the channel information and send it to the server
* Once I click the submit button I will be directed back to the homepage.

## Read Channel
* As a registered user, I want to be able to click on a channel, so I can view the respective posts.
### Acceptance Criteria 
* When clicking on the channel I will see that channel and the posts it contains.

## Update Channel
* As a registered user, I want to be able to click the edit button, so I can change my selected channel.
### Acceptance Criteria 
* In the channel row there will be an edit button.
* Once I click the edit button I will be directed to the channel form where I can make changes.
* When clicking the update button the changes will be saved and no redirect will take place.

## Delete Channel
* As a registered user, I want to be able to click a delete button, so I can delete any of my channels.
### Acceptance Criteria
* On the channel row there will be a delete button.
* When I click the delete button the channel will delete.
* On click the channel will be removed from the area

# Posts
## Read Posts
* As a registered user, I want to be able to read posts in a channel, so I can see the posts of other users.
### Acceptance Criteria
* When I'm on a channel page, I will see the posts users have made in that channel.
* The comments will be ordered.

## Create Post
* As a registered user, I want to be able to post in channels, so I can share my material.
### Acceptance Criteria
* There will be a create post button in the channel.
* Users can insert their post info into the form and see it appear on the channel feed.

## Update Post
* As a registered user, I want to be able to edit my posts.
### Acceptance Criteria
* When I'm logged in, I will see a button for editing my own posts.
* When I click the edit button, a form will appear where I can insert the changes.
* On submission the changes will render on the channel feed.

## Delete Post
* As a registered user, I want to be able to delete my posts.
### Acceptance Criteria
* When I'm logged in, I will see a button for editing posts that I wrote in the channel.
* When I click the delete button, my post will be removed from the channel.


# Follows
## Create Follow
* As a registered and authorized user, I want to be able follow other users, so I can access and interact with their channels.
### Acceptance Criteria
* When I'm on a user profile page, there will be a "follow" button.
* When I click the button, the "follow" button will change to "unfollow" to ease the unfollowing process.
* The author's channels will then appear on their feed where I can access them.

## Delete Follow
* As a registered and authorized user, I want to be able to unfollow anyone I have followed, so I can no longer access or participate in their channels.
### Acceptance Criteria
* When I'm on a user profile page there will be a "unfollow" button next to the user's name.
* When I click the button, the "follow" button will change to "unfollow".
* The author's channels will then no longer appear on their page.