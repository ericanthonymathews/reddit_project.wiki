# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on all pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on any page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Posts

### Create Posts

* As a logged in user, I want to be able to post new Posts.
  * When I'm on the `communities/:communityId/posts/new` page:
    * I can write and submit a new Post.
      * So that I can share my thoughts and memes with my community.

### Viewing Posts

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Posts.
  * When I'm on the `/` page:
    * I can view the most recently posted Posts.
      * So that I can read and interact with the thoughts and of my communities.

* As a logged in _or_ logged out user, I want to be able to view a specific Post and its associated Comments and Votes.
  * When I'm on the `/communities/:communityId/posts/:postId` page:
    * I can view the content of the Post, as well as the associated Comments and Votes.
      * So that I can read and interact with the thoughts and memes of my community, and add my own thoughts and memes in the Comments.
      * So that I can Vote up or down.

### Updating Posts

* As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the Post on it's details page.
  * When I'm on the `/communities/:communityId/posts/:postId` pages:
    * I can click "Edit" to make permanent changes to Post(content only; reddit titles cannot be edited) I have posted.
      * So that I can fix any errors I make in my Posts.

### Deleting Posts

* As a logged in user, I want to be able to delete my Posts by clicking a Delete button associated with the Post on the details page.
  * When I'm on the `/communities/:communityId/posts/:postId` page:
    * I can click "Delete" to permanently delete a Post I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it. 

## Comments

### Create Comments

* As a logged in user, I want to be able to comment on Posts.
  * When I'm on the `/communities/:communityId/posts/new` page:
    * I can write and submit a new comment.
      * So that I can share my thoughts on the Post.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Comments.
  * When I'm on the `/communities/:communityId/posts/:postId` page:
    * I can view the most recently posted Comments.
      * So that I can read and interact with the thoughts and of my communities.

### Updating Comments

* As a logged in user, I want to be able to edit my Comments by clicking an Edit button associated with the Comment on it's display.
  * When I'm on the `/communities/:communityId/posts/:postId` page:
    * I can click "Edit" to make permanent changes to Comment I have posted.
      * So that I can fix any errors I make in my Comment.

### Deleting Comments

* As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Post on the details page.
  * When I'm on the `/communities/:communityId/posts/:postId` page:
    * I can click "Delete" to permanently delete a Comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it. 

## Communities

### Create Communities

* As a logged in user, I want to be able to make new Communities.
  * When I'm on the `/` page:
    * I create a new Community for Posts.
      * So that I can Post and look at Posts for that community.

### Viewing Communities

* As a logged in _or_ logged out user, I want to be able to view a community when I click on links to that community.
  * When I'm on the `/` page:
    * I can view communities on the HomePage in the posts.
      * So that I can read and interact with the thoughts and of my communities.

* As a logged in _or_ logged out user, I want to be able to view a specific Community and its associated Posts.
  * When I'm on the `/communities/:communityId` page:
    * I can view the content of the Community, as well as the associated Posts and Comments.
      * So that I can read and interact with the thoughts and memes of my community, and add my own thoughts and memes in the Comments.
      * So that I can click on Posts.

### Updating Communities

* As the maker of the Community, I want to be able to edit associated information by clicking an Edit button associated with the Post on it's details page.
  * When I'm on the `/communities/:communityId` page:
    * I can click "Edit" to make permanent changes to Post(content only; reddit titles cannot be edited) I have posted.
      * So that I can fix any errors I make in my Posts.

## Votes

### Create Votes

* As a logged in user, I want to be able to upvote or downvote Posts.
  * When I'm on the `/`, `/communities/:communityId/posts/:postId`, and `/communities/:communityId/posts/:postId` pages:
    * I can upvote or downvote a Post.
      * So that I can share my opinion of the Post.

### Viewing Votes

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Posts and their Votes.
  * When I'm on the `/`, `/communities/:communityId/posts/:postId`, and `/communities/:communityId/posts/:postId` pages:
    * I can view the upvotes of each Post.
      

### Updating Votes

* As a logged in user, I want to be able to change my posts by clicking the opposite vote button.
  * When I'm on the `/`, `/communities/:communityId/posts/:postId`, and `/communities/:communityId/posts/:postId` pages:
    * I can click "Upvote" or "Downvote" button to make permanent changes to the Vote I have made.
      * So that I can change my Vote.

### Deleting Votes

* As a logged in user, I want to be able to delete my Posts by clicking a the upvote or downvote button.
  * When I'm on the ``/`, `/communities/:communityId/posts/:postId`, and `/communities/:communityId/posts/:postId` page:
    * I can click "Upvote" or "Downvote" button to permanently delete a Vote I have made.
      * So that when I realize I didn't want to vote, I can easily remove it. 





