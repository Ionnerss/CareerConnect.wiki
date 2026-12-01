<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>System Architecture</span></h1><p style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>CareerConnect is a web application for job seekers and recruiters. Job seekers can manage their profiles and resumes, search for jobs, submit applications, and track their progress. Recruiters can manage postings, review applicants, compare candidates, and schedule interviews.</span></p><p style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>The system combines a Next.js application with Supabase services and external AI providers. Next.js handles the interface and server-side application logic. Supabase provides authentication, a PostgreSQL database, file storage, and real-time updates. External AI services support candidate comparison and job recommendations.</span></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Architecture Diagram</span></h2><blockquote style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><p><strong><span>Insert the architecture diagram here.</span></strong><span><span class="Apple-converted-space"> </span>Include the user’s browser, the Next.js application, Supabase Auth, PostgreSQL, Supabase Storage, Supabase Realtime, Jev through Vercel AI Gateway, and Groq. Show browser-side Supabase access as well as server-side access; AI requests originate from the server.</span></p></blockquote><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Technology Stack</span></h2><div style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><div><div>
Technology | Responsibility
-- | --
Next.js and React | Application pages, interactive components, server rendering, Server Actions, and API routes.
TypeScript | Type checking across the interface and application logic.
Tailwind CSS and shadcn/ui | Styling and reusable interface components.
Zod | Runtime validation of inputs and structured responses.
Supabase Auth | Registration, login, sessions, and optional authenticator-based multi-factor authentication.
PostgreSQL through Supabase | Persistent application data, relationships, constraints, access policies, functions, and triggers.
Supabase Storage | Uploaded resumes, cover letters, profile images, and project images.
Supabase Realtime | Subscriptions used to reflect application-status changes in the interface.
Jev through Vercel AI Gateway | Structured AI evaluations for candidate comparison and job matching.
Groq | Short explanations for recommended jobs.
Vitest and Testing Library | Tests for application logic and interface behaviour.
pgTAP | Database tests covering permissions, constraints, and database behaviour.
GitHub Actions | Automated checks and repository workflows.
npm | Dependency management and application scripts.

</div></div></div><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Current Architectural Limits</span></h2><p style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>For the documented<span class="Apple-converted-space"> </span></span><code dir="ltr">main</code><span><span class="Apple-converted-space"> </span>branch:</span></p><ul style="font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><span>Recommendation generation runs on demand. Scheduled background refresh and per-user request limits are not part of this version.</span></li><li><span>Candidate evaluations can become stale after profile changes; a forced rescore is available.</span></li><li><span>A time-based retention policy for old recommendation runs has not been implemented.</span></li><li><span>AI availability depends on provider credentials, connectivity, and service limits. Manual job search and application submission do not depend on AI.</span></li><li><span>Repository code describes the available implementation. Deployment configuration and applied database migrations determine which capabilities are active in a particular environment.</span></li></ul>System Architecture
CareerConnect is a web application for job seekers and recruiters. Job seekers can manage their profiles and resumes, search for jobs, submit applications, and track their progress. Recruiters can manage postings, review applicants, compare candidates, and schedule interviews.

The system combines a Next.js application with Supabase services and external AI providers. Next.js handles the interface and server-side application logic. Supabase provides authentication, a PostgreSQL database, file storage, and real-time updates. External AI services support candidate comparison and job recommendations.
Architecture Diagram
Insert the architecture diagram here. Include the user’s browser, the Next.js application, Supabase Auth, PostgreSQL, Supabase Storage, Supabase Realtime, Jev through Vercel AI Gateway, and Groq. Show browser-side Supabase access as well as server-side access; AI requests originate from the server.

Technology Stack
Technology	Responsibility
Next.js and React	Application pages, interactive components, server rendering, Server Actions, and API routes.
TypeScript	Type checking across the interface and application logic.
Tailwind CSS and shadcn/ui	Styling and reusable interface components.
Zod	Runtime validation of inputs and structured responses.
Supabase Auth	Registration, login, sessions, and optional authenticator-based multi-factor authentication.
PostgreSQL through Supabase	Persistent application data, relationships, constraints, access policies, functions, and triggers.
Supabase Storage	Uploaded resumes, cover letters, profile images, and project images.
Supabase Realtime	Subscriptions used to reflect application-status changes in the interface.
Jev through Vercel AI Gateway	Structured AI evaluations for candidate comparison and job matching.
Groq	Short explanations for recommended jobs.
Vitest and Testing Library	Tests for application logic and interface behaviour.
pgTAP	Database tests covering permissions, constraints, and database behaviour.
GitHub Actions	Automated checks and repository workflows.
npm	Dependency management and application scripts.


