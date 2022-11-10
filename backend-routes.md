# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `cart_items`
+ `GET /api/cart_items` - view a cart
+ `POST /api/cart_items` - add an item to cart
+ `PATCH /api/cart_items/:id` - update an item in cart
+ `DELETE /api/cart_items/:id` - delete an item from cart

### `products`
+ `GET /api/products` - returns all products
+ `GET /api/products/:product_name` - returns all options for a specific product
+ `GET /api/products/search/:query` - returns all products for a given search

### `reviews`
+ `GET /api/products/:product_name/reviews` - returns all reviews for a specific product
+ `POST /api/reviews` - add a review to a specific product
+ `PATCH /api/reviews/:id` - update a review
+ `DELETE /api/reviews/:id` - delete a review