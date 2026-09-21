# System Architecture 

## Feature List

### Priority Levels

- **Must Have**: Required for the core system to function.
- **Should Have**: Important, but not required for the minimum viable product.
- **Could Have**: Useful enhancement if time permits.
- **Won't Have**: Out of scope for the current version.

### Feature Matrix

| ID | Feature | Description | Priority | Primary User |
|---|---|---|---|---|
| F-01 | User Authentication | A base level of authentication should be established letting users sign in as a student, supervisor, or admin. True authentication will not be the focus of the MVP; however, users must be able to assume the aforementioned roles in order to properly use the interface. The landing page will let users either sign in or create an account. Creating an account (for now) will allow users to pick their roles rather than have them assumed through Microsoft. Authentication will use a cloud database (likely Supabase). | Must Have | All Users |
| F-02 | Application Database | Refer to [Database Design](#database-design). | Must Have | N/A |
| F-03 | Supervisor Profile | A details page containing supervisor metadata and project information. The metadata will contain: Supervisor Name, Supervisor Contact Information, Topic Interests, External URL, and an About Me. The project information will have all the relevant details about the supervisor's projects (same as shown in the project table). Supervisors will also have the ability to add, edit, or delete projects from here. Students will have a read-only version of this page, where they can take actions to apply to projects or reach out to professors directly. | Must Have | Supervisors |
| F-04 | Supervisor Inquiry Status | Allows supervisors to toggle whether they are accepting inquiries. Supervisors can set this on their details page. Any professors who are not accepting inquiries will have their information greyed out on the supervisor and/or project tables. | Should Have | Students |
| F-05 | Project Creation | A wizard/form where supervisors can create new project postings. The form will contain the same project information as described in the project table. | Must Have | Supervisors |
| F-06 | Project Edit | A wizard/form where supervisors can edit their existing project postings. Supervisors can edit all project information here. | Must Have | Supervisors |
| F-07 | Change Project Status | An inline drop-down list on the supervisor details page where supervisors can update/change the status of their projects (i.e. available, unavailable, etc.). | Could Have | Supervisors |
| F-08 | Project Browsing | A table with the following columns: Project Name, Project Description, Date Posted, Professor Name/Details, External URL (optional), Availability, and Topic Tags. This is where students will go to see posted projects and take actions towards applying for them. | Must Have | Students |
| F-09 | Project Searching/Filtering | A toolbar where users can search by Project Name and Professor Name. Users can also filter the projects by Date Posted, Availability, and Topic Tags. | Should Have | Students |
| F-10 | Project/Supervisor Inquiry | Allows students to contact supervisors through a form. Students can include a message, and the form may be linked to a specific project or submitted as a general inquiry. | Must Have | Students |
| F-11 | File Attachments | Allows students to attach supporting documents, such as a CV or transcript, when submitting a project application or contacting a supervisor. | Could Have | Students |
| F-12 | Student Inquiries | A table containing the supervisors and their projects that a student has inquired about. After sending an inquiry, this table is automatically updated to the current list of inquiries. This feature could also contain functionality to remove or disable projects from the project table when they have already been inquired about. | Could Have | Students |
| F-13 | Data Exports | An export feature allowing users (likely just the Admin) to download the projects and professor data as a spreadsheet (.xlsx/.csv). | Could Have | Admin |

# Database Design

# API Design

## Overview

The API provides the interface between the frontend application and backend services.

* Base route: `/api/v1`

* General request flow: `Client -> Controller -> Service/ Orchestration -> Data Access/ External Services`

## Architecture

### Controllers
Controllers are the entry point for API endpoints.

Responsibilities:
* receive HTTP requests
* read route/query/body parameters
* perform basic request validation
* call the appropriate service or orchestration
* return the HTTP response

Controllers should remain thin and not contain complex business logic. 

Example:

`POST /projects/create -> ProjectController -> ProjectService`

### Services

Services handle logic for a single application domain/ resource.

Typical responsibilities:
* CRUD operations
* domain-specific validation
* reading/ writing data
* enforcing resource related rules

Examples:
```
ProjectService
SupervisorService
InquiryService
UserService
```

As a general rule: **services should not call other services**.

### Orchestrations

Orchestrations handle workflows involving multiple services.

Example:

```
POST inquiries/create
         ↓
 InquiryController
         ↓
InquiryOrchestration
         ↓
  InquiryService
  ProjectService
 SupervisorService
   EmailService

```

General rule: **controllers handle HTTP, services handle one domain, and orchestrations coordinate multiple services.**

## Endpoint Conversations 

## Resource Groups

## Request and Response Conventions 

## Error Handling

## Transaction/ Failure Handling

## External Integrations

## 


# Authentication