# Setup and Running the Application

This page explains how to install CareerConnect, configure its services, run the application, and verify the setup.

These instructions apply to the **`dev` branch**, checked on **December 1, 2026**. The application runs locally using Next.js and connects to either the team’s hosted Supabase project or a local Supabase instance.

> **Diagram placeholder:** Insert a setup diagram showing the local application connected to Supabase and the optional AI providers.

## 1. Prerequisites

| Requirement | Purpose |
|---|---|
| Git | Clone the repository and select the correct branch. |
| Node.js 24 and npm | Install dependencies and run the application. Node.js 24 matches the CI configuration. |
| Web browser | Access and test the application. |
| Supabase connection details | Connect to the team’s hosted project or a local instance. |
| Docker | Required only for running Supabase locally and executing database tests. |
| Authenticator application | Required when testing accounts with two-factor authentication enabled. |
| AI provider credentials | Required for the corresponding AI features. |

The database instructions use **Supabase CLI 2.122.1**, matching the repository’s database workflow. The commands below run it through `npx`.

## 2. Clone the Repository

Run:

```bash
git clone https://github.com/Ionnerss/CareerConnect.git
cd CareerConnect
git switch dev
```

Install the application dependencies:

```bash
cd web
npm ci
```

`npm ci` installs dependencies using the committed lockfile.

Application commands run from the `web` directory. Supabase commands run from the repository root, where the `supabase` directory is located.

To record the exact build being tested, run:

```bash
git rev-parse HEAD
```

Include this commit identifier when reporting setup problems or demonstration results.

## 3. Configure Environment Variables

Create a file named `.env.local` inside `web`.

For the basic application, add:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key

RECOMMENDATION_BACKGROUND_REFRESH_ENABLED=false
```

Replace the placeholders with values from the selected Supabase environment.

The repository also provides [`web/.env.example`](https://github.com/Ionnerss/CareerConnect/blob/dev/web/.env.example). When copying it, remove or comment out its introductory text and replace the relevant placeholders.

### Environment Variable Reference

| Variable | Purpose | When needed |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase API URL. | Required for the application. |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Public client key for the selected Supabase project. | Required for the application. |
| `AI_GATEWAY_API_KEY` | Access to Jev through Vercel AI Gateway. | Recruiter candidate comparison and AI recommendation ratings. |
| `GROQ_API_KEY` | Generates written recommendation summaries. | AI recommendation summaries. |
| `SUPABASE_SERVICE_ROLE_KEY` | Trusted server access for recommendation processing and persistence. | Recommendation backend. |
| `RECOMMENDATION_SUMMARY_MODEL` | Overrides the recommendation summary model. | Optional; the documented default is `openai/gpt-oss-20b`. |
| `RECOMMENDATION_WORKER_SECRET` | Authenticates requests to the scheduled recommendation worker. | Scheduled background processing. |
| `RECOMMENDATION_BACKGROUND_REFRESH_ENABLED` | Enables automatic recommendation processing. | Keep `false` until background processing is configured and verified. |

All variables except the two beginning with `NEXT_PUBLIC_` are server-only. Do not add that prefix to private keys.

Do not commit `.env.local` or place credentials in the wiki, issues, or pull requests. The service role key bypasses Supabase row-level security and must remain on the server.

Restart the development server after changing the configuration.

## 4. Configure the Database

Choose one of the following approaches.

### Option A: Use the Team’s Hosted Supabase Project

This is the simplest setup for running the application against the team’s existing environment.

1. Obtain the project URL and publishable key from the team.
2. Add them to `web/.env.local`.
3. If testing recommendations, obtain the matching service role key through the team’s approved private channel.
4. Confirm that the database contains the migrations required by the selected application branch.
5. Use designated test accounts and test data.

The URL and keys must belong to the same project.

Routine hosted migrations are deployed through the configured Supabase GitHub integration when changes merge into `dev`. A developer starting the application should not manually reset or rebuild the shared database.

See the [database development and deployment guide](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/database-workflow.md) for the deployment procedure.

### Option B: Run Supabase Locally

Use a local database for isolated development, migration testing, and database tests.

Start Docker, then run these commands from the repository root:

```bash
npx supabase@2.122.1 start
npx supabase@2.122.1 db reset --local --no-seed
npx supabase@2.122.1 status
```

The reset command deletes the local database contents and rebuilds the database from the committed migrations.

Use the connection details reported by the CLI in `web/.env.local`:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_local_public_client_key
```

