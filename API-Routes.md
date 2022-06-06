### Products
* `GET /api/products`

### A single product (product info, reviews)
* `GET /api/products/:productId`

### User (profile info, shopping cart, order history, favorites)
* `GET /api/users/:userId `
* `PUT /api/users/:userId` (update shipping address)

### Shopping cart
* `POST /api/users/:userId/cart`
* `PUT /api/users/:userId/cart/:productId`  (update quantity)
* `DELETE /api/users/:userId/cart/:productId`

### Orders
* `POST /api/users/:userId/orders`
* `DELETE /api/orders/:orderID`  (within one hour after an order is placed)

### Reviews
* `POST /api/products/:productId/reviews`
* `PUT /api/reviews/:reviewId`
* `DELETE /api/reviews/:reviewId`

### BONUS: Favorites
* `POST /api/users/:userId/faves `
* `DELETE /api/users/:userId/faves/:productId`


