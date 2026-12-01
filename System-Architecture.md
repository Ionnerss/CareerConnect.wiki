# System Architecture

CareerConnect is a web application for job seekers and recruiters. Job seekers can manage their profiles and resumes, search for jobs, submit applications, and track their progress. Recruiters can manage postings, review applicants, compare candidates, and schedule interviews.

The system combines a Next.js application with Supabase services and external AI providers. Next.js handles the interface and server-side application logic. Supabase provides authentication, a PostgreSQL database, file storage, and real-time updates. External AI services support candidate comparison and job recommendations.

## Architecture Diagram

```mermaid
include chart once we push to main
```

## Technology Stack

| Technology | Responsibility |
|---|---|
| **Next.js and React** | Application pages, interactive components, server rendering, Server Actions, and API routes. |
| **TypeScript** | Type checking across the interface and application logic. |
| **Tailwind CSS and shadcn/ui** | Styling and reusable interface components. |
| **Zod** | Runtime validation of inputs and structured responses. |
| **Supabase Auth** | Registration, login, sessions, and optional authenticator-based multi-factor authentication. |
| **PostgreSQL through Supabase** | Persistent application data, relationships, constraints, access policies, functions, and triggers. |
| **Supabase Storage** | Uploaded resumes, cover letters, profile images, and project images. |
| **Supabase Realtime** | Subscriptions used to reflect application-status changes in the interface. |
| **Jev through Vercel AI Gateway** | Structured AI evaluations for candidate comparison and job matching. |
| **Groq** | Short explanations for recommended jobs. |
| **Vitest and Testing Library** | Tests for application logic and interface behaviour. |
| **pgTAP** | Database tests covering permissions, constraints, and database behaviour. |
| **GitHub Actions** | Automated checks and repository workflows. |
| **npm** | Dependency management and application scripts. |

