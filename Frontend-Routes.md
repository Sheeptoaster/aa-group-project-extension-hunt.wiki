## User-facing routes

### /
#### Home page is product page
This page displays 10+ products the you can click on to navigate to the products page. It also has a nav bar with Log-in(via API route), Sign-up(links to signup page), and potentially (collections, time travel, chat bubble features)
> * GET /

### /products/new
#### Create new product page
This page will be a form to create a new product.
> * POST /products/new

### /signup
#### Sign up page
This page displays a signup form
> * GET /signup
> * POST /signup

### /products/:id
#### Product page
This page displays an individual product. It will also link to product owner's profile page. It will also list the categories that the product belongs to. These categories can be links to automatically search for that category.
> * GET /products/:id
> * PATCH /products/:id
> * DELETE /products/:id

### /profiles/:id
#### Profile page
This page will display an individuals profile page. This will display relevant data and details about the user. It can also display a list of products owned by this user. We can also display a list of the user's comments.
> * GET /profiles/:id
> * PATCH /profiles/:id
