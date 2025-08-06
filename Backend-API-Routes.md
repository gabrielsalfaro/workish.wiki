<!-- # Job Seeker -->
## Job Listings


<!-- --- -->
### Get job listings currently available.

Returns all job listing search results.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/jobs`
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "job_listing": [
        {
          "id": 1,
          "employer_id": 2,
          "company_id": 3,
          "title": "Frontend Developer",
          "description": "Build and maintain React components for our client-facing web application.",
          "city": "San Francisco",
          "state": "CA",
          "created_at": "2025-07-01T09:30:00",
          "updated_at": "2025-07-01T09:30:00",
          "company": {
            "id": 3,
            "name": "TechCorp Inc.",
            "city": "San Francisco",
            "state": "CA",
            "website": "https://techcorp.com",
            "phone": 1234567890,
            "email": "contact@techcorp.com",
            "created_at": "2023-01-15T10:00:00",
            "updated_at": "2023-01-15T10:00:00"
          },
          "employer": {
            "id": 2,
            "firstname": "Jane",
            "lastname": "Doe",
            "email": "jane@techcorp.com",
            "profile_img": null
          }
        }
      ]
    }
    ```



---


### Search and filter job listings by title, location, or company

Returns job listings that match the specified search criteria.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/jobs/search`
  * Query parameters (any combinations may be provided):
    * title – Filter by job title (e.g., Frontend Developer)
    * city – Filter by city (e.g., San Francisco)
    * state – Filter by state (e.g., CA)
    * company – Filter by company name (e.g., TechCorp Inc.) 
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "job_listing": [
        {
          "id": 2,
          "employer_id": 4,
          "company_id": 5,
          "title": "Backend Engineer",
          "description": "Develop APIs and maintain backend services.",
          "city": "New York",
          "state": "NY",
          "created_at": "2025-07-15T10:00:00",
          "updated_at": "2025-07-15T10:00:00",
          "company": {
            "id": 5,
            "name": "DataSolutions LLC",
            "city": "New York",
            "state": "NY",
            "website": "https://datasolutions.io",
            "phone": 9876543210,
            "email": "hr@datasolutions.io",
            "created_at": "2022-10-01T08:00:00",
            "updated_at": "2022-10-01T08:00:00"
          },
          "employer": {
            "id": 4,
            "firstname": "John",
            "lastname": "Smith",
            "email": "john@datasolutions.io",
            "profile_img": null
          }
        }
      ]
    }
    ```


---


### Get detailed information about a specific job

Returns full job listing details by job ID.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/jobs/:jobId`
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "job_listings": {
        "id": 1,
        "employer_id": 2,
        "company_id": 3,
        "title": "Frontend Developer",
        "description": "Build and maintain React components for our client-facing web application.",
        "city": "San Francisco",
        "state": "CA",
        "created_at": "2025-07-01T09:30:00",
        "updated_at": "2025-07-01T09:30:00",
        "company": {
          "id": 3,
          "name": "TechCorp Inc.",
          "city": "San Francisco",
          "state": "CA",
          "website": "https://techcorp.com",
          "phone": 1234567890,
          "email": "contact@techcorp.com",
          "created_at": "2023-01-15T10:00:00",
          "updated_at": "2023-01-15T10:00:00"
        },
        "employer": {
          "id": 2,
          "firstname": "Jane",
          "lastname": "Doe",
          "email": "jane@techcorp.com",
          "profile_img": null
        }
      }
    }
    ```


<!-- ## Job Postings -->



---


### Create a New Job Listing

Allows a user to create a new job listing.

* Require Authentication: true
* Request
  * Method: `POST`
  * Route path: `/api/jobs/new`
  * Headers: 
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "title": "Backend Engineer",
      "description": "Develop and maintain RESTful APIs using Node.js.",
      "city": "New York",
      "state": "NY",
      "company_id": 3
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "job_listings": {
        "id": 5,
        "employer_id": 2,
        "company_id": 3,
        "title": "Backend Engineer",
        "description": "Develop and maintain RESTful APIs using Node.js.",
        "city": "New York",
        "state": "NY",
        "created_at": "2025-07-31T10:00:00",
        "updated_at": "2025-07-31T10:00:00"
      }
    }
    ```

* Error Response: Validation
  * Status Code: 400 – Bad Request
  * Body: 
    ```json
    {
      "message": "Validation error",
      "errors": {
        "title": "Title is required",
        "description": "Description is required",
        "city": "City is required",
        "state": "State is required",
        "company_id": "Company ID must be valid"
      }
    }
    ```




---


### Update an Existing Job Listing

Allows the user to update a job listing they created. Only the user who created the listing can update it.

* Require Authentication: true
* Request
  * Method: `PUT`
  * Route path: `/api/jobs/:jobId`
  * Headaers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "title": "Senior Backend Engineer",
      "description": "Lead API development and architecture decisions.",
      "city": "New York",
      "state": "NY"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "job_listings": {
        "id": 5,
        "employer_id": 2,
        "company_id": 3,
        "title": "Senior Backend Engineer",
        "description": "Lead API development and architecture decisions.",
        "city": "New York",
        "state": "NY",
        "created_at": "2025-07-01T09:30:00",
        "updated_at": "2025-07-31T11:00:00"
      }
    }
    ```