See the [application package configuration](https://github.com/Ionnerss/CareerConnect/blob/main/web/package.json) for dependencies and available commands.

## Main Components

### User Interface

The interface is built with React and organized through the Next.js App Router.

Pages cover authentication, dashboards, profiles, job search, applications, resume management, and recruiter workflows. Shared components provide reusable forms, navigation, dialogs, and feature-specific displays.

Server-rendered pages load data where appropriate. Client components handle interactions such as form input, filtering, uploads, and real-time updates.

### Server-Side Application Logic

Next.js Server Actions and API routes handle operations that require server-side validation, authorization, or external services.

Their responsibilities include:

- Checking the current user and applicable MFA requirements.
- Validating submitted data.
- Checking roles and ownership for restricted operations.
- Reading and updating Supabase data.
- Calling AI providers with server-held credentials.
- Converting failures into results the interface can display.

Feature logic is grouped under `web/src/lib/`, including modules for jobs, profiles, resumes, recruiters, notifications, and recommendations.

The application uses both browser and server Supabase clients. Ordinary requests operate with the user’s session and remain subject to database access policies. A separate privileged client supports trusted recommendation persistence.

### Database

PostgreSQL stores the application’s structured data.

Database migrations define tables, relationships, indexes, access policies, functions, and triggers. Database constraints enforce rules such as preventing duplicate applications for the same applicant and job.

Some business rules are enforced in both application code and the database. For example, application submission checks that a job is open and that the selected resume belongs to the applicant. Database checks remain the final safeguard if data changes while the request is being processed.

### Authentication and Sessions

Supabase Auth manages user identities and sessions. Application profiles connect authenticated users to their CareerConnect data and role.

The request proxy refreshes or validates sessions and redirects unauthenticated users away from protected pages.

Users can enroll an authenticator for MFA. Once a verified factor is enrolled, protected operations require the appropriate second-factor verification. Users without an enrolled factor can continue using the application with their normal authenticated session.

### File Storage

Supabase Storage holds uploaded files, while database records store their metadata and references.

Access depends on the file category and its storage policies. Resumes and cover letters have restricted access tied to ownership and application relationships. Recruiter access to submitted documents is controlled through the relevant job and application.

File storage and database storage have separate responsibilities: Storage holds the file contents, while PostgreSQL records which user, profile, or application the file belongs to.

### AI Services

AI integrations run on the server.

**Candidate comparison** uses Jev through Vercel AI Gateway to evaluate applicants against recruiter-defined job requirements. The application processes the returned evaluations into scores and rankings. Low-confidence results are flagged for human review. Stored evaluations can be reused when the requirements match and the saved answers remain valid.

**Job recommendations** combine application-defined matching rules with AI evaluations:

1. Load the job seeker’s profile and eligible open jobs.
2. Score jobs using factors such as skills, desired role, work mode, experience, and location.
3. Send a shortlist to Jev for additional evaluation.
4. Combine the AI evaluation with the application’s score.
5. Use Groq to generate short explanations for the highest-ranked results.
6. Save the completed recommendation run and its results.

When individual AI evaluations fail, recommendation scoring can fall back to the application’s calculated scores. If summary generation fails, the interface uses explanations generated by application logic.

AI results support user decisions. They do not automatically submit applications or make hiring decisions.

Further details: [AI recommendations](https://github.com/Ionnerss/CareerConnect/blob/main/docs/ai-recommendations.md) and [candidate comparison](https://github.com/Ionnerss/CareerConnect/blob/main/docs/jev-setup.md).

## Example Request Flow: Submitting a Job Application

This example follows an authenticated job seeker applying with an existing resume.

1. **Open the application page.**  
   The server loads the job and checks whether the user has already applied. A closed job cannot receive a new application.

2. **Choose a resume and submit.**  
   The interface sends the job ID and selected resume ID to the application’s Server Action.

3. **Validate the request.**  
   The server validates the input format, verifies the user, and checks whether additional MFA verification is required. The applicant’s identity comes from the authenticated session.

4. **Check the job and resume.**  
   The server confirms that the job is open and the resume belongs to the user and is not archived.

5. **Insert the application.**  
   The server inserts the application through the user’s Supabase session. Database policies and constraints enforce access and submission rules, including duplicate prevention. New applications begin with the status `In Progress`.

6. **Return the result.**  
   On success, the server returns the application ID and revalidates the dashboard and application-status pages. On failure, it returns a specific reason, such as an unavailable job, unavailable resume, or duplicate application.

7. **Continue the recruitment workflow.**  
   The recruiter can review the application through their own posting. Subsequent status changes can generate notifications for the applicant.

Implementation: [submission logic](https://github.com/Ionnerss/CareerConnect/blob/main/web/src/lib/jobs/submit-application.ts) and [application Server Actions](https://github.com/Ionnerss/CareerConnect/blob/main/web/src/app/jobs/actions.ts).

## Main Database Entities and Relationships

## Table `profiles`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `created_at` | `timestamptz` |  |
| `full_name` | `text` |  Nullable |
| `role` | `text` |  |
| `bio` | `text` |  Nullable |
| `location` | `text` |  Nullable |
| `contact_email` | `text` |  Nullable |
| `avatar_path` | `text` |  Nullable |
| `background_path` | `text` |  Nullable |

## Table `resumes`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `uploaded_at` | `timestamptz` |  |
| `user_id` | `uuid` |  |
| `file_path` | `text` |  |
| `file_name` | `text` |  |
| `archived_at` | `timestamptz` |  Nullable |

## Table `job`

The jobs created by recruiters

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `recruiter_id` | `uuid` |  |
| `title` | `text` |  |
| `description` | `text` |  |
| `required_skills` | `text` |  Nullable |
| `location` | `text` |  |
| `status` | `text` |  |
| `salary` | `numeric` |  Nullable |
| `firm_name` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |
| `work_mode` | `text` |  |
| `experience` | `int4` |  Nullable |
| `employment_type` | `text` |  Nullable |
| `deadline` | `timestamptz` |  Nullable |

## Table `applications`

All the applications made for each job posting

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `job_id` | `uuid` |  |
| `applicant_id` | `uuid` |  |
| `resume_id` | `uuid` |  |
| `cover_letter_path` | `text` |  Nullable |
| `status` | `text` |  |
| `created_at` | `timestamptz` |  |

## Table `profile_education`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `profile_id` | `uuid` |  |
| `school` | `text` |  |
| `degree` | `text` |  |
| `field_of_study` | `text` |  Nullable |
| `start_date` | `date` |  |
| `end_date` | `date` |  Nullable |
| `description` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |

## Table `profile_experience`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `profile_id` | `uuid` |  |
| `company_name` | `text` |  |
| `job_role` | `text` |  |
| `start_date` | `date` |  |
| `end_date` | `date` |  Nullable |
| `description` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |

## Table `profile_skills`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `profile_id` | `uuid` |  |
| `name` | `text` |  |
| `proficiency` | `text` |  |
| `created_at` | `timestamptz` |  |

## Table `profile_projects`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `profile_id` | `uuid` |  |
| `name` | `text` |  |
| `short_description` | `text` |  |
| `created_at` | `timestamptz` |  |

## Table `profile_project_links`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `project_id` | `uuid` |  |
| `label` | `text` |  |
| `url` | `text` |  |
| `created_at` | `timestamptz` |  |

## Table `profile_project_images`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `project_id` | `uuid` |  |
| `storage_path` | `text` |  Unique |
| `alt_text` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |

## Table `job_requirements`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `posting_id` | `uuid` |  |
| `text` | `text` |  |
| `kind` | `text` |  |
| `weight` | `int4` |  |
| `created_at` | `timestamptz` |  |

## Table `candidate_evaluations`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `application_id` | `uuid` |  Unique |
| `answers` | `jsonb` |  |
| `score` | `int4` |  |
| `confidence` | `numeric` |  |
| `needs_review` | `bool` |  |
| `requirements_hash` | `text` |  |
| `created_at` | `timestamptz` |  |

## Table `profiles_public`

To see basic information of a profile, no private information

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `full_name` | `text` |  Nullable |

## Table `profile_preferences`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `profile_id` | `uuid` | Primary |
| `desired_role` | `text` |  Nullable |
| `desired_position` | `text` |  Nullable |
| `desired_salary` | `numeric` |  Nullable |
| `work_mode` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |

## Table `profile_preference_languages`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `profile_id` | `uuid` |  |
| `name` | `text` |  |
| `created_at` | `timestamptz` |  |

## Table `notifications`

stores every notification sent to a user, whether they are a job seeker or recruiter.

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `recipient_id` | `uuid` |  |
| `type` | `text` |  |
| `title` | `text` |  |
| `message` | `text` |  |
| `application_id` | `uuid` |  Nullable |
| `interview_id` | `uuid` |  Nullable |
| `job_id` | `uuid` |  Nullable |
| `is_read` | `bool` |  |
| `read_at` | `timestamp` |  Nullable |
| `created_at` | `timestamptz` |  |
| `deadline_at` | `timestamptz` |  Nullable |
| `dismissed_at` | `timestamptz` |  Nullable |

## Table `interviews`

stores interview invitations and their details, including the job seeker's response.

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `application_id` | `uuid` |  |
| `recruiter_id` | `uuid` |  |
| `applicant_id` | `uuid` |  |
| `scheduled_at` | `timestamptz` |  |
| `duration_minutes` | `int4` |  Nullable |
| `location` | `text` |  Nullable |
| `meeting_url` | `text` |  Nullable |
| `notes` | `text` |  Nullable |
| `status` | `text` |  |
| `updated_at` | `timestamptz` |  |
| `created_at` | `timestamptz` |  |
| `response_deadline` | `timestamptz` |  Nullable |
| `reminder_7d_sent_at` | `timestamptz` |  Nullable |
| `reminder_24h_sent_at` | `timestamptz` |  Nullable |
| `reminder_1h_sent_at` | `timestamptz` |  Nullable |

## Table `recommendation_runs`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `user_id` | `uuid` |  |
| `status` | `text` |  |
| `ranking_mode` | `text` |  Nullable |
| `seeker_input_hash` | `text` |  |
| `scoring_version` | `text` |  |
| `jev_model_version` | `text` |  Nullable |
| `jev_prompt_version` | `text` |  Nullable |
| `summary_model_version` | `text` |  Nullable |
| `summary_prompt_version` | `text` |  Nullable |
| `considered_jobs` | `int4` |  |
| `result_count` | `int4` |  Nullable |
| `summary_count` | `int4` |  Nullable |
| `failure_code` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |
| `started_at` | `timestamptz` |  Nullable |
| `completed_at` | `timestamptz` |  Nullable |
| `inputs_checked_at` | `timestamptz` |  Nullable |
| `refresh_claim_token` | `uuid` |  Nullable |
| `refresh_revision` | `int8` |  Nullable |
| `input_fingerprint` | `text` |  Nullable |
| `content_generated_at` | `timestamptz` |  Nullable |

## Table `recommendation_results`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `run_id` | `uuid` |  |
| `job_id` | `uuid` |  |
| `rank` | `int4` |  |
| `score` | `int4` |  |
| `match_score` | `int4` |  |
| `fit` | `jsonb` |  Nullable |
| `fit_error` | `text` |  Nullable |
| `skill_match` | `jsonb` |  Nullable |
| `reasons` | `jsonb` |  |
| `summary` | `text` |  Nullable |
| `seeker_input_hash` | `text` |  |
| `job_input_hash` | `text` |  |
| `job_input_checked_at` | `timestamptz` |  |
| `fit_generated_at` | `timestamptz` |  Nullable |

## Table `recommendation_refresh_state`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `user_id` | `uuid` | Primary |
| `requested_revision` | `int8` |  |
| `requested_at` | `timestamptz` |  |
| `completed_revision` | `int8` |  |
| `claim_token` | `uuid` |  Nullable |
| `claimed_revision` | `int8` |  Nullable |
| `lease_expires_at` | `timestamptz` |  Nullable |
| `claimed_posting_revision` | `int8` |  Nullable |
| `completed_posting_revision` | `int8` |  |
| `attempt_count` | `int4` |  |
| `max_attempts` | `int4` |  |
| `attempted_seeker_revision` | `int8` |  Nullable |
| `attempted_posting_revision` | `int8` |  Nullable |
| `next_attempt_at` | `timestamptz` |  |
| `last_failure_code` | `text` |  Nullable |
| `manual_refresh_pending` | `bool` |  |
| `last_manual_refresh_at` | `timestamptz` |  Nullable |

## Table `recommendation_posting_state`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `singleton` | `bool` | Primary |
| `revision` | `int8` |  |
| `changed_at` | `timestamptz` |  |

## Table `recommendation_refresh_preferences`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `user_id` | `uuid` | Primary |
| `enabled` | `bool` |  |
| `updated_at` | `timestamptz` |  |

## Table `recommendation_provider_policies`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `provider` | `text` | Primary |
| `enabled` | `bool` |  |
| `daily_call_limit` | `int4` |  |
| `user_daily_call_limit` | `int4` |  |
| `concurrent_call_limit` | `int4` |  |

## Table `recommendation_provider_daily_usage`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `provider` | `text` | Primary |
| `usage_day` | `date` | Primary |
| `calls` | `int4` |  |

## Table `recommendation_provider_user_usage`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `provider` | `text` | Primary |
| `usage_day` | `date` | Primary |
| `user_id` | `uuid` | Primary |
| `calls` | `int4` |  |

## Table `recommendation_provider_call_leases`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `token` | `uuid` | Primary |
| `provider` | `text` |  |
| `user_id` | `uuid` |  |
| `expires_at` | `timestamptz` |  |

## RLS Policies

### `profile_education`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can view their applicants' education` | SELECT | authenticated | PERMISSIVE | `recruiter_can_view_profile(profile_id)` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add own education` | INSERT | authenticated | PERMISSIVE | — | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can delete own education` | DELETE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |
| `Users can update own education` | UPDATE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can view own education` | SELECT | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |

### `profile_experience`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can view their applicants' experience` | SELECT | authenticated | PERMISSIVE | `recruiter_can_view_profile(profile_id)` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add own experience` | INSERT | authenticated | PERMISSIVE | — | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can delete own experience` | DELETE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |
| `Users can update own experience` | UPDATE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can view own experience` | SELECT | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |

### `profile_skills`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can view their applicants' skills` | SELECT | authenticated | PERMISSIVE | `recruiter_can_view_profile(profile_id)` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add own skills` | INSERT | authenticated | PERMISSIVE | — | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can delete own skills` | DELETE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |
| `Users can update own skills` | UPDATE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can view own skills` | SELECT | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |

### `profile_projects`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can view applicant projects` | SELECT | authenticated | PERMISSIVE | `recruiter_can_view_profile(profile_id)` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add own projects` | INSERT | authenticated | PERMISSIVE | — | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can delete own projects` | DELETE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |
| `Users can update own projects` | UPDATE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can view own projects` | SELECT | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |

### `profile_project_links`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Authorized users can view project links` | SELECT | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE (p.id = profile_project_links.project_id)))` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add links to own projects` | INSERT | authenticated | PERMISSIVE | — | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE ((p.id = profile_project_links.project_id) AND (p.profile_id = ( SELECT auth.uid() AS uid)))))` |
| `Users can delete links from own projects` | DELETE | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE ((p.id = profile_project_links.project_id) AND (p.profile_id = ( SELECT auth.uid() AS uid)))))` | — |
| `Users can update links on own projects` | UPDATE | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE ((p.id = profile_project_links.project_id) AND (p.profile_id = ( SELECT auth.uid() AS uid)))))` | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE ((p.id = profile_project_links.project_id) AND (p.profile_id = ( SELECT auth.uid() AS uid)))))` |

