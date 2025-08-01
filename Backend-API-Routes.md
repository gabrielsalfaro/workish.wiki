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
      "job_postings": [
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
            "role": "employer",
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
      "job_postings": [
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
            "role": "employer",
            "profile_img": null
          }
        }
      ]
    }
    ```


---


### Get detailed information about a specific job

Returns full job posting details by job ID.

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
      "job_posting": {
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
          "role": "employer",
          "profile_img": null
        }
      }
    }
    ```


<!-- ## Job Postings -->



---


### Create a New Job Listing

Allows an employer to create and post a new job listing.

* Require Authentication: true
* Required Role: employer
* Request
  * Method: `POST`
  * Route path: `/api/jobs`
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
      "job_posting": {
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

Allows an employer to update a job listing they created.
Only the employer who created the listing can update it.

* Require Authentication: true
* Required Role: employer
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
      "job_posting": {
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

Allows an employer to delete a job listing they created.  
Only the employer who created the listing can delete it.

* Require Authentication: true  
* Required Role: employer  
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


### View created job listings

Allows an employer to view the job listings they've created.

* Require Authentication: true
* Required Role: employer
* Request
  * Method: `POST`
  * Route path: `/api/jobs`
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
      "job_posting": {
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


# Applications


















