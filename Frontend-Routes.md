# User-facing routes

## Authentication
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


---
## Home & Job Discovery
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


---
## Job Listings (Employer Actions)
## `/jobs/new`
### Create a New Job Listing
This page provides a form for users to create a new job listing by entering title, description, location, and company info.

* `GET /jobs/new`
* `POST /jobs`


<!-- --- -->
## `/jobs/:jobId/edit`
### Edit a Job Listing
This page allows a user to edit a job listing they previously created. It displays a form pre-filled with the existing job data.

* `GET /jobs/:jobId/edit`
* `PUT /jobs/:jobId`


<!-- --- -->
## `/my-jobs`
### View jobs created by the user
Lists all jobs posted by the current user, with options to view, edit, or delete each listing. 

* `GET /jobs/myjobs`
<!-- * `POST /jobs/myjobs` -->


---
## Job Applications (Applicant Actions)
<!-- --- -->
## `/jobs/:jobId/apply`
### Apply to a job listing
This page allows a user to submit an application to a specific job. Displays a form to choose job history and submit the application. 

* `GET /jobs/:jobId/apply`
* `POST /jobs/:jobId/apply`



## `/applications`
### View your job applications
Displays a list of all job applications submitted by the currently logged-in user, with statuses and links to job listings. 

* `GET /applications`



<!-- --- -->
## `/applications/:applicationId`
### View submitted application detail
Shows details of a specific application submitted by the user, including job history used, current status, and company/job info. 

* `GET /applications/:applicationId`



---
## Application Review (Employer Actions)

<!-- --- -->
## `/jobs/:jobId/applications`
### View applications for a job
Displays all applications submitted to a specific job the user owns. 

* `GET /jobs/:jobId/applications`
<!-- * `POST /jobs/myjobs` -->



<!-- --- -->
## `/my-jobs/:jobId/applications/:applicationId`
### View applicant profile
Shows detailed information about a specific application, including the applicant's profile and job history. 

* `GET /my-jobs/:jobId/applications/:applicationId`
<!-- * `POST /jobs/myjobs` -->





## User Profile
<!-- --- -->
## `/users/:userId`
### User profile page
Allows a user to view and edit their profile info like name, title, summary, location, etc. 

* `GET /users/:userId`
<!-- * `POST /jobs/myjobs` -->


<!-- --- -->
## `/users/:userId/edit`
### Edit Profile
This page allows a user to update their personal profile details, such as name, title, summary, and location.

* `GET /users/:userId/edit`
* `PUT /users/:userId`





## Job History Management
<!-- --- -->
## `/job-history`
### Manage job history
Page where the user can add, edit, or remove entries in their job history to use for applications. 

* `GET /job-history`
* `POST /job-history`
* `PUT /job-history/:id`
* `DELETE /job-history/:id`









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
