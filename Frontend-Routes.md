### `/`

This page displays user catch bait for application 

> - GET /

***

### `/homepage`

This page displays buttons for classes available and teacher reviews for logged in and not logged in users 

> - GET /

***

### `/login`
This page displays a login form with a login option, a demo login option, and access to sign-up for an account.

> - GET /login
> - POST /login

***

### `/signup`
This page displays a signup form.

> - GET /signup
> - POST /signup

***

### `/classes`

this page displays a feed of classes available as well as who is teaching them. Option to book is available. Upon clicking if the user is logged in they are redirected to /class/:id/book page if not they are redirected to /login and if they do not have an account they can click the signup button on the login page to be redirected to /signup

> - GET /classes

### /class/:id/book 

this page renders an individual class and has the book button. Confirmation of booking is generated after the book button is clicked. Class is added to the class bookings table. 

> - GET /class/:id
> - POST/class/:id/booking

### `/teacher/reviews/`

this page display teacher and their reviews by students. IF a student is logged in upon click of review, the user is redirected to the teacher's page where the teacher's bio is displayed as well as available classes. 

> - GET /teacher/reviews

### `/teacher/:id`

this page displayed teacher deets as well as classes available. If a user is a teacher this page displays deets, classes as well as the option to add a class. 

> - GET /teacher/:id

***

### `/teachers/:id/class/new`

This page allows logged-in users that are teachers to upload a new class on their page. upon submit the user is redirected to /teacher/:id page where they will see their new class

> - POST /class/new

***

### `/teachers/:id/classes`

this page displays all classes by teacher. The ability to update, and delete classes are available as well as the option to see all students attending. 

> - GET /user/:id/classes
> - POST /user/:id/classes
> - DELETE /user/:id/classes

***

### `/user/:id`

This page displays a user's page for nonteachers. It has a button to browse classes which will redirect you to /classes, see class bookings as well as a button for attended classes. 

> - GET /user/:id

***

### `/user/:id/pastclasses`

This page displays users' past classes upon click on the class students will be redirected to a page where they can leave a review for class attended. If they already left a review then the user can update or delete the review. 

> - GET /user/:id/pastclasses 

***

### `/user/:id/pastClasses/:id/review`

this page displayed either the review form or edit and delete review buttons 

> - GET /user/:id/review
> - POST /user/:id/pastclasses/newReview
> - POST /user/:id/pastclasses/review
> - DELETE /user/:id/pastclasses/review

***

### `/user/:id/futureClasses`

This page displays all upcoming classes for user. Option to cancel a booking 

> - GET /user/:id/futureClasses
> - DELETE /user/:id/futureClasses/class/:id


***