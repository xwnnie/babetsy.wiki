### Products
* `GET /api/products`

### A single product (product info, reviews)
* `GET /api/products/:productId`

### User (profile info, order history, favorites)
* `GET /api/users/:userId `
* `PUT /api/users/:userId` (update shipping address)

### Orders
* `POST /api/orders`
* `DELETE /api/orders/:orderId`  (within one hour after an order is placed)

### Reviews
* `POST /api/reviews`
* `PUT /api/reviews/:reviewId`
* `DELETE /api/reviews/:reviewId`

### Favorites
* `POST /api/users/:userId/favorites/:productId`
* `DELETE /api/users/:userId/favorites/:productId`


