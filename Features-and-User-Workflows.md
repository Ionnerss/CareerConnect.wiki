# Features and User Workflows

CareerConnect helps job seekers manage their profiles, find opportunities, submit applications, and follow their progress. Recruiters can manage postings, review applicants, compare candidates, and arrange interviews.

> **Scope:** Reviewed on December 1, 2026 against the `dev` branch at [`32bde15`](https://github.com/Ionnerss/CareerConnect/tree/32bde15057312051c69432e08378297b23ee3c5c). “Implemented” describes functionality present in this source snapshot; it does not certify a live deployment or a completed acceptance test. Routes below are paths within the running application.

## Feature status

- **Implemented:** The workflow is present in the reviewed source.
- **Partial:** Some functionality is present, but an assignment requirement or operational dependency remains.
- **Not verified:** The reviewed source does not establish a complete workflow. This does not imply that the team formally deferred the feature.

| Area | Status | Current scope and relevant user stories |
| --- | --- | --- |
| Registration, login, and sessions | Implemented | Separate job-seeker and recruiter entry points, authenticated access, and optional authenticator-based two-factor authentication. [Registration #7](https://github.com/Ionnerss/CareerConnect/issues/7), [Login #18](https://github.com/Ionnerss/CareerConnect/issues/18), [2FA #50](https://github.com/Ionnerss/CareerConnect/issues/50). |
| Job-seeker profile | Implemented | Personal details, skills, education, experience, projects, and job preferences. [Profile #20](https://github.com/Ionnerss/CareerConnect/issues/20). |
| Recruiter profile | Partial | Account page displays name, email, and role, with links to postings and security. It is not a full company-profile editor. |
| Resume management | Implemented | Multiple saved resumes, preview, download, rename, replacement, archive/unarchive, and deletion. [Resume upload #19](https://github.com/Ionnerss/CareerConnect/issues/19), [Multiple resumes #54](https://github.com/Ionnerss/CareerConnect/issues/54). |
| Search and posting details | Partial against guideline wording | Search and filters for location, salary, experience, and job type are implemented. A separate industry/category filter was not verified. [Search #21](https://github.com/Ionnerss/CareerConnect/issues/21), [Filters #22](https://github.com/Ionnerss/CareerConnect/issues/22). |
| Application submission and confirmation | Implemented | Saved resume selection, optional PDF cover letter, review/confirmation, and submission feedback. [Applications #23](https://github.com/Ionnerss/CareerConnect/issues/23). |
| Application tracking and history | Partial against guideline wording | Four stored statuses; Applied and Under Review are not separate stages. Application lists and submission history are implemented. [Tracking #24](https://github.com/Ionnerss/CareerConnect/issues/24), [Analytics #254](https://github.com/Ionnerss/CareerConnect/issues/254). |
| Recruiter posting management | Implemented with terminology difference | Create, edit, close, and reopen postings. Closing is the available equivalent of withdrawing a posting; there is no separate Archive state in the reviewed posting controls. [Create jobs #51](https://github.com/Ionnerss/CareerConnect/issues/51), [Posting management #253](https://github.com/Ionnerss/CareerConnect/issues/253). |
| Applicant review and status changes | Implemented | Review applicant documents, search/filter/sort candidates, and update their status. [Candidates #52](https://github.com/Ionnerss/CareerConnect/issues/52). |
| In-app notifications | Implemented | Job-seeker updates and recruiter notifications, with read/unread controls. [Notifications #26](https://github.com/Ionnerss/CareerConnect/issues/26). |
| Deadline reminders | Partial / delivery not verified | Notification UI supports a deadline category, and interviews can have response deadlines. A scheduled reminder-delivery workflow was not established by this review. |
| Application analytics | Implemented | Status totals, submissions over time, and recent application history. [Analytics #254](https://github.com/Ionnerss/CareerConnect/issues/254). |
| Interview management | Implemented | Recruiter invitations, rescheduling/cancellation, and job-seeker acceptance/decline. [Interviews #259](https://github.com/Ionnerss/CareerConnect/issues/259). |
| AI candidate comparison | Implemented; provider configuration required | Weighted requirements, ranked candidate comparisons, and low-confidence review flags. [Candidate comparison #163](https://github.com/Ionnerss/CareerConnect/issues/163). |
| AI job recommendations | Implemented; provider configuration required | Ranked jobs, explanations, saved results, and manual refresh. [AI discovery #195](https://github.com/Ionnerss/CareerConnect/issues/195). |
| Automatic recommendation refresh | Partial operationally | Refresh processing, caching, and controls exist; automatic execution requires deployment configuration and verification. [Refresh #201](https://github.com/Ionnerss/CareerConnect/issues/201). |
| Saved jobs, messaging, AI cover-letter generation, and optional AI application drafts | Not verified | Do not present these as completed based only on their issue descriptions. [Saved jobs #25](https://github.com/Ionnerss/CareerConnect/issues/25), [Messaging #61](https://github.com/Ionnerss/CareerConnect/issues/61), [AI cover letters #55](https://github.com/Ionnerss/CareerConnect/issues/55), [Optional drafts #205](https://github.com/Ionnerss/CareerConnect/issues/205). |

## 1. Accounts and profiles

### Register and sign in

**User need:** Access the correct workspace and keep personal application information associated with an account.

**Where:** `/auth/signup`, `/auth/login`, and `/account/security`.

1. Choose the job-seeker or recruiter account option.
2. Enter the required registration details.
3. Complete any email-confirmation step required by the account flow.
4. Sign in with the account credentials.
5. If two-factor authentication is enabled, complete the authenticator challenge when requested.

**Expected result:** The user can access the appropriate authenticated workflows. When an enabled second factor requires verification, protected actions require that verification.

Recruiter registration is restricted to Concordia email addresses in the current implementation. Two-factor authentication is optional; the presence of an MFA guard does not mean every user must enroll.

### Maintain a job-seeker profile

**User need:** Keep qualifications and preferences available for applications and matching.

**Where:** `/profile`.

1. Open the profile editor.
2. Update personal information and add relevant skills, education, experience, and projects.
3. Set job preferences.
4. Save the changes.

**Expected result:** Saved information is available for later profile imports and recommendation inputs. A more complete profile gives matching features more evidence to work with.

### View a recruiter account

**User need:** Confirm the signed-in identity and reach recruiter tools.

**Where:** `/recruiter/account`.

1. Open the account page.
2. Review the displayed name, email, and recruiter role.
3. Follow the links to job postings or security settings.

**Expected result:** The recruiter can identify the active account and navigate to its tools.

**Limitation:** This page displays account details. It does not provide the job seeker's qualifications editor or a complete editable company profile.

## 2. Resumes and application documents

**User need:** Maintain different resumes and select the appropriate document for each application.

**Where:** `/upload-resume`, also accessible through profile management.

1. Upload a resume.
2. Use the document menu to preview, download, rename, or replace it.
3. Archive documents that should be kept but are no longer actively used; unarchive them when needed.
4. Use deletion when a document should be removed, subject to the application's validation.
5. Select a saved resume when applying for a job.

**Expected result:** The seeker can manage multiple resume versions and choose a saved resume for an application.

The application form separately supports an optional PDF cover letter, with a 5 MB size check. Uploading a cover letter is not AI cover-letter generation.

**Submission detail:** Cover-letter attachment occurs after the application is created. If attachment fails, the form can still report a successful application and offer **Retry cover letter upload**. Check the attachment message as well as the application confirmation.

## 3. Job search and applications

### Find and inspect a job

**User need:** Narrow the available opportunities to relevant positions.

**Where:** `/jobs`.

1. Enter a search query.
2. Apply location, salary, experience-level, and job-type filters as needed.
3. Select a result to inspect its details.
4. Review the employer, location, description, and available job information.
5. Choose the application action to continue.

**Expected result:** The user can inspect a posting before deciding whether to apply.

**Category distinction:** The current job-type choices include Full-time, Part-time, Contract, and Internship. These are employment types; they should not be described as an implemented industry/category taxonomy.

### Submit an application

**User need:** Send an application with the appropriate qualifications and documents.

**Where:** `/jobs/<jobId>/apply`.

1. Open the application from a posting.
2. Import saved profile details or enter information manually.
3. Select a saved resume.
4. Optionally attach a PDF cover letter.
5. Choose **Continue to confirmation**.
6. Review the confirmation and choose **Confirm submission**.
7. Check the success message and any separate cover-letter attachment result.

**Expected result:** The application is recorded and can be viewed at `/application-status`.

Closed postings are not valid application targets. If the form cannot confirm the submission result, check **My Applications** before retrying.

### Track applications and view history

**User need:** See which opportunities have been applied to and their current progress.

**Where:** `/application-status` and `/application-status/analytics`.

1. Open the application list.
2. Search by job title or company.
3. Filter using All, In Progress, Interviews, Offers, or Rejected.
4. Review the displayed application information and status.
5. Open analytics for submission activity and recent history.

**Expected result:** The seeker can follow submitted applications without maintaining a separate list.

Application history here means submitted applications and their current information. It should not be presented as a complete audit log of every status transition.

### Mapping the assignment statuses to the application

| Assignment status | Stored / recruiter status | Job-seeker presentation | Interpretation |
| --- | --- | --- | --- |
| Applied | `In Progress` | In Progress; included in Pending analytics | Covers the initial submitted stage. |
| Under Review | No separate status | Remains In Progress | The current implementation does not distinguish review from initial submission. |
| Interview | `Interview` | Interview / Interviews | Application has reached the interview stage. |
| Offered | `Accepted` | Offer / Offers in dashboard and analytics presentation | Used as the offer category; it is not a separate record of the seeker accepting an offer. |
| Rejected | `Rejected` | Rejected | Application is marked unsuccessful. |

**Known gap:** The assignment lists five stages, while the recruiter status selector contains four. Mapping two stages to In Progress explains the current implementation; it does not establish separate Applied and Under Review support.

Source: [Recruiter status selector](https://github.com/Ionnerss/CareerConnect/blob/32bde15057312051c69432e08378297b23ee3c5c/web/src/components/recruiter/select-applicant-status.tsx) and [dashboard status mapping](https://github.com/Ionnerss/CareerConnect/blob/32bde15057312051c69432e08378297b23ee3c5c/web/src/lib/dashboard/summary.ts).

## 4. Recruiter workflows

### Create and manage postings

**User need:** Publish opportunities and maintain their availability.

**Where:** `/recruiter/jobs`, `/recruiter/jobs/new`, and `/recruiter/jobs/<jobId>/edit`.

1. Open the posting dashboard and create a job.
2. Complete the posting fields and save.
3. Find existing postings using search, status filters, or sorting.
4. Edit a posting when its details change.
5. Close it when it should stop accepting applications.
6. Reopen it if recruitment resumes.

**Expected result:** The recruiter manages postings from one page, including their open/closed status and applicant counts.

**Archiving terminology:** The visible actions are Close/Reopen, and the filters are All jobs/Open/Closed. Explain this behavior when demonstrating the assignment's archiving requirement.

### Review applicants and update statuses

**User need:** Review relevant candidates and communicate progress through the application status.

**Where:** `/recruiter/jobs/<jobId>/applicants`.

1. Open the applicants for a posting.
2. Search by applicant name or filter by status.
3. Use the advanced application-date filters when needed.
4. Sort by most recent, oldest first, or best skill match.
5. Review the available applicant information and documents.
6. Select In Progress, Interview, Accepted, or Rejected.

**Expected result:** The recruiter can organize and review applicants for their posting and save status changes.

The regular **Best match** sort uses the available skill-match percentage. It should not be confused with the separate AI candidate-comparison action.

### Arrange and manage interviews

**User need:** Coordinate an interview and track the applicant's response.

**Where:** Recruiter applicants page and `/recruiter/interviews`; job-seeker responses at `/interviews`.

1. The recruiter selects an applicant and creates an interview invitation.
2. The recruiter supplies the schedule and relevant interview details, with a response deadline when applicable.
3. The seeker opens the invitation and accepts or declines it.
4. The recruiter reviews the response.
5. The recruiter can reschedule or cancel an eligible upcoming interview.

**Expected result:** Both sides can review the interview and its response status.

Rescheduling sends a new invitation requiring acceptance. The reschedule form changes the time and response deadline; changing the place, meeting link, or notes requires cancelling and creating a new invitation.

## 5. Notifications and analytics

### Review notifications

**User need:** Find application and interview updates in one place.

**Where:** `/notifications` for seekers and `/recruiter/notifications` for recruiters.

1. Open notifications.
2. Filter by read/unread status.
3. Follow an item's action link to the related workflow.
4. Mark items read or unread.
5. On the seeker page, dismiss individual notifications or clear a category when no longer needed.

**Expected result:** Users can track updates and manage which notifications need attention.

The seeker interface groups application updates, interview invitations, and deadlines. Recruiter notifications include new applications and interview responses.

**Reminder limitation:** A deadline category and response-deadline field do not prove that scheduled reminder delivery is active. Verify reminder generation separately before demonstrating it. This page documents in-app notifications, not email or SMS delivery.

### Understand application analytics

**User need:** Understand job-search activity and current outcomes.

**Where:** `/application-status/analytics`.

1. Open application analytics.
2. Review the status summary.
3. Select 1 day, 7 days, 30 days, 3 months, or 1 year for the activity chart.
4. Review recent application history or open the full status list.

| Metric | Meaning |
| --- | --- |
| Total | All applications loaded for the signed-in seeker. |
| Pending | Applications currently marked In Progress. |
| Interviews | Applications currently marked Interview; not the number of interview appointments. |
| Offers | Applications currently marked Accepted. |
| Rejected | Applications currently marked Rejected. |
| Applications submitted over time | Counts applications by submission date within the selected period. |
| Recent history | Shows up to 10 recent applications, with navigation to the full application list. |

**Important:** The time-range control changes the submission-activity chart. The status totals summarize all loaded applications, rather than only applications within that chart range. The chart uses the viewer's browser time zone.

Source: [Analytics dashboard](https://github.com/Ionnerss/CareerConnect/blob/32bde15057312051c69432e08378297b23ee3c5c/web/src/components/application-analytics/analytics-dashboard.tsx).

## 6. Additional features and their value

The features below add useful capabilities beyond the basic search-and-apply workflow. Their classification as bonus marks remains subject to the assignment's evaluation.

| Feature | How users access it | Value and rationale |
| --- | --- | --- |
| Two-factor authentication | Security settings at `/account/security` | Adds an authenticator check to help protect an account if its password is compromised. |
| Multiple resume versions | `/upload-resume` | Lets seekers maintain documents tailored to different roles or languages. |
| Interview coordination | Recruiter and seeker interview pages | Keeps invitations, responses, rescheduling, and cancellations connected to the application. |
| AI candidate comparison | **Compare top candidates** on a posting's applicants page | Helps recruiters compare evidence against weighted requirements while keeping the decision with the recruiter. |
| AI job recommendations | `/jobs/recommendations` and the seeker dashboard | Helps seekers identify relevant internal postings and understand the suggested matches. |
| Saved recommendation results and refresh controls | Recommendation page and associated controls | Keeps previous results available while refresh work is attempted and reduces unnecessary repeated provider work through caching. |

### AI candidate comparison

1. Open a posting's applicants page.
2. Define core and nice-to-have requirements and their weights.
3. Choose **Compare top candidates**.
4. Review ranked results and any **Needs human review** flags.
5. Make the hiring decision manually.

**Expected result:** A comparison grounded in the available applicant qualifications. The feature does not automatically reject candidates.

### AI job recommendations

1. Complete relevant profile qualifications and preferences.
2. Open the recommendations page.
3. Request recommendations or refresh existing results.
4. Review match explanations and any confidence or fallback messages.
5. Open a posting using **View**, or continue through **Apply**.
6. Review and submit the normal application yourself.

**Expected result:** Suggested jobs with explanations and links to the existing application workflow. A match score is not a probability or guarantee of employment.

Saved results can remain available while refresh work is pending or fails. Current manual refresh attempts to process the request immediately, subject to claim availability and provider limits; it does not necessarily wait for the scheduled worker.

Automatic background processing requires deployment configuration and separate verification. See [refresh rollout](https://github.com/Ionnerss/CareerConnect/blob/32bde15057312051c69432e08378297b23ee3c5c/docs/recommendation-refresh-rollout.md).

For AI implementation and validation details, see [candidate comparison documentation](https://github.com/Ionnerss/CareerConnect/blob/32bde15057312051c69432e08378297b23ee3c5c/docs/jev-setup.md) and [AI validation](https://github.com/Ionnerss/CareerConnect/blob/32bde15057312051c69432e08378297b23ee3c5c/docs/ai-validation.md). The older recommendation overview contains refresh descriptions that have been superseded by the current rollout document.

## 7. Known limitations and demonstration boundaries

- **Status coverage:** Applied and Under Review are combined under In Progress.
- **Category filtering:** Employment-type filters are implemented; a separate category/industry filter was not verified.
- **Recruiter profile:** The account page is basic and does not expose a complete company-profile editor.
- **Posting archive:** Close/Reopen is the implemented behavior, with no separate Archive state in the reviewed controls.
- **Reminders:** Scheduled deadline-reminder generation and delivery require verification beyond the notification UI.
- **AI dependencies:** Provider credentials, database configuration, and available quotas affect AI availability. Automatic refresh additionally depends on deployment settings.
- **AI quality:** Sparse profiles and postings can weaken matches. Recruiters and seekers remain responsible for decisions.
- **Application documents:** A successful application submission can be followed by a failed cover-letter attachment; the interface provides a retry action.
- **Planned features:** Saved jobs, messaging, AI cover-letter generation, optional AI application drafting, and the proposed Skill Gap Map should not be presented as working features without implementation and demonstration evidence.
- **Verification scope:** This page was prepared from repository inspection. Live delivery, provider behavior, and end-to-end demonstration results must be confirmed on the build used for presentation.
