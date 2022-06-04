
<img width="1001" alt="babetsy-db" src="https://user-images.githubusercontent.com/50897748/172024061-bcaac8a3-4731-4681-8555-a8b2e7d0fa81.png">



#  Users
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| username | string(30) | unique, not null|
|email|string|not null, unique|
|password|string|not null|


#  Products
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| name | string(255) | not null|
| price | decimal | not null|
| quantity | integer | not null|
| description | text |not null |
|image|string(255)|not null|
|seller_id|integer|not null|
|category_id|integer|not null|

* seller_id references Users table
* category_id references Categories table


#  Cart_items
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|buyer_id|integer|not null|
|product_id|integer|not null|
|quantity|integer|not null|

* buyer_id references Users table
* product_id references Products table


#  Orders
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|buyer_id|integer|not null|
|product_id|integer|not null|
|quantity|integer|not null|
|order_number|integer|not null|

* buyer_id references Users table
* product_id references Products table



#  Reviews
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| content | text | not null|
|author_id|integer|not null|
|product_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* author_id references Users table
* product_id references Products table


#  Faves
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|user_id|integer|not null|
|product_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* user_id references Users table
* photoId references Photos table
