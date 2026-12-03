# Setup Instructions

This page explains how to download, configure, run, test, and validate the CareerConnect application.

## 1. Prerequisites

Install:

- Git
- Java Development Kit (JDK) 21
- Maven
- MySQL Server
- IntelliJ IDEA, Eclipse, or VS Code
- A web browser

> GitHub Actions CI uses Java 21. Team members using Java 25 locally should keep their code compatible with Java 21.

## 2. Clone the Repository

Run: `git clone https://github.com/Sukhesood/CareerConnect.git`

Then run: `cd CareerConnect`

## 3. Open the Application

The Spring Boot application is located in `career_connect_app`.

Open `career_connect_app` in your IDE, or enter it in the terminal by running: `cd career_connect_app`

## 4. Verify Java and Maven

Run: `java -version`

Run: `mvn -version`

The project CI pipeline uses Java 21.

## 5. Configure MySQL

1. Start MySQL.
2. Create the project database if it does not already exist.
3. Open `src/main/resources/application.properties`.
4. Set the local MySQL connection information.

Example format:

`spring.datasource.url=jdbc:mysql://localhost:3306/careerconnect`

`spring.datasource.username=YOUR_MYSQL_USERNAME`

`spring.datasource.password=YOUR_MYSQL_PASSWORD`

Use the database name and credentials required by the project configuration.

## 5.1 Configure the AI Cover Letter (optional)

The AI cover letter uses the Groq API. Without a key, the application still runs and "Write with AI" shows a placeholder letter.

1. Create a free API key at https://console.groq.com (API Keys).
2. Save it in an environment variable named `GROQ_API_KEY`:
   - Windows: search "Edit environment variables for your account", add a **User** variable `GROQ_API_KEY` with the key as its value.
   - macOS / Linux: run `export GROQ_API_KEY=your_key` (add it to `~/.zshrc` or `~/.bashrc` to keep it).
3. Fully close and reopen your IDE (and its terminal) so it can see the new variable, then run the application.

Never put the key in `application.properties` or anywhere else in the repository.

## 6. Run the Application

From the `career_connect_app` folder, run: `mvn spring-boot:run`

Then open: `http://localhost:8080`

## 7. Run Unit Tests

Run: `mvn test`

Test files are located in `src/test/java`.

Unit tests validate individual components, business rules, validation rules, and authorization behavior.

## 8. Build and Verify the Application

Run: `mvn verify`

This compiles, tests, and verifies the application.

## 9. Continuous Integration

GitHub Actions automatically runs when changes are pushed or included in a pull request.

The workflow file is `.github/workflows/ci.yml`.

The CI pipeline:

1. Checks out the repository.
2. Sets up Java 21.
3. Runs Maven tests.
4. Builds and verifies the application.
5. Runs PMD static analysis.
6. Uploads the PMD report as an artifact.

To view CI results:

1. Open the GitHub repository.
2. Click **Actions**.
3. Open the newest workflow run.
4. Confirm the green check mark.
5. Open **Build and test** to view the test, build, and PMD steps.

## 10. Static Analysis

The project uses PMD to identify code-quality and maintainability issues.

PMD runs through Maven and GitHub Actions. The PMD report is available as an artifact in the completed GitHub Actions workflow.

## 11. Repository Structure

career_connect_app/

- `src/main/java` — backend Java code: controllers, models, repositories, and services
- `src/main/resources/templates` — Thymeleaf HTML pages
- `src/main/resources/static` — CSS, images, and static files
- `src/test/java` — unit and regression tests
- `pom.xml` — Maven configuration
- `Documentation` — project documentation
- `Meeting_minutes` — team meeting minutes
- `AI_Logs` — individual AI usage logs
- `.github/workflows` — GitHub Actions CI workflow

## 12. Common Problems

### Java version error

Run: `java -version`

Make sure Java 21 is installed and selected in the IDE or terminal.

### Maven command not found

Run: `mvn -version`

Install Maven and add it to the system PATH.

### Database connection error

Check that:

- MySQL is running.
- The database exists.
- The username and password are correct.
- The database URL uses the correct port, usually `3306`.

### Application does not open

Check the terminal or IDE output for errors. When Spring Boot starts successfully, open `http://localhost:8080`.