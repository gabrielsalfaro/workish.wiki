# Example Redux State

```json
    {
    session: {
        user: {
        id: 1,
        username: "jobSeeker42",
        email: "jobseeker@example.com",
        }
    },

    users: {
        1: {
        id: 1,
        username: "jobSeeker42",
        email: "jobseeker@example.com",
        firstname: "Jordan",
        lastname: "Smith",
        profile_img: "https://example.com/jordan.png",
        city: "Chicago",
        state: "IL",
        title: "Frontend Developer",
        summary: "Passionate about building performant web apps.",
        company_id: null
        },
        2: {
        id: 2,
        username: "employerJane",
        email: "jane@techcorp.com",
        firstname: "Jane",
        lastname: "Doe",
        profile_img: null,
        city: "San Francisco",
        state: "CA",
        title: "Hiring Manager",
        summary: null,
        company_id: 3
        }
    },

    companies: {
        3: {
        id: 3,
        name: "TechCorp Inc.",
        city: "San Francisco",
        state: "CA",
        website: "https://techcorp.com",
        phone: 1234567890,
        email: "contact@techcorp.com",
        created_at: "2023-01-15 10:00:00",
        updated_at: "2023-01-15 10:00:00"
        }
    },

    jobListings: {
        1: {
        id: 1,
        employer_id: 2,
        company_id: 3,
        title: "Frontend Developer",
        description: "Build and maintain React components.",
        city: "San Francisco",
        state: "CA",
        created_at: "2025-07-01 09:30:00",
        updated_at: "2025-07-01 09:30:00",
        application_ids: [1001]
        }
    },

    jobApplications: {
        1001: {
        id: 1001,
        user_id: 1,
        job_listing_id: 1,
        status: "submitted",
        created_at: "2025-08-01 11:00:00",
        updated_at: "2025-08-01 11:00:00",
        job_history_ids: [5001, 5002]
        }
    },

    jobHistories: {
        5001: {
        id: 5001,
        user_id: 1,
        employer: "WebWorks Inc.",
        city: "Chicago",
        state: "IL",
        start_date: "2022-01-01 00:00:00",
        end_date: "2023-12-31 00:00:00",
        created_at: "2024-01-01 00:00:00",
        updated_at: "2024-01-01 00:00:00"
        },
        5002: {
        id: 5002,
        user_id: 1,
        employer: "CodeLabs",
        city: "Chicago",
        state: "IL",
        start_date: "2020-06-01 00:00:00",
        end_date: "2021-12-01 00:00:00",
        created_at: "2022-01-01 00:00:00",
        updated_at: "2022-01-01 00:00:00"
        }
    },

    watchlist: {
        1: {
        id: 1,
        user_id: 1,
        job_listing_id: 1,
        created_at: "2025-08-02 10:00:00",
        updated_at: "2025-08-02 10:00:00"
        }
    }
    }
```