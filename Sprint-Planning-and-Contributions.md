# Sprint Planning and Team Contributions

This page summarizes the objectives, completed work, team responsibilities, and priorities for each sprint of CareerConnect. Completed work is tracked through GitHub Issues and the GitHub Project Board.

## Team Members and Roles

### Matthew — Scrum Master + Full-Stack Dev

- Sprint planning
- GitHub Issues & Project Board
- Meeting minutes
- Team workflow
- PR coordination
- Backend/frontend implementation
- Code reviews
- Testing
- General development tasks

### Catalin and Yousef — Backend Dev

- User registration/login
- User profiles
- Resume storage
- Job/application APIs
- Database
- Authentication/security

### Ray and Daksikan — Frontend Dev

- Login/register pages
- Profile page
- Resume interface
- Job search/filtering
- Application dashboard
- Notifications UI

### Daksikan and Yousef — SQA + AI Dev

- Unit and integration testing
- Test planning and test cases
- GitHub Actions / CI
- Pull-request checks
- Bug tracking and verification
- Code quality checks
- Implementation of the required Generative AI feature
- AI output validation and testing
- AI feature integration

---

## Sprint 1 — Project Foundation and Initial Development

### Objectives

- Establish the CareerConnect project structure and development workflow.
- Set up the initial application interface and navigation.
- Begin implementing authentication and user access.
- Establish the foundations for job-seeker and recruiter functionality.
- Organize user stories, GitHub Issues, and development tasks.

### Team Contributions

| Member | Contributions |
| --- | --- |
| Catalin | Contributed to assigned project development tasks. |
| Matthew | Coordinated project planning, task tracking, and team progress. Contributed to project development and GitHub issue management. |
| Daksikan | Contributed to assigned development and integration tasks. |
| Ray | Contributed to assigned frontend and interface development tasks. |
| Yousef | Worked on the database setup, including profile and resume tables, resume storage, and access policies. |
### Priorities and Work Completed

- Established the initial CareerConnect application structure.
- Began developing the platform's interface and navigation.
- Worked on authentication and the foundations for recruiter access.
- Created and organized user stories and development issues.
- Established the GitHub-based workflow for tracking development progress.

---

## Sprint 2 — Profile Management, Job Search, and Applications

### Objectives

- Develop job-seeker profile management functionality.
- Implement resume and cover letter management.
- Improve job listings, search, filtering, and job details.
- Support job application submission and status tracking.
- Develop recruiter-facing job and applicant functionality.
- Improve the dashboard and overall application interface.
- Maintain project documentation, meeting minutes, and AI usage logs.

### Team Contributions

#### Catalin

- Contributed to assigned frontend and backend development.
- Supported feature integration and application improvements.

#### Matthew

- Coordinated sprint planning, task tracking, and team progress.
- Contributed to profile, resume, and job application functionality — frontend and backend.
- Worked on Supabase integration, database policies, validation, and migration-related tasks.
- Maintained meeting minutes, AI usage logs, and project documentation.

#### Daksikan

- Contributed to assigned frontend.
- Supported data management and feature integration.

#### Ray

- Contributed to assigned frontend and backend development.
- Supported application interface improvements and feature integration.

#### Yousef

- Worked on job search and the recruiter applicant list.
- Developed the AI candidate comparison for recruiters.
- Contributed to the dashboard and interface redesign.

### Priorities and Work Completed

#### User Profile and Resume Management

- Implemented profile sections for education, experience, skills, projects, preferences, and languages.
- Developed backend functionality for profile information and profile-related data.
- Added support for profile projects, including links and images.
- Implemented resume management functionality, including multiple resumes and related operations.
- Added profile and resume interface improvements.
- Strengthened profile image handling and access controls.

#### Job Search and Job Listings

- Implemented job listings and job detail interfaces.
- Added pagination for job listings.
- Improved job-search UI and filtering.
- Implemented server-side job filtering using Supabase.
- Added employment type to job postings.
- Improved the dashboard interface and application styling.

#### Job Applications and Application Tracking

- Developed the applicant form interface.
- Integrated job applications with the platform.
- Implemented application status functionality and recruiter-side job status management.
- Added application-related validation and resume association.
- Improved application workflows and access controls for applicant documents.

#### Recruiter Functionality

- Developed recruiter access and login functionality.
- Implemented recruiter job-posting functionality.
- Added functionality for recruiters to access applicant profiles and relevant application information.
- Implemented secure access to applicant resumes and cover letters.
- Developed foundations for recruiter access to applicant education, experience, and skills.