### `profile_project_images`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Authorized users can view project images` | SELECT | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE (p.id = profile_project_images.project_id)))` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add images to own projects` | INSERT | authenticated | PERMISSIVE | — | `((storage_path ~~ ((((( SELECT auth.uid() AS uid))::text \|\| '/'::text) \|\| (project_id)::text) \|\| '/%'::text)) AND (EXISTS ( SELECT 1    FROM profile_projects p   WHERE ((p.id = profile_project_images.project_id) AND (p.profile_id = ( SELECT auth.uid() AS uid))))))` |
| `Users can delete images from own projects` | DELETE | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE ((p.id = profile_project_images.project_id) AND (p.profile_id = ( SELECT auth.uid() AS uid)))))` | — |
| `Users can update images on own projects` | UPDATE | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE ((p.id = profile_project_images.project_id) AND (p.profile_id = ( SELECT auth.uid() AS uid)))))` | `(EXISTS ( SELECT 1    FROM profile_projects p   WHERE ((p.id = profile_project_images.project_id) AND (p.profile_id = ( SELECT auth.uid() AS uid)))))` |

### `profile_preference_languages`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can view applicant preference languages` | SELECT | authenticated | PERMISSIVE | `recruiter_can_view_profile(profile_id)` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add own preference languages` | INSERT | authenticated | PERMISSIVE | — | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can delete own preference languages` | DELETE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |
| `Users can update own preference languages` | UPDATE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can view own preference languages` | SELECT | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |

### `profile_preferences`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can view applicant preferences` | SELECT | authenticated | PERMISSIVE | `recruiter_can_view_profile(profile_id)` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add own preferences` | INSERT | authenticated | PERMISSIVE | — | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can delete own preferences` | DELETE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |
| `Users can update own preferences` | UPDATE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | `(( SELECT auth.uid() AS uid) = profile_id)` |
| `Users can view own preferences` | SELECT | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = profile_id)` | — |

### `candidate_evaluations`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters add evaluations for their own postings` | INSERT | authenticated | PERMISSIVE | — | `(EXISTS ( SELECT 1    FROM (applications a      JOIN job j ON ((j.id = a.job_id)))   WHERE ((a.id = candidate_evaluations.application_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid)))))` |
| `Recruiters update evaluations for their own postings` | UPDATE | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM (applications a      JOIN job j ON ((j.id = a.job_id)))   WHERE ((a.id = candidate_evaluations.application_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid)))))` | `(EXISTS ( SELECT 1    FROM (applications a      JOIN job j ON ((j.id = a.job_id)))   WHERE ((a.id = candidate_evaluations.application_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid)))))` |
| `Recruiters view evaluations for their own postings` | SELECT | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM (applications a      JOIN job j ON ((j.id = a.job_id)))   WHERE ((a.id = candidate_evaluations.application_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid)))))` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |

### `job_requirements`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters manage their own posting requirements` | ALL | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM job j   WHERE ((j.id = job_requirements.posting_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid)))))` | `(EXISTS ( SELECT 1    FROM job j   WHERE ((j.id = job_requirements.posting_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid)))))` |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |

### `profiles`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can view their applicants' profiles` | SELECT | authenticated | PERMISSIVE | `recruiter_can_view_profile(id)` | — |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can update own profile` | UPDATE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = id)` | `(( SELECT auth.uid() AS uid) = id)` |
| `Users can view own profile` | SELECT | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = id)` | — |

### `resumes`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can view submitted resume metadata` | SELECT | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM (applications a      JOIN job j ON ((j.id = a.job_id)))   WHERE ((a.resume_id = resumes.id) AND (a.applicant_id = resumes.user_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid)))))` | — |
| `Require completed MFA for resume access` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can add own resumes` | INSERT | authenticated | PERMISSIVE | — | `(( SELECT auth.uid() AS uid) = user_id)` |
| `Users can delete own resumes` | DELETE | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = user_id)` | — |
| `Users can update resume` | UPDATE | authenticated | PERMISSIVE | `(auth.uid() = user_id)` | `(auth.uid() = user_id)` |
| `Users can view own resumes` | SELECT | authenticated | PERMISSIVE | `(( SELECT auth.uid() AS uid) = user_id)` | — |

### `profiles_public`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `job_seekers_can_view_recruiter_name` | SELECT | authenticated | PERMISSIVE | `true` | — |

### `job`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Job seekers and recruiters can view job postings` | SELECT | authenticated | PERMISSIVE | `true` | — |
| `Recruiters can create job postings` | INSERT | authenticated | PERMISSIVE | — | `((recruiter_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'recruiter'::text)))))` |
| `Recruiters can delete their job posting` | DELETE | authenticated | PERMISSIVE | `((recruiter_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'recruiter'::text)))))` | — |
| `Recruiters can update job postings` | UPDATE | authenticated | PERMISSIVE | `((recruiter_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'recruiter'::text)))))` | `((recruiter_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'recruiter'::text)))))` |
| `Require completed MFA for job delete` | DELETE | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | — |
| `Require completed MFA for job insert` | INSERT | authenticated | RESTRICTIVE | — | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Require completed MFA for job update` | UPDATE | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |

### `applications`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Job seekers and recruiters can view applications for each job ` | SELECT | authenticated | PERMISSIVE | `(((applicant_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'job_seeker'::text))))) OR ((EXISTS ( SELECT 1    FROM job j   WHERE ((j.id = applications.job_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid))))) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'recruiter'::text))))))` | — |
| `Job seekers can attach their own cover letter` | UPDATE | authenticated | PERMISSIVE | `((applicant_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'job_seeker'::text)))))` | `((applicant_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'job_seeker'::text)))))` |
| `Job seekers can submit their application ` | INSERT | authenticated | PERMISSIVE | — | `((applicant_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'job_seeker'::text)))))` |
| `Job seekers can withdraw their application` | DELETE | authenticated | PERMISSIVE | `((applicant_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'job_seeker'::text)))))` | — |
| `Recruiters can change application status` | UPDATE | authenticated | PERMISSIVE | `((EXISTS ( SELECT 1    FROM job j   WHERE ((j.id = applications.job_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid))))) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'recruiter'::text)))))` | `((EXISTS ( SELECT 1    FROM job j   WHERE ((j.id = applications.job_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid))))) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'recruiter'::text)))))` |
| `Require completed MFA for account data` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |

### `recommendation_refresh_preferences`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Seekers read own refresh preferences` | SELECT | authenticated | PERMISSIVE | `((user_id = ( SELECT auth.uid() AS uid)) AND ( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed) AND (EXISTS ( SELECT 1    FROM profiles profile   WHERE ((profile.id = recommendation_refresh_preferences.user_id) AND (profile.role = 'job_seeker'::text)))))` | — |

### `notifications`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `notifications_require_mfa` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `notifications_select_own` | SELECT | authenticated | PERMISSIVE | `(recipient_id = ( SELECT auth.uid() AS uid))` | — |
| `notifications_update_own` | UPDATE | authenticated | PERMISSIVE | `(recipient_id = ( SELECT auth.uid() AS uid))` | `(recipient_id = ( SELECT auth.uid() AS uid))` |

### `interviews`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Recruiters can create interviews` | INSERT | authenticated | PERMISSIVE | — | `((recruiter_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = ( SELECT auth.uid() AS uid)) AND (p.role = 'recruiter'::text)))) AND (EXISTS ( SELECT 1    FROM (applications a      JOIN job j ON ((j.id = a.job_id)))   WHERE ((a.id = interviews.application_id) AND (a.applicant_id = interviews.applicant_id) AND (j.recruiter_id = ( SELECT auth.uid() AS uid)) AND (j.id = ( SELECT applications.job_id            FROM applications           WHERE (applications.id = interviews.application_id)))))))` |
| `Recruiters can update their interviews` | UPDATE | authenticated | PERMISSIVE | `(recruiter_id = ( SELECT auth.uid() AS uid))` | `(recruiter_id = ( SELECT auth.uid() AS uid))` |
| `Require completed MFA for interviews` | ALL | authenticated | RESTRICTIVE | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` | `( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed)` |
| `Users can view their own interviews` | SELECT | authenticated | PERMISSIVE | `((recruiter_id = ( SELECT auth.uid() AS uid)) OR (applicant_id = ( SELECT auth.uid() AS uid)))` | — |

### `recommendation_results`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Job seekers read own recommendation results` | SELECT | authenticated | PERMISSIVE | `(( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed) AND (EXISTS ( SELECT 1    FROM recommendation_runs r   WHERE ((r.id = recommendation_results.run_id) AND (r.user_id = ( SELECT auth.uid() AS uid)) AND (EXISTS ( SELECT 1            FROM profiles p           WHERE ((p.id = r.user_id) AND (p.role = 'job_seeker'::text))))))))` | — |