* Error Response: Unauthorized
  * Status Code: 403 – Forbidden
  * Body: 
    ```json
    {
      "message": "Forbidden: You are not the owner of this job listing"
    }
    ```
* Error Response: Validation
  * Status Code: 400 – Bad Request
  * Body: 
    ```json
    {
      "message": "Validation error",
      "errors": {
        "title": "Title is required"
      }
    }
    ```
* Error Response: Not Found
  * Status Code: 404
  * Body: 
    ```json
    {
      "message": "Job listing not found"
    }
    ```


---

### Delete a Job Listing

Allows the user to delete a job listing they created. Only the user who created the listing can delete it.

* Require Authentication: true  
* Request  
  * Method: `DELETE`  
  * Route path: `/api/jobs/:jobId`  

* Successful Response  
  * Status Code: 200  
  * Headers:
    * Content-Type: application/json  
  * Body:
    ```json
    {
      "message": "Job listing deleted successfully"
    }
    ```

* Error Response: Unauthorized  
  * Status Code: 403 – Forbidden  
  * Body:
    ```json
    {
      "message": "Forbidden: You are not the owner of this job listing"
    }
    ```

* Error Response: Not Found  
  * Status Code: 404  
  * Body:
    ```json
    {
      "message": "Job listing not found"
    }
    ```

---
### View created job listings

Allows the user to view the job listings they've created.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/jobs/created`

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "job_listings": [
        {
          "id": 5,
          "employer_id": 2,
          "company_id": 3,
          "title": "Backend Engineer",
          "description": "Develop and maintain RESTful APIs using Node.js.",
          "city": "New York",
          "state": "NY",
          "created_at": "2025-07-31T10:00:00",
          "updated_at": "2025-07-31T10:00:00"
        },
        {
          "id": 6,
          "employer_id": 2,
          "company_id": 3,
          "title": "Frontend Developer",
          "description": "Build client-facing web apps.",
          "city": "New York",
          "state": "NY",
          "created_at": "2025-06-15T09:00:00",
          "updated_at": "2025-06-15T09:00:00"
        }
      ]
    }
    ```

* Error Response: Validation
  * Status Code: 400 – Bad Request
  * Body: 
    ```json
    {
      "message": "Validation error",
      "errors": {
        "title": "Title is required",
        "description": "Description is required",
        "city": "City is required",
        "state": "State is required",
        "company_id": "Company ID must be valid"
      }
    }
    ```




---


# Applications

<!-- --- -->
### Apply to a job listing.

Creates a job application for the current user.

* Require Authentication: true
* Request
  * Method: `POST`
  * Route path: `/api/jobs/:jobId/apply`
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
      {
        "job_history_ids": [12, 14]  // IDs from the authenticated user's job history
      }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "application": {
        "id": 56,
        "user_id": 7,
        "job_listing_id": 1,
        "status": "applied",
        "created_at": "2025-08-04T13:00:00",
        "updated_at": "2025-08-04T13:00:00",
        "job_history": [
          {
            "id": 12,
            "employer": "OldTech Inc.",
            "city": "Austin",
            "state": "TX",
            "start_date": "2022-01-01T00:00:00",
            "end_date": "2024-01-01T00:00:00"
          },
          {
            "id": 14,
            "employer": "SoftWorks",
            "city": "Dallas",
            "state": "TX",
            "start_date": "2020-05-01T00:00:00",
            "end_date": "2021-12-01T00:00:00"
          }
        ]
      }
    }
    ```

* Error Response: Unauthorized
  * Status Code: 403 – Forbidden
  * Body: 
    ```json
    {
      "message": "Forbidden: You are not the owner of this job listing"
    }
    ```
* Error Response: Validation
  * Status Code: 400 – Bad Request
  * Body: 
    ```json
    {
      "message": "Validation error",
      "errors": {
        "title": "Title is required"
      }
    }
    ```
* Error Response: Not Found
  * Status Code: 404
  * Body: 
    ```json
    {
      "message": "Job listing not found"
    }
    ```

---


<!-- --- -->
### View submitted job applications.

