# Feature Descriptions

## User Registration and Profiles

Users can register as job seekers or recruiters, sign in securely, and manage their profile information.

## Resume Management

Job seekers can upload, view, and manage resumes. A saved resume can be selected when applying to a job posting.

## Job Browsing and Search

Job seekers can browse available job postings and view complete job details. The search box matches a keyword in the job title, company, description or skills, and the results can be filtered by location and by job type (the job category). The page shows the number of results, keeps the search words after searching, shows a "no jobs found" message, and has a "Clear filters" link. Jobs the seeker already applied to are not shown.

## Job Applications

A job seeker can apply to a job posting by selecting a resume. Some job postings may also require a cover letter.

After submitting an application, the system confirms that the application was successfully submitted.

## Application Tracking and History

Job seekers can view all current and past applications from the **My Applications** page.

Each application follows a status lifecycle:

- Applied
- Under Review
- Interview
- Offered
- Rejected

The application history keeps track of ongoing and completed applications.

## Recruiter Dashboard

Recruiters have a dashboard to manage their job postings and applicants in one place.

Recruiters can:

- Create job postings
- Edit job postings
- Archive expired job postings
- View applications for each job posting
- Review applicant details
- Update an applicant's application status
- Filter applications by status or date

## Saved Jobs

Job seekers can save job postings they are interested in and view them later from the **Saved Jobs** page.

## Notifications

The system provides notifications and reminders related to job applications and deadlines.

## AI-Enhanced Features: AI Cover Letter (Feature 10)

On the apply page, a job seeker can let the AI draft a cover letter for the job.

- **Write with AI:** the seeker chooses one of their resumes and clicks "Write with AI". The server reads the text of that resume (Apache PDFBox), combines it with the job posting and the seeker's profile, and asks the AI (Groq, model `openai/gpt-oss-20b`) for a draft. "Generating..." is shown while it works.
- **Edit before sending:** the draft appears in the cover letter box, where the seeker can change it or write their own letter instead.
- **Convert to PDF:** for jobs that require a cover letter, "Convert to PDF" turns the text into a PDF (OpenPDF) with the applicant's name, contact details and the date, and attaches it to the upload field. If the letter is edited afterwards, the old PDF is removed so a stale letter is never sent. The seeker can also upload their own PDF or DOCX instead.
- **Safety rules:** only the seeker's own resume can be read; the prompt tells the AI not to invent experience, and when no resume is available it writes a short general letter; the API key is read from an environment variable and never stored in the code.
- **Failure handling:** if the AI is unavailable, the request is retried, then the seeker sees "Could not generate a letter. Please try again." and can still apply. A job that does not exist or a profile without a name also gives a clear message.
- **Testing:** unit tests in `CoverLetterControllerTest`, `CoverLetterPdfServiceTest`, `ResumeTextServiceTest` and `CoverLetterPromptBuilderTest`, plus acceptance tests 10.1-1 to 10.5-2 linked to user stories 10.1 to 10.5.

## Testing and Quality Assurance

The project uses:

- Unit tests for individual components and business rules
- Acceptance tests for user-story behavior
- GitHub Actions CI to run tests automatically after pushes and pull requests
- PMD static analysis to identify code-quality and maintainability issues
