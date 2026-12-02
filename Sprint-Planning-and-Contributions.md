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
| Yousef | Contributed to assigned interface development and design tasks. |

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

- Contributed to assigned frontend development and interface design.
- Supported dashboard and user interface improvements.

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

- Worked on AI-powered job recommendations and matching functionality.
- Helped with feature integration and testing.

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
- Planned further AI improvements and resume feedback for Sprint 4.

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
| Yousef | Not yet documented. |

### Priorities

_Not yet documented._

---

## Documentation Still to Add

- Sprint milestone and project-board links.
- Supporting issue and pull-request links for individual contributions.
- Incomplete work, carryovers, and reasons for each sprint.
- Important decisions and challenges.
- Direct meeting-minute and AI-log links.
- Board columns and how tasks move through them.
- One user story with linked tasks and acceptance criteria.
- Labels used and their meanings.
- A contribution summary covering all four sprints.
- Links to Contributors, Pulse, and each member's filtered issues and pull requests.