Returns a list of all job applications submitted by the current user.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/applications`
  <!-- * Headers:
    * Content-Type: application/json
  * Body: 
  ```json
    {
      "job_history_ids": [12, 14]  // IDs from the authenticated user's job history
    }
  ``` -->

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "applications": [
        {
          "id": 56,
          "job_listing_id": 1,
          "status": "applied",
          "created_at": "2025-08-04T13:00:00",
          "updated_at": "2025-08-04T13:00:00",
          "job_listing": {
            "id": 1,
            "title": "Frontend Developer",
            "description": "Build and maintain React components for our client-facing web application.",
            "city": "San Francisco",
            "state": "CA",
            "created_at": "2025-07-01T09:30:00",
            "updated_at": "2025-07-01T09:30:00",
            "company": {
              "id": 3,
              "name": "TechCorp Inc.",
              "city": "San Francisco",
              "state": "CA",
              "website": "https://techcorp.com",
              "phone": 1234567890,
              "email": "contact@techcorp.com",
              "created_at": "2023-01-15T10:00:00",
              "updated_at": "2023-01-15T10:00:00"
            }
          }
        }
      ]
    }
    ```



---



<!-- --- -->
### Withdraw a job application.

Allows an authenticated user to delete (withdraw) their own submitted application.

* Require Authentication: true
* Request
  * Method: `DELETE`
  * Route path: `/api/applications/:applicationId`
  <!-- * Headers:
    * Content-Type: application/json
  * Body: 
  ```json
    {
      "job_history_ids": [12, 14]  // IDs from the authenticated user's job history
    }
  ``` -->

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Successfully deleted"
    }

    ```

* Error Response: Unauthorized  
  * Status Code: 403 – Forbidden  
  * Body:
    ```json
    {
      "message": "Forbidden: You are not the owner of this job listing"
    }
    ```

* Error Response: Not Found  
  * Status Code: 404  
  * Body:
    ```json
    {
      "message": "Job listing not found"
    }
    ```



---


<!-- --- -->
### View all applications submitted to users's job listings.

Returns all applications submitted to job listings owned by the user, along with applicant and job listing details.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/applications/employer`
  <!-- * Headers:
    * Content-Type: application/json
  * Body: 
  ```json
    {
      "job_history_ids": [12, 14]  // IDs from the authenticated user's job history
    }
  ``` -->

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "applications": [
        {
          "id": 201,
          "job_listing_id": 1,
          "status": "submitted",
          "created_at": "2025-08-01T11:00:00",
          "updated_at": "2025-08-01T11:00:00",
          "job_listing": {
            "id": 1,
            "title": "Frontend Developer",
            "city": "San Francisco",
            "state": "CA"
          },
          "applicant": {
            "id": 7,
            "firstname": "Alex",
            "lastname": "Johnson",
            "email": "alex.johnson@example.com",
            "city": "Los Angeles",
            "state": "CA",
            "title": "Software Engineer",
            "summary": "Experienced in React and modern web development."
          },
          "job_history": [
            {
              "id": 12,
              "employer": "WebWorks Inc.",
              "city": "Los Angeles",
              "state": "CA",
              "start_date": "2022-06-01T00:00:00",
              "end_date": "2024-05-01T00:00:00"
            }
          ]
        }
      ]
    }
    ```



---


<!-- --- -->
### View applicant profile and job history.

Returns detailed profile information and job history for a specific applicant who applied to a job listing.

* Require Authentication: true
* Request
  * Method: `GET`
  * Route path: `/api/users/:userId`
  <!-- * Headers:
    * Content-Type: application/json
  * Body: 
  ```json
    {
      "job_history_ids": [12, 14]  // IDs from the authenticated user's job history
    }
  ``` -->

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "applicant": {
        "id": 7,
        "firstname": "Alex",
        "lastname": "Johnson",
        "email": "alex.johnson@example.com",
        "city": "Los Angeles",
        "state": "CA",
        "title": "Software Engineer",
        "summary": "Experienced in full-stack web development with a focus on React and Node.js.",
        "profile_img": "https://example.com/profiles/alex.jpg"
      },
      "job_history": [
        {
          "id": 12,
          "employer": "WebWorks Inc.",
          "city": "Los Angeles",
          "state": "CA",
          "start_date": "2022-06-01T00:00:00",
          "end_date": "2024-05-01T00:00:00"
        },
        {
          "id": 14,
          "employer": "CodeCrafters",
          "city": "San Diego",
          "state": "CA",
          "start_date": "2020-03-01T00:00:00",
          "end_date": "2022-05-15T00:00:00"
        }
      ]
    }

    ```



---



<!-- --- -->
### Update the status of a job application.

Allows the user to update the status of an application submitted to one of their job listings.

* Require Authentication: true
* Request
  * Method: `PUT`
  * Route path: `/api/applications/:applicationId/status`
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "status": "shortlisted"
    }

    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "application": {
        "id": 201,
        "job_listing_id": 1,
        "status": "shortlisted",
        "updated_at": "2025-08-04T15:00:00"
      }
    }
    ```



---