If testing recommendations, use the local instance’s service role key as well.

The repository’s local configuration provides:

| Service | Address |
|---|---|
| Supabase API | `http://127.0.0.1:54321` |
| Supabase Studio | `http://127.0.0.1:54323` |
| Local email testing interface | `http://127.0.0.1:54324` |

Seeding is disabled, so do not expect a populated demonstration dataset after a clean reset. Create test accounts and job postings through the application.

For local authentication testing, use `http://127.0.0.1:3000`, which matches the configured local Auth site URL.

### Database Changes

Create new migrations from the repository root:

```bash
npx supabase@2.122.1 migration new describe_your_change
```

Place the SQL changes in the generated file under `supabase/migrations/`, then rebuild and test locally:

```bash
npx supabase@2.122.1 db reset --local --no-seed
npx supabase@2.122.1 test db
```

Use new migrations to correct previously deployed changes. Do not edit deployed migration files or apply routine schema changes directly in the hosted SQL Editor.

## 5. Start the Application

From `web`, run:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

When using the local Supabase authentication configuration, open [http://127.0.0.1:3000](http://127.0.0.1:3000) instead and use that hostname consistently.

To stop the server, press `Ctrl+C` in its terminal.

### Run a Production Build Locally

From `web`, run:

```bash
npm run build
npm run start
```

The build must complete successfully before starting the production server. Stop the development server first if it is using the same port.

## 6. Access the User Workflows

Create separate job-seeker and recruiter accounts to test both sides of the application. Separate browser profiles make it easier to keep both accounts signed in during testing.

The account’s stored database role determines its permissions. Selecting a different role on the login page does not change the account’s role.

### Job Seeker

1. Open `/auth/signup` and select the job-seeker role.
2. Create an account and complete email confirmation if the selected Supabase environment requires it.
3. Sign in through `/auth/login`.
4. Complete the authenticator challenge if two-factor authentication is enabled.
5. Open the dashboard and complete the profile.

| Page | Path | Purpose |
|---|---|---|
| Dashboard | `/dashboard` | Access the job-seeker overview. |
| Profile | `/profile` | Add profile information, skills, education, and experience. |
| Resume management | `/upload-resume` | Upload and manage resumes. |
| Job search | `/jobs` | Browse and filter available jobs. |
| Recommendations | `/jobs/recommendations` | View and refresh job recommendations. |
| Applications | `/application-status` | Track submitted applications. |
| Application analytics | `/application-status/analytics` | View application metrics. |
| Account security | `/account/security` | Manage two-factor authentication. |

To test an application, open an available job from `/jobs`, follow its application flow, and check the result under `/application-status`.

### Recruiter

1. Open `/auth/signup?as=recruiter`.
2. Create a recruiter account.
3. Sign in through `/auth/login?as=recruiter`.
4. Complete the authenticator challenge if enabled.
5. Open the recruiter jobs page.

| Page | Path | Purpose |
|---|---|---|
| Job management | `/recruiter/jobs` | View and manage the recruiter’s postings. |
| Create posting | `/recruiter/jobs/new` | Create a job posting. |
| Applicants | `/recruiter/jobs/<jobId>/applicants` | Review applicants and access candidate comparison. |
| Interviews | `/recruiter/interviews` | Manage interviews. |
| Notifications | `/recruiter/notifications` | View recruiter notifications. |
| Account | `/recruiter/account` | Access recruiter account information. |

Replace `<jobId>` with an existing posting identifier, or navigate to the applicants page through the interface.

For a complete test, create a posting as a recruiter, apply as a job seeker, then return to the recruiter account to review the application.

## 7. Configure the AI Features

AI configuration is additional to the basic Supabase setup. Manual job search and applications do not depend on the recommendation feature.

### Recruiter Candidate Comparison

Add the following to `web/.env.local`:

```dotenv
AI_GATEWAY_API_KEY=your_vercel_ai_gateway_key
```

Restart the application, then:

1. Sign in as a recruiter.
2. Open a posting with applicants.
3. Open its applicants page.
4. Add the job requirements.
5. Select **Compare top candidates**.

Use applicants with completed profiles so the comparison has meaningful information to evaluate.

See [Jev setup and key ownership](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/jev-setup.md) for provider configuration, privacy details, caching, and troubleshooting.

### Job Recommendations

Add the required server configuration:

```dotenv
AI_GATEWAY_API_KEY=your_vercel_ai_gateway_key
GROQ_API_KEY=your_groq_api_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

RECOMMENDATION_BACKGROUND_REFRESH_ENABLED=false
```

Then:

1. Confirm that the recommendation migrations are applied.
2. Confirm with the database maintainer that the required recommendation provider policies are enabled and have available quota.
3. Restart the application.
4. Sign in as a job seeker and complete the profile.
5. Ensure there are open jobs the account has not already applied to.
6. Open `/jobs/recommendations` and request a refresh.

On the documented `dev` version, manual refresh attempts processing immediately and can take several minutes. It uses the recommendation cache, provider budgets, and retry controls. Previously saved results remain available if a new attempt fails.

Manual refresh does not require the scheduled worker secret or automatic-processing flag. Provider credentials alone are insufficient if the database provider policies are disabled or their budgets are exhausted.

The Groq key enables generated summaries. When summaries cannot be generated, the feature can use code-generated explanations.

See:

- [Recommendation refresh rollout](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/recommendation-refresh-rollout.md) for the current refresh behaviour.
- [AI recommendation guide](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/ai-recommendations.md) for feature background and provider configuration.
- [Recommendation persistence contract](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/recommendation-persistence.md) for saved-result behaviour.

Some sections of the older AI recommendation guide describe behaviour before background refresh was implemented. Use the rollout guide and current implementation for refresh requirements.

### Optional Scheduled Background Processing

Scheduled processing requires a deployed application reachable by GitHub Actions.

| Location | Required configuration |
|---|---|
| Application environment | `RECOMMENDATION_BACKGROUND_REFRESH_ENABLED=true` |
| Application environment | A private `RECOMMENDATION_WORKER_SECRET` |
| GitHub Actions variable | `RECOMMENDATION_APP_URL` pointing to the deployed application |
| GitHub Actions variable | `RECOMMENDATION_DISPATCH_ENABLED=true` |
| GitHub Actions secret | The matching `RECOMMENDATION_WORKER_SECRET` |
| Repository | Recommendation refresh workflow available on `main` |
| Database | Enabled provider policies with available quota |

The workflow is configured for a 30-minute cadence. Configuration in the repository does not establish that scheduling is enabled in the deployed environment.

Follow the [rollout guide](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/recommendation-refresh-rollout.md) before enabling it. Keep automatic processing disabled for an initial local setup.

## 8. Run Tests and Quality Checks

### Application Checks

Run these commands from `web`:

| Command | Purpose |
|---|---|
| `npm run lint` | Run ESLint. |
| `npm run typecheck` | Generate Next.js types and check TypeScript. |
| `npm test` | Run the Vitest test suite once. |
| `npm run test:watch` | Run tests in watch mode. |
| `npm run test:coverage` | Run tests and generate coverage reports. |
| `npm run build` | Verify that the production build succeeds. |
| `npm run ci` | Run lint, type checking, tests, and the build in sequence. |

For the combined application check:

```bash
npm run ci
```

Coverage is a separate command:

```bash
npm run test:coverage
```

### Database Checks

With Docker running, execute from the repository root:

```bash
npx supabase@2.122.1 start
npx supabase@2.122.1 db reset --local --no-seed
npx supabase@2.122.1 test db
```

Database tests are stored in `supabase/tests/database/`.

Passing automated tests does not establish that real provider credentials, hosted configuration, or demonstration accounts work. Verify those through the relevant application workflows.

## 9. Troubleshooting

| Problem | What to check |
|---|---|
| `npm` is not recognized | Install Node.js and reopen the terminal. Use Node.js 24 to match CI. |
| `npm ci` fails | Confirm that the terminal is inside `web`, inspect the first error, and verify the Node.js version and package registry access. |
| Supabase configuration is missing | Confirm that the file is named `.env.local`, is inside `web`, and contains both required public variables. Restart the server. |
| Database connection or authentication fails | Verify that the URL and keys belong to the same Supabase instance and that the instance is running. |
| A page redirects to login | Sign in again and verify that the browser is using the intended hostname and environment. |
| A page redirects to the other role’s dashboard | Use an account with the correct stored role. The login role selector does not change permissions. |
| An authenticator challenge appears | Complete the challenge using the authenticator enrolled for that account. |
| Local authentication redirects to an unexpected address | Check the configured Auth site URL and redirect settings. The committed local site URL uses `127.0.0.1:3000`. |
| Local email does not arrive in a real inbox | Open the local email testing interface at `http://127.0.0.1:54324`. |
| Supabase fails to start locally | Confirm Docker is running and inspect the CLI output for container or port conflicts. |
| A table or database function is missing | Confirm the branch and database migrations match. Rebuild only the local database; coordinate hosted migration problems with the team. |
| No jobs or applicants appear | A clean local database has no seeded demonstration data. Create accounts, postings, and applications through the application. |
| Candidate comparison reports that AI scoring is not configured | Check `AI_GATEWAY_API_KEY` and restart the server. |
| Recommendation generation fails or remains pending | Check server credentials, migrations, provider policies, quota, and whether another attempt or retry delay is active. |
| Recommendations lack generated summaries | Check the Groq key and model configuration. Code-generated explanations may still be available. |
| Scheduled recommendations do not run | Verify the deployed worker configuration, GitHub variables and secret, workflow branch, and Actions logs. |
| Port 3000 is already in use | Stop the other server or select another port and update authentication redirect configuration as needed. |

## 10. Verify the Setup

Before using the application for a demonstration, confirm that:

- The intended branch and commit are checked out.
- The application starts and connects to the intended database.
- Job-seeker and recruiter accounts can sign in.
- Any enabled authenticator challenges can be completed.
- The recruiter can create a posting.
- The job seeker can find the posting and submit an application.
- The recruiter can view the submitted application.
- The AI features included in the demonstration work with the configured providers.
- Relevant application and database checks pass.

Use prepared test accounts and sample data for the demonstration.

## References

- [Repository README](https://github.com/Ionnerss/CareerConnect/blob/dev/README.md)
- [Application scripts](https://github.com/Ionnerss/CareerConnect/blob/dev/web/package.json)
- [Environment template](https://github.com/Ionnerss/CareerConnect/blob/dev/web/.env.example)
- [Database workflow](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/database-workflow.md)
- [Local Supabase configuration](https://github.com/Ionnerss/CareerConnect/blob/dev/supabase/config.toml)
- [Jev setup](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/jev-setup.md)
- [Recommendation refresh rollout](https://github.com/Ionnerss/CareerConnect/blob/dev/docs/recommendation-refresh-rollout.md)
- [CI workflow](https://github.com/Ionnerss/CareerConnect/blob/dev/.github/workflows/ci.yml)