## Products
* GET /api/products

## A single product (product info, reviews)
* GET /api/products/:productId

## User (profile info, shopping cart, order history, favorites)
* GET /api/users/:userId 

## Shopping cart
* POST /api/users/cart
* PUT /api/users/cart/:itemId
* DELETE /api/users/cart/:itemId


## Orders
* POST /api/users/orders

## Reviews
* POST /api/products/:productId/reviews
* PUT /reviews/:reviewId
* DELETE /reviews/:reviewId

## Favorites
* POST /api/users/:userId/faves 
* DELETE /api/users/:userId/faves/:productId


