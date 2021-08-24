![schema](https://imgur.com/a/IoLfLMt)

## Users 
| column name | data type | details |
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key | 
| fullname    | string    | not null | 
| username    | string    | not null, unique | 
| email       | string    | not null, unique | 
| hashedPassword | string | not null | 
| teacher | boolean | not null | 
| created_at  | timestamp | not null | 

## Teachers 
| column name | data type | details |
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key | 
| teacherId    | integer    | not null, foriegn key | 
| bio    | string    | not null | 
| rate       | integer    | not null | 
| classId | integer | not null, oriegn key | 
| created_at  | timestamp | not null | 

* `teacherId` references `Users` table 
> one to one relationship [a user can be a teacher and a teacher can be a user]
* `classId` references `classes` table 
> one to many relationship [a teacher can have many classes but a class belongs to one teacher]

## Reviews
| column name | data type | details  |
|  -----------| ----------|--------- |
| id          | integer   | not null, primary key | 
| content     | string    | not null | 
| userId     | integer   | not null,  Foreign Key |
| teacherId     | integer   | not null,  Foreign Key |
| timestamp    | datetime  | not null | 
| created_at  | timestamp | not null | 
| updated_at  | timestamp | not null |

* `userId` references `Users` table 
> one to one relationship [user can make a review and a review belongs to one user]
* `teacherId` references `Teachers` table
> one to many relationship [a teacher can have many reviews but a review belongs to one teacher]

## ClassBookings
| column name | data type | details | 
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key|
| classId    | integer   | not null,  Foreign Key |
| teacherId     | integer   | not null,  Foreign Key |
| userId     | integer   | not null,  Foreign Key |
| created_at  | timestamp | not null | 

* `classId` references `Classes` table
> one to many relationship [a class can have many bookings but a classbooking belongs to one class]
* `userId` references `Users` table
> many to many relationship [user can book many classes and a classbooking can have many users]
* `teacherId` references `Users` table
> one to many relationship [a teacher can have many bookings but a classbooking belongs to one teacher ]