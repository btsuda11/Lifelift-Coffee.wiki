# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the account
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
+ `GET /api/products/:id` - returns a specific product

### `reviews`
+ `GET /api/reviews` - returns all reviews
+ `POST /api/reviews` - add a review to a specific product
+ `PATCH /api/products/:id` - update a review
+ `DELETE /api/products/:id` - delete a review