#### Database, Security, and Integration

- Implemented backend functionality and Supabase integration for profile and application features.
- Added database validation and ownership controls for relevant resources.
- Worked on database migration files and schema changes.
- Improved profile visibility and application-status handling.
- Strengthened access controls for profile information and uploaded documents.

#### AI Candidate Comparison

- Developed AI-assisted comparison of applicants against recruiter-defined job requirements.
- Added requirement weighting and flagged low-confidence results for human review.

#### Database, Security, and Integration
#### Documentation and Project Coordination

- Maintained sprint planning and GitHub Project Board tasks.
- Prepared and revised meeting minutes for October 16 and October 18, 2026.
- Maintained the Sprint 2 AI usage log.
- Coordinated development tasks and tracked feature progress through GitHub Issues and Pull Requests.

---

## Sprint 3 — Dashboard, Notifications, and AI Features

### Objectives

- Develop a recruiter dashboard where recruiters can manage their job postings and review applications.
- Implement an application analytics dashboard for job seekers to track their applications and view their application history.
- Add an in-app notification system for application updates, interview invitations, deadlines, and recruiter actions.
- Start working on AI-powered features, including resume feedback and job recommendations.
- Improve the overall dashboard and connect the new features with the existing application.

### Team Contributions

#### Catalin

- Worked on multi-factor authentication (MFA) and improvements to account security.
- Contributed to backend development and Supabase database management.
- Worked on AI job recommendation functionality and database integration.
- Contributed to recruiter job posting management and application analytics.

#### Matthew

- Worked on the backend for notifications and reminders using Supabase.
- Created notification database tables and implemented the required access policies.
- Worked on notification data management and real-time updates.
- Contributed to interview scheduling and management functionality.
- Worked on application status and overview functionality.
- Helped coordinate sprint tasks and keep track of the team's progress.

#### Daksikan

- Developed the notification interface for job seekers.
- Worked on the dashboard welcome page and navigation.
- Connected job applications and profile management to the dashboard.
- Developed the interview management interface for job seekers.

#### Ray

- Developed the notification interface for recruiters.
- Worked on the application analytics and history dashboard.
- Developed the interview management interface for recruiters.
- Contributed to frontend development and feature integration.

#### Yousef

- Developed the AI job recommendation pipeline, API, and recommendations page.
- Added notification actions for job seekers and recruiters.
- Documented the recommendation feature and performed acceptance testing.

### Priorities

#### Recruiter Dashboard and Posting Management

- Developed the recruiter dashboard interface and functionality for managing and editing job postings.
- Implemented backend data management for job posting updates.
- Improved access to job posting and application information.

#### Application Analytics and History Dashboard

- Developed the application analytics and history interface.
- Added backend functionality to retrieve and manage application data.
- Implemented an overview of applications and their statuses.

#### Notifications and Reminders

- Developed notification interfaces for job seekers and recruiters.
- Created notification database tables and backend functionality.
- Added access policies and notification data management.
- Implemented real-time notification updates and actions for both user types.

#### Interview Management

- Developed interview management interfaces for job seekers and recruiters.
- Implemented interview scheduling and database functionality.
- Added backend logic for managing interviews.

#### AI Features

- Started developing AI-powered job recommendations based on user profiles and job information.
- Implemented job matching inputs and recommendation database tables.
- Worked on retrieving and filtering relevant job postings.
- Developed AI ranking and job recommendation functionality.

#### Authentication and Security

- Reviewed existing authentication functionality and implemented authenticator enrollment and security settings.
- Added the second-factor sign-in challenge and improved security for protected server operations.

#### Testing and Documentation

- Performed acceptance testing for notifications, interviews, recruiter dashboards, application analytics, and AI recommendations.
- Tracked completed tasks through GitHub Issues and the Project Board.
- Maintained sprint planning, meeting minutes, and AI usage documentation.

---

## Sprint 4

### Objectives

_Not yet documented._

### Team Contributions

| Member | Contributions |
| --- | --- |
| Catalin | Not yet documented. |
| Matthew | Not yet documented. |
| Daksikan | Not yet documented. |
| Ray | Not yet documented. |
| Yousef | Added AI feature tests and validation documentation, fixed SonarCloud issues, and reviewed pull requests. |

## Project Tracking and Supporting Evidence

### Sprint Milestones

Each milestone groups the stories, tasks, and acceptance tests assigned to that sprint.

