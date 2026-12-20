# JobTrack Pro

Track applications from first contact to offer, browse internship listings and compare a résumé with a job description. The tracker runs locally with Java 21, Spring Boot and SQLite. Only the résumé workshop needs a Gemini API key.

[Project walkthrough](https://teachmecodepleaz.github.io/#jobtrack-pro) · [Run locally](#run-locally) · [How it works](#how-it-works)

![Application dashboard and editor with sample data](https://raw.githubusercontent.com/TeachMeCodePleaz/TeachMeCodePleaz/main/jobs.jpg)

*Frontend demo with sample applications.*

## Run locally

Install JDK 21 and Maven. Check that `mvn -v` reports Java 21, then run the following commands.

```sh
git clone https://github.com/TeachMeCodePleaz/JobTrack-Pro.git
cd JobTrack-Pro
mvn spring-boot:run
```

1. Open [the sign-in page](http://localhost:8080/). Choose **Create Account** with test credentials and sign in.
2. Add a sample application, change its status and reload the dashboard to check that the update persists.
3. Open the market view to see listings grouped by employer. This view depends on GitHub access and the format of the upstream internship table.

The application initializes tables in `jobtrack_pro.db` in the working directory. The repository includes a database file, so use a disposable checkout and sample records. Keep local changes to the database out of commits.

## How it works

### Scheduled listing refresh

Every 30 seconds, [GitHubApiMonitor](src/main/java/com/jobtrack/service/GitHubApiMonitor.java) submits three requests to a fixed thread pool for the `dev`, `main` and `master` branches of [SimplifyJobs’ Summer 2026 list](https://github.com/SimplifyJobs/Summer2026-Internships).

The requests run concurrently. The monitor joins the futures in branch order and selects the first non-null response. This preserves branch priority, though a slow earlier branch can delay the refresh. The parser reads HTML table rows and keeps up to 50 distinct company and role pairs. Counts describe that sample from a single recruiting season.

### Application storage

[ApplicationDao](src/main/java/com/jobtrack/dao/ApplicationDao.java) uses parameterized JDBC statements. [DatabaseExecutor](src/main/java/com/jobtrack/db/DatabaseExecutor.java) queues writes on a single thread, separate from the listing fetchers. Account registration uses BCrypt for password hashing.

### Optional résumé workshop

Open [AI Workshop](http://localhost:8080/workshop.html) and supply your own Gemini API key for the session. Use a fictional résumé and job description. The backend sends the submitted text to Google’s Gemini API. Keep keys out of source control, logs and screenshots.

[AiService](src/main/java/com/jobtrack/service/AiService.java) calls Gemini 2.5 Flash and uses Jackson to parse structured feedback. Try extracting requirements from a job description, then compare them with the sample résumé to identify missing skills. Results depend on model availability and API access.

## API guide

| Route | Purpose |
| --- | --- |
| `/api/auth/register` and `/api/auth/login` | Create an account and sign in |
| `/api/applications` | Manage application records |
| `/api/system/live-market` | Read the latest listing sample |
| `/api/system/analytics` | Retrieve employer statistics |
| `/api/workshop/analyze-jd` | Extract job requirements |
| `/api/workshop/match-resume` | Compare a résumé with a role |
