# Architecture

CareerConnect follows the Model-View-Controller (MVC) architecture.

## Layers

- **Model:** Represents application data such as users, job postings, applications, resumes, and saved jobs.
- **Repository:** Communicates with the MySQL database.
- **Service:** Contains business rules and validation logic.
- **Controller:** Handles requests between the user interface and services.
- **View:** Thymeleaf HTML templates shown in the browser.

## Technologies

- Java
- Spring Boot
- Spring MVC
- Thymeleaf
- MySQL
- Maven
- HTML and CSS
- GitHub Actions
- PMD static analysis

## Repository Structure

```text
career_connect_app/
├── src/main/java/          # Java backend: controllers, models, services, repositories
├── src/main/resources/
│   ├── templates/          # Thymeleaf HTML pages
│   └── static/             # CSS, images, and other static files
├── src/test/java/          # Unit and regression tests
└── pom.xml                 # Maven dependencies and build configuration