| Sprint | Main Focus | Milestone |
| --- | --- | --- |
| Sprint 1 | Project setup, authentication, and resume upload | [Sprint 1](https://github.com/Ionnerss/CareerConnect/milestone/1) |
| Sprint 2 | Profiles, resumes, job searching, applications, and recruiter functionality | [Sprint 2](https://github.com/Ionnerss/CareerConnect/milestone/2) |
| Sprint 3 | Dashboards, notifications, interviews, MFA, and AI recommendations | [Sprint 3](https://github.com/Ionnerss/CareerConnect/milestone/3) |
| Sprint 4 | Unit testing, coverage, static analysis, final verification, and documentation | [Sprint 4](https://github.com/Ionnerss/CareerConnect/milestone/4) |

The project board is accessible through the repository's [Projects tab](https://github.com/Ionnerss/CareerConnect/projects).

### Task and Review Workflow

1. A user story describes the feature and links to its implementation tasks.
2. Tasks are assigned to team members and grouped under sprint milestones.
3. Team members implement changes on separate branches and open pull requests into `dev`.
4. The team reviews and tests changes before merging.
5. Completed tasks are closed and their checkboxes are updated in the parent story.
6. Release-ready changes are merged from `dev` into `main`.

The repository's automation uses these board statuses:

| Status | Purpose |
| --- | --- |
| In Review | A non-draft pull request has been opened or marked ready for review. |
| Done | Completed work; the acceptance-test automation checks this status alongside a closed user story. |
| Closed | A pull request was closed without being merged. |
| COMPLETED ATs | Linked acceptance-test items moved by the automation after their parent story is closed and marked Done. |
| COMPLETED PRs | List of all completed PRs throughout every sprint. |

Moving an acceptance-test card does not execute the test. Results and supporting evidence must still be recorded.

Sources: [Git workflow](https://github.com/Ionnerss/CareerConnect/blob/main/README.md), [PR review automation](https://github.com/Ionnerss/CareerConnect/blob/main/.github/workflows/pr-in-review.yml), [closed PR automation](https://github.com/Ionnerss/CareerConnect/blob/main/.github/workflows/pr-closed.yaml), and [acceptance-test synchronization](https://github.com/Ionnerss/CareerConnect/blob/main/.github/workflows/sync-acceptance-tests.yml).

> Documentation in progress: the complete live board column list and direct board URL still need to be confirmed. The statuses above are verified from the repository's workflow files.

### Labels Used

| Label | Meaning |
| --- | --- |
| `user-story` | A user-facing feature or requirement. |
| `Task` | An implementation, testing, or technical task. |
| `Frontend` | Interface and client-side work. |
| `Backend` | Server logic, data handling, and integrations. |
| `MIGRATION` | Database schema or migration changes. |
| `Acceptance Test` | Checks used to verify a user story or workflow. |
| `Testing & Validation` | Unit testing, coverage, static analysis, and quality checks. |
| `documentation` | Documentation, meeting minutes, and AI logs. |
| `bug` / `bug-fix` | Defects and their fixes. |
| `enhancement` | Improvements to existing functionality or tooling. |
| `Sprint CarryOver` | Work carried beyond its earlier sprint scope. |
| `Optional` / `Future Enhancement` | Work outside the core scope or intended for later consideration. |
| `AI-GENERATED` | Identifies AI-generated user stories. |
| `AI Bonus Feature` | Additional AI functionality. |

Labels describe the type of work. Completion should be checked against the issue, linked pull requests, and test evidence.

---

## Example: User Story, Tasks, and Acceptance Criteria

### User Story #21 — Recruiter Dashboard and Posting Management

[Story #253](https://github.com/Ionnerss/CareerConnect/issues/253) describes a recruiter managing job postings, reviewing applicants, and updating candidate statuses.

| Work | Owner | Evidence |
| --- | --- | --- |
| Recruiter dashboard and posting-editing interface | Daksikan | [Task #266](https://github.com/Ionnerss/CareerConnect/issues/266), [PR #273](https://github.com/Ionnerss/CareerConnect/pull/273) |
| Posting updates, counts, access controls, and applicant filtering | Catalin | [Task #267](https://github.com/Ionnerss/CareerConnect/issues/267), [PR #279](https://github.com/Ionnerss/CareerConnect/pull/279) |
| Acceptance testing | Catalin and Daksikan | [Acceptance test #268](https://github.com/Ionnerss/CareerConnect/issues/268) |

The acceptance criteria cover:

- Saving posting changes and retaining them after reload.
- Correct total, open, and closed posting counts.
- Applicant status and date filtering.
- Access to the appropriate applicant documents.
- Preventing another recruiter or job seeker from editing the posting.
- Enforcing MFA requirements where applicable.
- Preventing applications to closed postings.
- Automated tests and a manual journey against saved data.

The story, implementation tasks, and acceptance-test issue are closed.

---

## Team Contribution Summary

The links below provide representative evidence for each member's work. Full issue and PR histories are linked afterward.

| Member | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 |
| --- | --- | --- | --- | --- |
| Catalin | Authentication, session handling, and resume-upload integration: [#40](https://github.com/Ionnerss/CareerConnect/pull/40), [#48](https://github.com/Ionnerss/CareerConnect/pull/48), [#57](https://github.com/Ionnerss/CareerConnect/pull/57) | Profile management and job filtering: [#20](https://github.com/Ionnerss/CareerConnect/issues/20), [#22](https://github.com/Ionnerss/CareerConnect/issues/22) | MFA, recruiter posting updates, analytics, and recommendation storage: [#239](https://github.com/Ionnerss/CareerConnect/pull/239), [#279](https://github.com/Ionnerss/CareerConnect/pull/279), [#284](https://github.com/Ionnerss/CareerConnect/pull/284), [#305](https://github.com/Ionnerss/CareerConnect/pull/305) | CI/static analysis, analytics tests, coverage reporting, and background recommendation refresh: [#349](https://github.com/Ionnerss/CareerConnect/pull/349), [#356](https://github.com/Ionnerss/CareerConnect/pull/356), [#360](https://github.com/Ionnerss/CareerConnect/pull/360), [#383](https://github.com/Ionnerss/CareerConnect/pull/383) |
| Matthew | Project coordination and resume-upload interface: [meeting record](https://github.com/Ionnerss/CareerConnect/blob/main/Meeting%20Minutes/SPRINT%201/Meeting_1_24.9.26.md), [#46](https://github.com/Ionnerss/CareerConnect/pull/46) | Database migrations, applications, status tracking, and resume interface: [#137](https://github.com/Ionnerss/CareerConnect/pull/137), [#156](https://github.com/Ionnerss/CareerConnect/pull/156), [#177](https://github.com/Ionnerss/CareerConnect/pull/177) | Notification/interview tables, interview backend, and real-time notifications: [#277](https://github.com/Ionnerss/CareerConnect/pull/277), [#290](https://github.com/Ionnerss/CareerConnect/pull/290), [#306](https://github.com/Ionnerss/CareerConnect/pull/306) | Resume and notification tests, coverage work, and SonarCloud fixes: [#346](https://github.com/Ionnerss/CareerConnect/pull/346), [#361](https://github.com/Ionnerss/CareerConnect/pull/361), [#362](https://github.com/Ionnerss/CareerConnect/pull/362) |
| Daksikan | Authentication interface tasks: [#16](https://github.com/Ionnerss/CareerConnect/issues/16), [#18](https://github.com/Ionnerss/CareerConnect/issues/18) | Job-filtering interface and application workflow: [#150](https://github.com/Ionnerss/CareerConnect/pull/150), [#23](https://github.com/Ionnerss/CareerConnect/issues/23) | Recruiter dashboard, seeker notifications, and seeker interview interface: [#273](https://github.com/Ionnerss/CareerConnect/pull/273), [#280](https://github.com/Ionnerss/CareerConnect/pull/280), [#283](https://github.com/Ionnerss/CareerConnect/pull/283) | Job-search and application-tracking unit tests: [#382](https://github.com/Ionnerss/CareerConnect/pull/382), [#384](https://github.com/Ionnerss/CareerConnect/pull/384) |
| Ray | Signup, login, and homepage interfaces: [#42](https://github.com/Ionnerss/CareerConnect/pull/42), [#44](https://github.com/Ionnerss/CareerConnect/pull/44), [#45](https://github.com/Ionnerss/CareerConnect/pull/45) | Profile page and education interface: [#151](https://github.com/Ionnerss/CareerConnect/pull/151), [#185](https://github.com/Ionnerss/CareerConnect/pull/185) | Application analytics, recruiter notifications, and recruiter interviews: [#270](https://github.com/Ionnerss/CareerConnect/pull/270), [#287](https://github.com/Ionnerss/CareerConnect/pull/287), [#286](https://github.com/Ionnerss/CareerConnect/pull/286) | Authentication/profile and recruiter-dashboard tests: [#355](https://github.com/Ionnerss/CareerConnect/pull/355), [#357](https://github.com/Ionnerss/CareerConnect/pull/357). Additional fixes and tests are under review: [#385](https://github.com/Ionnerss/CareerConnect/pull/385), [#386](https://github.com/Ionnerss/CareerConnect/pull/386). |
| Yousef | Supabase profiles, resume storage, access policies, and dashboard/session work: [#29](https://github.com/Ionnerss/CareerConnect/pull/29), [#33](https://github.com/Ionnerss/CareerConnect/pull/33), [#38](https://github.com/Ionnerss/CareerConnect/pull/38), [#49](https://github.com/Ionnerss/CareerConnect/pull/49) | Job searching, recruiter applicant access, and AI candidate comparison: [#142](https://github.com/Ionnerss/CareerConnect/pull/142), [#146](https://github.com/Ionnerss/CareerConnect/pull/146), [#182](https://github.com/Ionnerss/CareerConnect/pull/182) | Recommendation inputs, AI ranking, API, and recommendations page: [#278](https://github.com/Ionnerss/CareerConnect/pull/278), [#285](https://github.com/Ionnerss/CareerConnect/pull/285), [#291](https://github.com/Ionnerss/CareerConnect/pull/291), [#292](https://github.com/Ionnerss/CareerConnect/pull/292) | AI feature tests, failure-handling validation, and static-analysis fixes: [#352](https://github.com/Ionnerss/CareerConnect/pull/352), [#353](https://github.com/Ionnerss/CareerConnect/pull/353), [#354](https://github.com/Ionnerss/CareerConnect/pull/354) |

### Individual Activity

| Member | Assigned Issues | Authored Pull Requests |
| --- | --- | --- |
| Catalin | [Issues](https://github.com/Ionnerss/CareerConnect/issues?q=is%3Aissue%20assignee%3AIonnerss) | [PRs](https://github.com/Ionnerss/CareerConnect/pulls?q=is%3Apr%20author%3AIonnerss) |
| Matthew | [Issues](https://github.com/Ionnerss/CareerConnect/issues?q=is%3Aissue%20assignee%3AErrattech) | [PRs](https://github.com/Ionnerss/CareerConnect/pulls?q=is%3Apr%20author%3AErrattech) |
| Daksikan | [Issues](https://github.com/Ionnerss/CareerConnect/issues?q=is%3Aissue%20assignee%3ADaksikan-eng) | [PRs](https://github.com/Ionnerss/CareerConnect/pulls?q=is%3Apr%20author%3ADaksikan-eng) |
| Ray | [Issues](https://github.com/Ionnerss/CareerConnect/issues?q=is%3Aissue%20assignee%3ARayntuk) | [PRs](https://github.com/Ionnerss/CareerConnect/pulls?q=is%3Apr%20author%3ARayntuk) |
| Yousef | [Issues](https://github.com/Ionnerss/CareerConnect/issues?q=is%3Aissue%20assignee%3AYousefAkay) | [PRs](https://github.com/Ionnerss/CareerConnect/pulls?q=is%3Apr%20author%3AYousefAkay) |

Repository activity: [Contributors](https://github.com/Ionnerss/CareerConnect/graphs/contributors) · [Pulse](https://github.com/Ionnerss/CareerConnect/pulse)

---

## Decisions, Challenges, and Carryovers

### Sprint 1

- Selected Next.js, TypeScript, and Supabase.
- Agreed to use feature branches and reviewed pull requests.
- Assigned initial authentication, database, and resume-upload responsibilities.
- Job creation and candidate management continued into Sprint 2; both stories carry the `Sprint CarryOver` label and are now closed: [#51](https://github.com/Ionnerss/CareerConnect/issues/51), [#52](https://github.com/Ionnerss/CareerConnect/issues/52).

[Meeting record](https://github.com/Ionnerss/CareerConnect/blob/main/Meeting%20Minutes/SPRINT%201/Meeting_1_24.9.26.md)

### Sprint 2

- Prioritized working features before additional UI polish.
- Coordinated database migrations to avoid conflicting changes.
- Resolved a conflict between the redesigned search interface and server-side pagination.
- Agreed to reset searches to page 1 when filters change and preserve active filters during navigation.
- Dashboard work continued into Sprint 3; [story #97](https://github.com/Ionnerss/CareerConnect/issues/97) has the `Sprint CarryOver` label and remains open.

[October 16 meeting](https://github.com/Ionnerss/CareerConnect/blob/main/Meeting%20Minutes/SPRINT%202/Meeting_2_16.10.26.md) · [October 20 meeting](https://github.com/Ionnerss/CareerConnect/blob/main/Meeting%20Minutes/SPRINT%202/Meeting_4_20.10.26.md)

### Sprint 3

- Agreed to run acceptance tests on `dev` and attach evidence before closing issues.
- Closed duplicate test postings instead of deleting them to preserve existing applications.
- Confirmed that the existing interview implementation already covered task #262.
- Recommendation background refresh continued into Sprint 4. [PR #383](https://github.com/Ionnerss/CareerConnect/pull/383) is now merged, but hosted rollout verification remains outstanding.
- The AI cover-letter agent was discussed as future work, then later closed as not planned, as documented in [PR #381](https://github.com/Ionnerss/CareerConnect/pull/381).

[November 13 meeting](https://github.com/Ionnerss/CareerConnect/blob/main/Meeting%20Minutes/SPRINT%203/Meeting_9_13.11.26.md)

> Documentation note: the carryover labels identify continued work, but the records do not consistently state the original reason for every carryover. Those reasons still need team confirmation.

### Sprint 4 — Final Verification in Progress

- Background refresh is implemented, but deployment, credentials, provider enablement, and an unattended hosted refresh still need verification.
- Final acceptance-test issues remain open under the Sprint 4 milestone.
- Static-analysis fixes, coverage review, findings documentation, and GitHub cleanup remain open in [#340](https://github.com/Ionnerss/CareerConnect/issues/340), [#341](https://github.com/Ionnerss/CareerConnect/issues/341), [#342](https://github.com/Ionnerss/CareerConnect/issues/342), and [#343](https://github.com/Ionnerss/CareerConnect/issues/343).
- Some issue statuses need reconciliation: job-search tests, application-tracking tests, and notification tests have merged PRs while their associated tasks remain open.
- Optional messaging work remains open and unassigned; it is not recorded as a completed feature.

> Sprint 4 is still being finalized. An open issue may represent remaining verification or outdated tracking; check its linked PRs before treating the implementation as missing.

---

## Meeting Minutes and AI Usage Logs

### Meeting Minutes

| Sprint | Records |
| --- | --- |
| Sprint 1 | [September 24 meeting](https://github.com/Ionnerss/CareerConnect/blob/main/Meeting%20Minutes/SPRINT%201/Meeting_1_24.9.26.md) |
| Sprint 2 | [October 16, 18, and 20 meetings](https://github.com/Ionnerss/CareerConnect/tree/main/Meeting%20Minutes/SPRINT%202) |
| Sprint 3 | [November 7, 9, 10, 12, and 13 meetings](https://github.com/Ionnerss/CareerConnect/tree/main/Meeting%20Minutes/SPRINT%203) |
| Sprint 4 | Meeting-minute submissions are under review: [November 23 — PR #389](https://github.com/Ionnerss/CareerConnect/pull/389), [December 1 — PR #388](https://github.com/Ionnerss/CareerConnect/pull/388). |

### Individual AI Logs

Each member's folder contains their available sprint logs. Links use `dev` to include the latest integrated documentation.

| Member | AI Usage Logs |
| --- | --- |
| Catalin | [Catalin's logs](https://github.com/Ionnerss/CareerConnect/tree/dev/AI_Log/Catalin_Besleaga) |
| Matthew | [Matthew's logs](https://github.com/Ionnerss/CareerConnect/tree/dev/AI_Log/Matthew_Lazarov) |
| Daksikan | [Daksikan's logs](https://github.com/Ionnerss/CareerConnect/tree/dev/AI_Log/Daksikan_Navanithan) |
| Ray | [Ray's logs](https://github.com/Ionnerss/CareerConnect/tree/dev/AI_Log/Ray_Ntukanyagwe) |
| Yousef | [Yousef's logs](https://github.com/Ionnerss/CareerConnect/tree/dev/AI_Log/Yousef_Yousef) |

> Sprint 4 documentation is in progress. Catalin's text log and Yousef's PDF are present on `dev`; Ray's log is under review in [PR #387](https://github.com/Ionnerss/CareerConnect/pull/387). Matthew's and Daksikan's Sprint 4 logs were not present in the reviewed `dev` tree.