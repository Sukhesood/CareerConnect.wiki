# Architecture

## Architectural Style

CareerConnect uses a layered architecture based on the Model-View-Controller (MVC) pattern.

The application is organized into separate layers so that each part has a clear responsibility. This improves maintainability, testing, and future development.

## MVC Pattern

### Model

The Model represents the application data.

Examples include:

- Users
- Resumes
- Job postings
- Job applications
- Application summaries
- Saved jobs
- Notifications

The model stores and represents the information used by the application.

### View

The View is the user interface shown in the browser.

CareerConnect uses Thymeleaf HTML templates for its views. These pages allow job seekers and recruiters to browse jobs, apply, manage resumes, track applications, and manage job postings.

View files are located in:

`career_connect_app/src/main/resources/templates`

Static files such as CSS and images are located in:

`career_connect_app/src/main/resources/static`

### Controller

Controllers receive requests from users and decide which service or page should be used.

For example, controllers handle actions such as:

- Browsing job postings
- Applying to a job
- Viewing application history
- Updating an application status
- Creating or archiving a job posting
- Downloading an applicant resume

Controllers connect the views with the service layer.

## Layered Design

### Service Layer

The Service Layer contains the main business logic of the application.

It handles:

- Validation rules
- Authorization checks
- Job-application logic
- Resume management
- Job-posting management
- Application-status updates
- Notifications

The service layer keeps business rules separate from controllers and database code.

### Repository Layer

The Repository Layer communicates with the MySQL database.

Repositories are responsible for saving, retrieving, updating, and searching for application data.

For example, repositories retrieve users, job postings, applications, and resumes from the database.

## Request Flow

A typical request follows this flow:

1. A user interacts with a Thymeleaf HTML page.
2. The request is sent to a Controller.
3. The Controller calls the appropriate Service.
4. The Service applies business rules, validation, and authorization.
5. The Service uses a Repository to access the database.
6. The result is returned to the Controller.
7. The Controller returns the correct View to the user.

This means the user interface does not directly access the database.

## Technologies Used

- Java
- Spring Boot
- Spring MVC
- Thymeleaf
- MySQL
- Maven
- HTML and CSS
- Git and GitHub
- GitHub Actions CI
- PMD static analysis

## Repository Structure

`career_connect_app/src/main/java` contains the backend Java code.

- `controller` contains request-handling code.
- `model` contains application data models.
- `repository` contains database-access code.
- `service` contains business logic and validation.

`career_connect_app/src/main/resources/templates` contains Thymeleaf HTML pages.

`career_connect_app/src/main/resources/static` contains CSS, images, and other static files.

`career_connect_app/src/test/java` contains unit and regression tests.

`.github/workflows/ci.yml` contains the GitHub Actions CI workflow.

## Quality Assurance

GitHub Actions automatically runs the Maven test suite and build process after pushes and pull requests.

PMD static analysis is configured through Maven and checks the Java source code for code-quality and maintainability issues. The PMD report is uploaded as an artifact in GitHub Actions.