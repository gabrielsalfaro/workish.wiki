# User Stories


## Job Listings
### View Job Listings
* As a user, I want to be able to view all job listings currently available. When I’m on the `/` page:
  * I can see a list of job postings with summary info (e.g., title, company name, location).
    * Each listing should include a link or button to view more details.
        * So that I can easily browse opportunities and decide which ones I want to apply for.


### Search and Filter Jobs
* As a user, I want to be able to search and filter job listings by keywords such as job title, location, or company name.
When I’m on the `/` page:
  * I can enter a search query in an input field (e.g., “Frontend Developer”, “New York”, or “TechCorp”).
    * I can apply filters based on job title, city/state, or company.
    * If no results match, I see a helpful message indicating no jobs were found.
      * So that I can quickly narrow down the jobs that are most relevant to my skills, interests, or location.


### View Job Details
* As a user, I want to be able to view detailed information about a specific job listing. When I’m on the `/jobs/:jobId` page:
  * I can see the full job title, company name, description, location, and other relevant info.
    * I can also see the employer or company profile (if available).
      * So that I can understand what the job requires before deciding to apply.


### Post a Job
* As a user, I want to be able to create a new job listing.
When I’m on the `/jobs/new` page:
  * I can fill out a form with job details like title, description, location, and company.
    * I can submit the form to create a new listing.
    * After submission, I’m redirected to the new job’s detail page or my job listings dashboard.
      * So that I can share job opportunities and find potential applicants.


### Manage My Job Listings
* As a user, I want to be able to edit or delete my existing job listings. When I’m on the `/jobs/:jobId` page (and I’m the one who posted the job):
  * I can click an “Edit” button to update job details.
    * I can click a “Delete” button to remove the job listing.
    * After editing, the updated info appears on the job’s detail page.
      * So that I can keep my job listings accurate and up to date.


### See My Posted Jobs
* As a user, I want to see a list of all the jobs I’ve posted.
When I’m on the `/my-jobs` page:
  * I can view each job’s title, location, and status.
    * Each job has a link to view, edit, or delete it.
      * So that I can easily manage the job listings I’ve created.



## Applications
### Submit an Application
* As a user, I want to be able to apply to a job listing.
When I’m on the `/jobs/:jobId` page:
  * I can click an “Apply” button to start the application.
    * I can select job history or relevant information (if required).
      * So that I can express interest in the job and be considered by the employer.


### See My Application History
* As a user, I want to view a list of all the jobs I’ve applied to.
When I’m on the `/applications` page:
  * I can see each job I’ve applied to, along with the company name and status.
    * Each application links to more details about the job or application.
      * So that I can keep track of where I’ve applied and follow up if needed.


### Delete My Application
* As a user, I want to be able to withdraw an application I’ve submitted. When I’m on the `/applications` or `/applications/:applicationId` page:
  * I can click a “Withdraw” or “Delete” button next to an application.
    * After confirming, the application is removed from my history or marked as withdrawn.
      * So that I can change my mind or remove applications I’m no longer interested in.


### See Applications for My Jobs
* As a user, I want to be able to view all applications submitted to my job listings. When I’m on the `/my-jobs/:jobId/applications` page:
  * I can see a list of all users who have applied to that job.
    * Each application shows basic info like applicant name, application date, and current status.
      * So that I can review candidates and manage the hiring process.


### See Detailed Applicant Info
* As a user, I want to be able to view detailed profiles and job history of applicants who have applied to my job listings. When I’m on the `/my-jobs/:jobId/applications/:applicationId` page:
  * I can see the applicant’s profile information (e.g., name, contact info, profile image).
    * I can review their job history, including past employers, roles, and dates.
      * So that I can better evaluate candidates before moving forward in the hiring process.


### Change Application Status
* As a user who posts jobs, I want to be able to update the status of applications submitted to my listings. When I’m on the `/my-jobs/:jobId/applications/:applicationId` page:
  * I can change the status to options like “Reviewed,” “Shortlisted,” or “Rejected.”.
    * The updated status is visible to the applicant.
      * So that I can manage the hiring process and keep applicants informed.



### Manage Job History Entries
* As a user, I want to manage my job history so that I can keep my employment background up to date and use it when applying to jobs. When I’m on the `/job-history` page:
  * I can view a list of all my past job entries, including employer, location, and dates.
  * I can add a new job history entry by filling out a form with details like employer name, city, state, start date, and end date.
  * I can edit any existing job history entry to correct or update information.
  * I can delete entries I no longer want to include.
    * All changes are saved and reflected when I apply to jobs that require job history.



### User Profile Viewing and Editing
* As a user, I want to view and update my personal profile information so that potential employers can see accurate and current details about me. When I’m on the `/users/:userId` page:
  * I can see my profile information including name, title, summary, location, email, and profile image.
  * I can navigate to an edit page (/users/:userId/edit) where I can update any of my personal details.
    * After submitting the edit form, my changes are saved and reflected in my profile.
      * So that I can keep my user information up to date for employers. .
