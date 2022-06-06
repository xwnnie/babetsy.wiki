
<img width="957" alt="babetsy-db" src="https://user-images.githubusercontent.com/50897748/172244300-f353084d-c0a5-4b07-baca-ad82a6a0050d.png">




#  Users
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| username | string(30) | unique, not null|
|email|string(30)|not null, unique|
|password|string(30)|not null|
|address|string(100)|not null|


#  Products
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| name | string(255) | not null|
| price | decimal | not null|
| quantity | integer | not null|
| description | text |not null |
|image|string(255)|not null|
|category_id|integer|not null|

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
|created_at|datetime|not null|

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




#  BONUS: Faves
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|user_id|integer|not null|
|product_id|integer|not null|

* user_id references Users table
* product_id references Products table