See the [application package configuration](https://github.com/Ionnerss/CareerConnect/blob/main/web/package.json) for dependencies and available commands.
Main Components
User Interface
The interface is built with React and organized through the Next.js App Router.

Pages cover authentication, dashboards, profiles, job search, applications, resume management, and recruiter workflows. Shared components provide reusable forms, navigation, dialogs, and feature-specific displays.

Server-rendered pages load data where appropriate. Client components handle interactions such as form input, filtering, uploads, and real-time updates.
Server-Side Application Logic
Next.js Server Actions and API routes handle operations that require server-side validation, authorization, or external services.

Their responsibilities include:
- Checking the current user and applicable MFA requirements.
- Validating submitted data.
- Checking roles and ownership for restricted operations.
- Reading and updating Supabase data.
- Calling AI providers with server-held credentials.
- Converting failures into results the interface can display.
Feature logic is grouped under web/src/lib/, including modules for jobs, profiles, resumes, recruiters, notifications, and recommendations.

The application uses both browser and server Supabase clients. Ordinary requests operate with the user’s session and remain subject to database access policies. A separate privileged client supports trusted recommendation persistence.
Database
PostgreSQL stores the application’s structured data.

Database migrations define tables, relationships, indexes, access policies, functions, and triggers. Database constraints enforce rules such as preventing duplicate applications for the same applicant and job.

Some business rules are enforced in both application code and the database. For example, application submission checks that a job is open and that the selected resume belongs to the applicant. Database checks remain the final safeguard if data changes while the request is being processed.
Authentication and Sessions
Supabase Auth manages user identities and sessions. Application profiles connect authenticated users to their CareerConnect data and role.

The request proxy refreshes or validates sessions and redirects unauthenticated users away from protected pages.

Users can enroll an authenticator for MFA. Once a verified factor is enrolled, protected operations require the appropriate second-factor verification. Users without an enrolled factor can continue using the application with their normal authenticated session.
File Storage
Supabase Storage holds uploaded files, while database records store their metadata and references.

Access depends on the file category and its storage policies. Resumes and cover letters have restricted access tied to ownership and application relationships. Recruiter access to submitted documents is controlled through the relevant job and application.

File storage and database storage have separate responsibilities: Storage holds the file contents, while PostgreSQL records which user, profile, or application the file belongs to.
AI Services
AI integrations run on the server.

Candidate comparison uses Jev through Vercel AI Gateway to evaluate applicants against recruiter-defined job requirements. The application processes the returned evaluations into scores and rankings. Low-confidence results are flagged for human review. Stored evaluations can be reused when the requirements match and the saved answers remain valid.

Job recommendations combine application-defined matching rules with AI evaluations:
1. Load the job seeker’s profile and eligible open jobs.
2. Score jobs using factors such as skills, desired role, work mode, experience, and location.
3. Send a shortlist to Jev for additional evaluation.
4. Combine the AI evaluation with the application’s score.
5. Use Groq to generate short explanations for the highest-ranked results.
6. Save the completed recommendation run and its results.
When individual AI evaluations fail, recommendation scoring can fall back to the application’s calculated scores. If summary generation fails, the interface uses explanations generated by application logic.

AI results support user decisions. They do not automatically submit applications or make hiring decisions.

Further details: [AI recommendations](https://github.com/Ionnerss/CareerConnect/blob/main/docs/ai-recommendations.md) and [candidate comparison](https://github.com/Ionnerss/CareerConnect/blob/main/docs/jev-setup.md).
Example Request Flow: Submitting a Job Application
This example follows an authenticated job seeker applying with an existing resume.
1. Open the application page.
   The server loads the job and checks whether the user has already applied. A closed job cannot receive a new application.
2. Choose a resume and submit.
   The interface sends the job ID and selected resume ID to the application’s Server Action.
3. Validate the request.
   The server validates the input format, verifies the user, and checks whether additional MFA verification is required. The applicant’s identity comes from the authenticated session.
4. Check the job and resume.
   The server confirms that the job is open and the resume belongs to the user and is not archived.
5. Insert the application.
   The server inserts the application through the user’s Supabase session. Database policies and constraints enforce access and submission rules, including duplicate prevention. New applications begin with the status In Progress.
6. Return the result.
   On success, the server returns the application ID and revalidates the dashboard and application-status pages. On failure, it returns a specific reason, such as an unavailable job, unavailable resume, or duplicate application.
7. Continue the recruitment workflow.
   The recruiter can review the application through their own posting. Subsequent status changes can generate notifications for the applicant.
Implementation: [submission logic](https://github.com/Ionnerss/CareerConnect/blob/main/web/src/lib/jobs/submit-application.ts) and [application Server Actions](https://github.com/Ionnerss/CareerConnect/blob/main/web/src/app/jobs/actions.ts).
Main Database Entities and Relationships
Entity	Purpose and relationships
auth.users	Supabase-managed user identities. A CareerConnect profile references the corresponding authentication user.
profiles	Core user information and role. Profiles connect users to postings, applications, resumes, and profile details.
profiles_public	A separate representation of selected profile information, distinct from the full account record.
Profile detail tables	Skills, education, experience, preferences, and projects associated with a profile. Projects can have related links and images.
job	Job postings. Each posting belongs to a recruiter and can receive multiple applications.
resumes	Resume metadata and storage references. Each resume belongs to a user and can be referenced by applications.
applications	Connects an applicant, a job, and a selected resume. Stores application status and an optional cover-letter reference.
job_requirements	Requirements associated with a posting and used for candidate evaluation.
candidate_evaluations	Saved candidate evaluation data associated with applications.
interviews	Interview details connected to an application, recruiter, and applicant.
notifications	Messages belonging to a recipient, with optional references to a job, application, or interview.
recommendation_runs	Records attempts to generate recommendations for a job seeker.
recommendation_results	Individual job recommendations belonging to a recommendation run.


The central relationship is the application: it connects a job seeker to a recruiter’s posting and the resume used to apply.

The migration history is the source of truth for the schema. Later migrations can change definitions and permissions introduced by earlier ones.

See [database migrations](https://github.com/Ionnerss/CareerConnect/tree/main/supabase/migrations).
Authentication, Authorization, and Data Access
Access control is enforced at several levels.
Boundary	Controls
Protected pages	Session checks and MFA redirects where required.
Server Actions and API routes	Input validation, identity checks, and applicable role, ownership, and MFA checks.
Database rows	Row-Level Security policies determine which records a user can access.
Database mutations	Column permissions, constraints, triggers, and database functions restrict permitted changes.
Stored files	Storage policies control access to uploaded objects.
External AI services	Provider credentials remain on the server; application code selects the data sent.


Job seekers access their own protected account data. Recruiter access to applicant information is tied to applications submitted to their postings.

The Supabase publishable key is used with session-based access policies. The service-role key has elevated privileges and bypasses Row-Level Security, so it is reserved for trusted server operations. Those operations must independently establish the correct user and permitted action.

AI payloads are built from selected profile and job fields. Dedicated fields such as applicant names, email addresses, and phone numbers are omitted from scoring inputs. Free-text descriptions should still be treated as potentially containing personal information.
Important Design Decisions
The following decisions explain how responsibilities are divided and the benefits of that structure.
Decision	Reason and tradeoff
Keep the interface and server logic in one Next.js application	Allows shared types and feature code without maintaining a separate backend application. Browser and server responsibilities still need clear boundaries.
Use Supabase for authentication, database, and storage	Provides connected services for the application’s core needs. Correct policy configuration remains essential.
Use a relational database	Fits the relationships between users, postings, applications, resumes, and interviews. Foreign keys and constraints help maintain consistency.
Enforce important rules in the database	Protects data even when requests bypass the normal interface or arrive concurrently. Application validation also provides clearer feedback.
Separate file contents from metadata	Keeps uploaded documents in Storage while allowing database records to track ownership and application references.
Call AI providers from the server	Keeps credentials out of browser code and centralizes input preparation, response validation, and failure handling.
Combine rule-based matching with AI evaluation	Provides a predictable starting score and fallback behaviour when an evaluation fails.
Persist recommendation runs and results	Allows saved results to be read without another AI request. Complete results are published together, and a failed attempt does not replace an earlier successful run.
Separate MFA enrollment from enforcement	Users can choose to enroll MFA; once enrolled, the system requires verification for protected access.


Repository Directory Map
Path	Contents
web/	Next.js application and application-level configuration.
web/src/app/	Pages, layouts, Server Actions, and API routes.
web/src/app/api/	HTTP endpoints for features such as recommendations, candidate comparison, and image operations.
web/src/components/	Shared and feature-specific React components.
web/src/lib/	Feature logic, data access, validation, authentication helpers, and AI integrations.
web/src/lib/supabase/	Browser, server, session, and privileged Supabase clients.
web/src/lib/validations/	Validation schemas.
web/src/proxy.ts	Entry point for request-level session handling.
web/src/**/*.test.ts and *.test.tsx	Tests stored alongside application code.
web/public/	Static assets.
web/scripts/	Supporting development and reporting scripts.
supabase/migrations/	Versioned database schema, permissions, policies, functions, and triggers.
supabase/tests/database/	Database tests.
supabase/config.toml	Local Supabase configuration.
docs/	Technical documentation for AI features and recommendation persistence.
Meeting Minutes/	Team meeting records organized by sprint.
AI_Log/	Records of AI assistance used during development.
.github/workflows/	Continuous integration and repository automation.
README.md	Project overview, workflow, and initial setup instructions.


Current Architectural Limits
For the documented main branch:
- Recommendation generation runs on demand. Scheduled background refresh and per-user request limits are not part of this version.
- Candidate evaluations can become stale after profile changes; a forced rescore is available.
- A time-based retention policy for old recommendation runs has not been implemented.
- AI availability depends on provider credentials, connectivity, and service limits. Manual job search and application submission do not depend on AI.
- Repository code describes the available implementation. Deployment configuration and applied database migrations determine which capabilities are active in a particular environment.