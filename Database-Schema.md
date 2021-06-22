## Users
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|userName| varchar | not null, unique |
| email| varchar | not null, unique|
| fullName| varchar|not null|
| hashed password| varchar(50)|not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|

<br>
<br>

## Images
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|userId| integer| not null|
|albumId | integer|
|imageUrl| varchar| not null|
|content| varchar|
|sport | varchar| not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|
* userId references users table
* albumId references Album table

<br>
<br>

## Comments
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|userId| integer| not null|
|imageId| integer| not null|
|comment| varchar| not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|
* userId references users table
* imageId references images table

<br>
<br>

## Albums
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|userId| varchar| not null|
|title| varchar|
|sport| varchar| not null|
|created_at | datetime| not null|
|updated_at | datetime| not null|
* userId references users table