### `recommendation_runs`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `Job seekers read own recommendation runs` | SELECT | authenticated | PERMISSIVE | `((user_id = ( SELECT auth.uid() AS uid)) AND ( SELECT private.careerconnect_mfa_allowed() AS careerconnect_mfa_allowed) AND (EXISTS ( SELECT 1    FROM profiles p   WHERE ((p.id = recommendation_runs.user_id) AND (p.role = 'job_seeker'::text)))))` | — |



| Entity | Purpose and relationships |
|---|---|
| **`auth.users`** | Supabase-managed user identities. A CareerConnect profile references the corresponding authentication user. |
| **`profiles`** | Core user information and role. Profiles connect users to postings, applications, resumes, and profile details. |
| **`profiles_public`** | A separate representation of selected profile information, distinct from the full account record. |
| **Profile detail tables** | Skills, education, experience, preferences, and projects associated with a profile. Projects can have related links and images. |
| **`job`** | Job postings. Each posting belongs to a recruiter and can receive multiple applications. |
| **`resumes`** | Resume metadata and storage references. Each resume belongs to a user and can be referenced by applications. |
| **`applications`** | Connects an applicant, a job, and a selected resume. Stores application status and an optional cover-letter reference. |
| **`job_requirements`** | Requirements associated with a posting and used for candidate evaluation. |
| **`candidate_evaluations`** | Saved candidate evaluation data associated with applications. |
| **`interviews`** | Interview details connected to an application, recruiter, and applicant. |
| **`notifications`** | Messages belonging to a recipient, with optional references to a job, application, or interview. |
| **`recommendation_runs`** | Records attempts to generate recommendations for a job seeker. |
| **`recommendation_results`** | Individual job recommendations belonging to a recommendation run. |

