## Products Page
### Create
#### As a user, I can list a new extension so others can find it.

Acceptance Criteria:
> * Only accessible to users that are logged in.
> * Creation of extension requires a name and description, neither of which can be empty.
> * Extension names should be unique.
> * The server will simulate (randomly generate) a rating for the extension.
> * Upon successful creation, will be listed in the owner's profile page.
> * Upon successful creation, should redirect to the product's page.

### Read
#### As a user, I can see a list of 10+ products on the home page.

Acceptance Criteria:
> * There should be a nav link to the home page which displays products.
> * The list of products should be easy to read and easy differentiate from each other.
> * Each product should have some important information about the product i.e(description, tags, creator)
> * Each product should have a link to the individual product page i.e(product/:id).

### Update
#### As an owner of a product, I should be able to edit any products that belong to me.

Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the owner of a product should be able to edit a product.
> * Only the owner should have the edit buttons displayed to them.
> * On successful Product update, user should be redirected to that Product's Page.

### Delete
#### As an owner of a product, I should be able to delete any products that belong to me.

Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the owner of a product should be able to delete a product.
> * Only the owner should have the delete buttons displayed to them.
> * Deleting a product should redirect you to the home page.

## Profile Page
### Create 
#### As a newly signed-up user, I should have an empty profile page created for me to put my settings and info into.

Acceptance Criteria:
> * Only available to users who are *not* logged in.
> * Password field should obscure characters, and require matching a confirm password field.
> * On successful Sign-Up, User should be redirected to Home Page.
> * When User signs up, there will be validation check to ensure unique email and username values.

### Read

Acceptance Criteria:
> * As a browsing user, I should be able to see profile page's of myself, and other users.
> * Profile Page will display extensions owned by User.
> * Profile Page will display User Bio and the User Avatar Image.

### Update
#### As a existing user, I should be able to change one or more details on my profile page so that those details are up to date.

Acceptance Criteria:
> * Only available to users who are logged in.
> * Can only view UI and edit own page.
> * Password field should obscure characters, and require matching a confirm password field.
> * Asks user if they want to confirm they want to make changes in a new popup (summarizing changed values) before submitting.
> * After submitting, user should be redirected to profile page to view newly changed details.

## Product Discussion
Comments and ratings
### Create
#### As a viewer of an extension, I should be able to leave a comment on a product to make my opinion known.

Acceptance Criteria:
> * Only available to users who are logged in.
> * After submitting, comment should be drawn on page without reloading.

### Read
#### As a viewer of an extension, I should be able to see what comments other users have made to learn what their opinions were.

Acceptance Criteria:
> * Display all comments in order of date posted.
> * Should only display comments relevant to extension.
> * Should be visible to all users regardless of login status.

#### As a viewer of an extension, I should be able to see the aggregated rating of the extension to know how the community received the extension as a whole.

Acceptance Criteria:
> * Aggregated score should change if value changes in database

### Update
#### As a commenter on an extension, I should be able to edit my comment on a product to correct errors.

Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the writer of the comment should see the UI for and be allowed to update comments.

### Delete
#### As a commenter on an extension, I should be able to remove my comments on a product to correct errors.

Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the writer of the comment should see the UI for and be allowed to delete comments.
>    * Future functionality: the extension owner, and moderators are also allowed to delete comments

## Search
### Read
#### As a user searching for a particular extension, I should be able to navigate to a page that shows extensions that may match my search terms so I don't have to remember the exact name or url of an extension.

Acceptance Criteria:
> * Using the search feature I should be able to search for users or extensions.
> * The search feature should not show false results or duplicates. 
> * The search feature will be available regardless of login status.
> * The search will display only the first 20 search results. 