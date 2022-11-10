# Postgres Database Schema
## `users`
| **column name** |**data type**|        **details**        |
|:---------------:|:-----------:|:-------------------------:|
|`id`             | integer     | not null, primary key     |
|`first-name`     | string      | not null                  |
|`last-name`      | string      | not null                  |
|`email`          | string      | not null, indexed, unique |
|`password-digest`| string      | not null                  |
|`session-token`  | string      | not null, indexed, unique |
|`created_at`     | datetime    | not null                  |
|`updated_at`     | datetime    | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many cart_items`
+ `has_many reviews`

## `cart_items`
| **column name** |**data type**|           **details**           |
|:---------------:|:-----------:|:-------------------------------:|
|`id`             | integer     | not null, primary key           |
|`quantity`       | integer     | not null                        |
|`shopper_id`     | integer     | not null, indexed, foreign key  |
|`product_id`     | integer     | not null, indexed, foreign key  |
|`created_at`     | datetime    | not null                        |
|`updated_at`     | datetime    | not null                        |

+ index on `shopper_id`
+ index on `product_id`
+ `shopper_id` references `users`
+ `product_id` references `products`
+ `belongs_to shopper`
+ `belongs_to product`

## `products`
| **column name** |**data type**|           **details**           |
|:---------------:|:-----------:|:-------------------------------:|
|`id`             | integer     | not null, primary key           |
|`name`           | string      | not null                        |
|`category`       | string      | not null                        |
|`product_type`   | string      | not null                        |
|`amount`         | string      | not null                        |
|`description`    | text        | not null                        |
|`price`          | float       | not null                        |
|`image_url`      | string      |                                 |
|`created_at`     | datetime    | not null                        |
|`updated_at`     | datetime    | not null                        |
 
+ `has_many cart_items`
+ `has_many reviews`

## `reviews`
| **column name** |**data type**|           **details**           |
|:---------------:|:-----------:|:-------------------------------:|
|`id`             | integer     | not null, primary key           |
|`title`          | string      | not null                        |
|`body`           | text        | not null                        |
|`rating`         | integer     | not null                        |
|`product_id`     | integer     | not null, indexed, foreign key  |
|`reviewer_id`    | integer     | not null, indexed, foreign key  |
|`created_at`     | datetime    | not null                        |
|`updated_at`     | datetime    | not null                        |
 
+ index on `product_id`
+ index on `reviewer_id`
+ `product_id` references `products`
+ `reviewer_id` references `users`
+ `belongs_to product`
+ `belongs_to reviewer`