The central relationship is the application: it connects a job seeker to a recruiter’s posting and the resume used to apply.

The migration history is the source of truth for the schema. Later migrations can change definitions and permissions introduced by earlier ones.

See [database migrations](https://github.com/Ionnerss/CareerConnect/tree/main/supabase/migrations).

## Authentication, Authorization, and Data Access

Access control is enforced at several levels.

| Boundary | Controls |
|---|---|
| **Protected pages** | Session checks and MFA redirects where required. |
| **Server Actions and API routes** | Input validation, identity checks, and applicable role, ownership, and MFA checks. |
| **Database rows** | Row-Level Security policies determine which records a user can access. |
| **Database mutations** | Column permissions, constraints, triggers, and database functions restrict permitted changes. |
| **Stored files** | Storage policies control access to uploaded objects. |
| **External AI services** | Provider credentials remain on the server; application code selects the data sent. |

Job seekers access their own protected account data. Recruiter access to applicant information is tied to applications submitted to their postings.

The Supabase publishable key is used with session-based access policies. The service-role key has elevated privileges and bypasses Row-Level Security, so it is reserved for trusted server operations. Those operations must independently establish the correct user and permitted action.

AI payloads are built from selected profile and job fields. Dedicated fields such as applicant names, email addresses, and phone numbers are omitted from scoring inputs. Free-text descriptions should still be treated as potentially containing personal information.

## Important Design Decisions

The following decisions explain how responsibilities are divided and the benefits of that structure.

| Decision | Reason and tradeoff |
|---|---|
| **Keep the interface and server logic in one Next.js application** | Allows shared types and feature code without maintaining a separate backend application. Browser and server responsibilities still need clear boundaries. |
| **Use Supabase for authentication, database, and storage** | Provides connected services for the application’s core needs. Correct policy configuration remains essential. |
| **Use a relational database** | Fits the relationships between users, postings, applications, resumes, and interviews. Foreign keys and constraints help maintain consistency. |
| **Enforce important rules in the database** | Protects data even when requests bypass the normal interface or arrive concurrently. Application validation also provides clearer feedback. |
| **Separate file contents from metadata** | Keeps uploaded documents in Storage while allowing database records to track ownership and application references. |
| **Call AI providers from the server** | Keeps credentials out of browser code and centralizes input preparation, response validation, and failure handling. |
| **Combine rule-based matching with AI evaluation** | Provides a predictable starting score and fallback behaviour when an evaluation fails. |
| **Persist recommendation runs and results** | Allows saved results to be read without another AI request. Complete results are published together, and a failed attempt does not replace an earlier successful run. |
| **Separate MFA enrollment from enforcement** | Users can choose to enroll MFA; once enrolled, the system requires verification for protected access. |

## Repository Directory Map

| Path | Contents |
|---|---|
| `web/` | Next.js application and application-level configuration. |
| `web/src/app/` | Pages, layouts, Server Actions, and API routes. |
| `web/src/app/api/` | HTTP endpoints for features such as recommendations, candidate comparison, and image operations. |
| `web/src/components/` | Shared and feature-specific React components. |
| `web/src/lib/` | Feature logic, data access, validation, authentication helpers, and AI integrations. |
| `web/src/lib/supabase/` | Browser, server, session, and privileged Supabase clients. |
| `web/src/lib/validations/` | Validation schemas. |
| `web/src/proxy.ts` | Entry point for request-level session handling. |
| `web/src/**/*.test.ts` and `*.test.tsx` | Tests stored alongside application code. |
| `web/scripts/` | Supporting development and reporting scripts. |
| `supabase/migrations/` | Versioned database schema, permissions, policies, functions, and triggers. |
| `supabase/tests/database/` | Database tests. |
| `supabase/config.toml` | Local Supabase configuration. |
| `docs/` | Technical documentation for AI features and recommendation persistence. |
| `Meeting Minutes/` | Team meeting records organized by sprint. |
| `AI_Log/` | Records of AI assistance used during development. |
| `.github/workflows/` | Continuous integration and repository automation. |
| `README.md` | Project overview, workflow, and initial setup instructions. |

## Current Architectural Limits

For the documented `main` branch:

- Recommendation generation runs on demand. Scheduled background refresh and per-user request limits are not part of this version.
- Candidate evaluations can become stale after profile changes; a forced rescore is available.
- A time-based retention policy for old recommendation runs has not been implemented.
- AI availability depends on provider credentials, connectivity, and service limits. Manual job search and application submission do not depend on AI.
- Repository code describes the available implementation. Deployment configuration and applied database migrations determine which capabilities are active in a particular environment.