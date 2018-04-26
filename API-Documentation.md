# What is this page?
Use this page to view endpoints that are available for the VoteSJSU API

As a general rule of thumb, GET and DELETE endpoints take headers (query parameters) and POST endpoints take JSON request body payloads.

Unless specified, the parameter or JSON body attribute in the request is required.

# Endpoints

## /post/
### GET
**Description**:
Retrieve information about one or multiple posts.

**Query parameters**:
* "id": exact ID of post
* "title": keywords contained in post title
* "author": exact author email
* "type": post type, either "poll" or "rating"

**Response code**: 200 OK, 400 BAD REQUEST, or 404 NOT FOUND

**Response body**: JSON array of objects
* "post_id": id of the post
* "title": title of the post
* "post_type": type of post, either "poll" or "rating"
* "url": unique URL used to access exact post
* "choice1": choice 1 option, or null (rating only)
* "choice2": choice 2 option, or null (rating only)
* "choice3": choice 3 option, or null (rating only)
* "choice4": choice 4 option, or null (rating only)
* "rating": average rating (polls only)
* "num_ratings": number of ratings (polls only)
* "choice1_votes": number of votes on choice 1 (rating only)
* "choice2_votes": number of votes on choice 2 (rating only)
* "choice3_votes": number of votes on choice 3 (rating only)
* "choice4_votes": number of votes on choice 4 (rating only)
* "post_date": date and time post was created
* "author": email of post author or null for anonymous post

### POST
**Description**:
Create a new post.

**Request body**:

Required:
* "title": title of the post
* "post_type": type of post, either "poll" or "rating"

Optional:
* "choice1": choice 1 option, or null (rating only)
* "choice2": choice 2 option, or null (rating only)
* "choice3": choice 3 option, or null (rating only)
* "choice4": choice 4 option, or null (rating only)
* "rating": average rating (polls only)
* "num_ratings": number of ratings (polls only)
* "choice1_votes": number of votes on choice 1 (rating only)
* "choice2_votes": number of votes on choice 2 (rating only)
* "choice3_votes": number of votes on choice 3 (rating only)
* "choice4_votes": number of votes on choice 4 (rating only)
* "author": email of post author or null for anonymous post

**Response code**: 201 CREATED or 400 BAD REQUEST

**Response body**:
* "post_id": id of the post
* "title": title of the post
* "post_type": type of post, either "poll" or "rating"
* "url": unique URL used to access exact post
* "choice1": choice 1 option, or null (rating only)
* "choice2": choice 2 option, or null (rating only)
* "choice3": choice 3 option, or null (rating only)
* "choice4": choice 4 option, or null (rating only)
* "rating": average rating (polls only)
* "num_ratings": number of ratings (polls only)
* "choice1_votes": number of votes on choice 1 (rating only)
* "choice2_votes": number of votes on choice 2 (rating only)
* "choice3_votes": number of votes on choice 3 (rating only)
* "choice4_votes": number of votes on choice 4 (rating only)
* "post_date": date and time post was created
* "author": email of post author or null for anonymous post

### DELETE
**Description**:
Delete a given post.

**Query parameters**:
* "id": the post ID to delete

**Response code**: 204 NO CONTENT, 400 BAD REQUEST, or 404 NOT FOUND

## /post/vote
### GET
**Description**:
Get votes for a given post, author and/or vote ID.

If vote ID is supplied, that vote is retrieved. Post ID and author may be used together or separately.

Votes cannot be stored as anonymous (null author). However, voter identity is never displayed to the public.

**Query parameters**:
* "vote_id": get specific vote for given ID
* "post_id": get all votes for given post ID
* "author": get all votes for given author

**Response code**: 200 OK, 400 BAD REQUEST, or 404 NOT FOUND

**Response body**:
* "vote_id": ID of vote object
* "choice": vote choice
* "post": ID of related post object
* "author": author of vote (cannot be null)

### POST
**Description**:
Create a new vote for a given author and post with the given choice.

**Request body**:
* "choice": vote choice
* "post": ID of related post object
* "author": author of vote (cannot be null)

**Response code**: 201 CREATED or 400 BAD REQUEST

### DELETE
**Description**:
Remove a vote by the given vote ID

**Query parameters**:
* "id": ID of vote to delete

**Response code**: 204 NO CONTENT or 404 NOT FOUND

## /post/comment
### GET
**Description**:
Retrieve comments for a given post, author, a specific comment by ID, or by keywords in content.

No parameters returns all comments.

**Query parameters**:

Optional:
* "id": ID of comment to retrieve
* "author": SJSU email of author of comment to retrieve
* "post": ID of post 
* "content": keyword search of comment content

**Response code**: 200 OK or 404 NOT FOUND

**Response body**: JSON array of objects
* "id": ID of comment to retrieve
* "author": SJSU email of author of comment to retrieve
* "post": ID of post 
* "content": keyword search of comment content
* "date": date comment was created

### POST
**Description**:
Create a new comment on a given post.

**Request body**:

Required:
* "post": ID of post 
* "content": content of comment

Optional:
* "author": SJSU email of author of comment to retrieve

**Response code**: 201 CREATED, 400 BAD REQUEST, or 404 NOT FOUND

**Response body**: JSON object
* "id": ID of comment to retrieve
* "author": SJSU email of author of comment to retrieve
* "post": ID of post 
* "content": keyword search of comment content
* "date": date comment was created

### DELETE
**Description**:
Remove a comment.

**Query parameters**:
* "id": ID of comment to delete

**Response code**: 204 NO CONTENT or 404 NOT FOUND

## /account/
### GET
**Description**:
Retrieve information about one or more accounts.

**Query parameters**:
* "email": SJSU email address

**Response code**: 200 OK or 400 BAD REQUEST

**Response body**: JSON array of objects

* "email": SJSU email address
* "name": account user's name
* "join_date": date and time of account creation
* "points": points the account has accumulated

### POST
**Description**:
Create an account or verify an account (log in).

**Request body**:
JSON object with attributes:
* "email": SJSU email address
* "name": account user's name
* "token": OAuth2 token given from Google, or "ACCOUNTTESTTOKEN" to skip verification

**Response code**: 201 CREATED or 400 BAD REQUEST

### DELETE
**Description**:
Delete an account and all objects related to the account.

**Query parameters**:
* "email": SJSU email of account to delete

**Response code**: 204 NO CONTENT or 404 NOT FOUND
