# User-facing routes

<!-- --- -->
## `/login`
### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`


<!-- --- -->
## `/signup`
### Sign up page
This page displays a signup form.

* `GET /signup`
* `POST /signup`


<!-- --- -->
## `/`
### Home page

This page displays the initial search frield. It will allow the user to search and filter all available job listings created by employers. The page also includes a navigation bar with login/signup or logout buttons.

* `GET /`


<!-- --- -->
## `/jobs`
### View all search results

The `/jobs` page shows a list of all available job listings after submitting the search query. 
If the logged-in user (employer) is the owner of listing, they will see Edit and Delete buttons.
The page also includes a navigation bar with login/signup or logout buttons.

* `GET /jobs`


<!-- --- -->
## `/jobs/:jobId`
### Job listing detail page
This page displays detailed information about a specific job listing, including job title, company info, and job description. Logged in user who is the owner of the job listing can post can edit or delete their own listing. A navigation bar with login/signup or logout buttons is also displayed. 

* `GET /jobs/:jobId`

<!-- --- -->






<!-- 

## `/expenses/:expenseId/payments`
### Payments list (within a specific expense)
This endpoint is used on the /expenses/:expenseId detail page to show all payments related to that expense. Each listed user will have their payment status (Paid/Unpaid) displayed. If the user is logged in and part of the expense, they can mark their portion as paid.

* `GET /expenses/:expenseId/payments` – Get all payment records for an expense

* `POST /expenses/:expenseId/payments` – Submit a new payment for the current user


### GET /payments
* Get all payment records in the system (for admin) 

### GET /payments/current
* Get all payments made by the currently logged-in user.

* Used in the Payment History Page (/payments)

* Displays past and pending payments made by the user across all expenses

### PUT /payments/:paymentId
* Update a payment record ( mark it as paid)

* Only allowed by the payer or expense owner

* Used for updating payment status or correcting a record





## `/friends`
### Friends list page
This page displays a list of all friends of the currently logged-in user. It also displays incoming pending friend requests and allows the user to accept or decline them.

* `GET /friends` – Fetch the logged-in user's friends

* `GET /friends/pending` – Fetch the logged-in user's pending requests

* `POST /friends/add` – Send a friend request to another user

* `DELETE /friends/remove/:friendId` – Remove a friend or cancel a pending request

* `PUT /friends/accept/:friendId `– Accept a pending friend request

* `DELETE /friends/decline/:friendId` – Decline a pending friend request

## `/users/:id`
### User profile page
This page displays information about a specific user. If the visiting user is logged in and not already friends with the viewed user, they can send a friend request.

* `GET /users/:id` - This will display the Users/Friend's Profile page
* `POST /friends/add` – Send a friend request to the user with id


## `/profile`
### User profile page
This page displays information about the current logged in user. This page will allow the user to update their account information including password.

* `GET /profile` - This will display the Current User's Profile page
* `GET /friends/pending` – Fetch the logged-in user's pending requests
* `POST /friends/add` – Send a friend request to another user


 -->
