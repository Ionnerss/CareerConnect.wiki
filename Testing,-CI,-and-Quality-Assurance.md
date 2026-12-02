# Testing, CI, and Quality Assurance

CareerConnect uses automated tests, acceptance-test scenarios, and continuous integration to check functionality, database permissions, and code quality.

## Testing Strategy

| Test category | Purpose |
|---|---|
| Unit tests | Use Vitest to check validation, calculations, and application logic. |
| Component and API tests | Check interface behaviour and server responses, including loading, errors, and authentication. |
| Database tests | Use pgTAP through Supabase to check database rules, access permissions, and migrations. |
| Acceptance tests | Define the user workflows and expected behaviour used to verify features. |
| AI tests | Check output validation, scoring, fallback behaviour, and provider failures. |

## Unit-Test Example

**Feature:** Job posting validation.

- **Scenario:** A recruiter enters a negative salary, such as `-5`.
- **Expected result:** Validation rejects the salary.
- **Rule checked:** A supplied salary must be greater than zero, preventing invalid values from reaching the database.

[Test source](https://github.com/Ionnerss/CareerConnect/blob/dev/web/src/lib/validations/job-posting.test.ts)

## Acceptance-Test Example

**Feature:** Application history — [AT #9](https://github.com/Ionnerss/CareerConnect/issues/371).

**Workflow:** A job seeker signs in and opens their application history.

**Acceptance criteria:**

- Ongoing and past applications are available.
- Each application identifies the associated job posting and current status.
- Application information is accurate.
- The user cannot see another user's applications.

These criteria define the acceptance scenario; automated CI results alone do not confirm that the manual workflow was completed.

## AI Testing

Recommendation tests cover:

- Missing or incomplete job information.
- Malformed AI responses and fallback behaviour.
- Prompt-injection attempts in job postings and seeker information.
- Summary length limits and invalid output entries.
- Provider errors and unavailable request budgets.
- Releasing reserved capacity after provider failures.
- Preventing publication when required cleanup fails.

Sources: [AI validation tests](https://github.com/Ionnerss/CareerConnect/blob/dev/web/src/lib/recommendations/ai-validation.test.ts) · [Provider budget tests](https://github.com/Ionnerss/CareerConnect/blob/dev/web/src/lib/recommendations/provider-budget.test.ts)

## Recent Test Results

The following results come from a successful CI run on **December 1, 2026**.

| Check | Result |
|---|---|
| Vitest | 2,248 tests passed across 149 files |
| Database tests | 309 tests passed across 32 files |
| ESLint | Passed |
| TypeScript checks | Passed |
| Production build | Passed |
| SonarQube scan step | Completed successfully |

[CI run and logs](https://github.com/Ionnerss/CareerConnect/actions/runs/46759666418) · [Tested commit: d771b77](https://github.com/Ionnerss/CareerConnect/commit/d771b77e88cb05dae5b524673e3f2e444a3a5ad3)

## Code Coverage

Coverage from the same run:

| Metric | Coverage |
|---|---:|
| Statements | 81.85% |
| Branches | 76.55% |
| Functions | 79.48% |
| Lines | 82.71% |

Vitest measures TypeScript and TSX application files under `web/src`, plus the recommendation-worker invocation script. Test files and type declarations are excluded.

Coverage summaries appear in GitHub Actions and supported PR comments. HTML reports are uploaded as artifacts, retained for 14 days.

Coverage gaps remain in areas such as the jobs page and shared UI components. Database tests are reported separately and are not included in these percentages.

[Coverage configuration](https://github.com/Ionnerss/CareerConnect/blob/dev/web/vitest.config.mts)

## Continuous Integration

GitHub Actions runs on pushes, pull requests targeting `dev` or `main`, and manual triggers.

**Web checks:**

1. Install dependencies.
2. Run ESLint and TypeScript checks.
3. Run Vitest with coverage.
4. Publish the coverage summary and report.
5. Run SonarQube analysis for eligible branches and pull requests.
6. Build the application.

**Database checks:**

1. Start local Supabase.
2. Rebuild the database from migrations.
3. Run the database tests.

[CI workflow](https://github.com/Ionnerss/CareerConnect/blob/dev/.github/workflows/ci.yml) · [Coverage publishing workflow](https://github.com/Ionnerss/CareerConnect/blob/main/.github/workflows/coverage-pages.yml)

### Failed Run Followed by a Successful Run

The `UnitTesting/resumes` branch had a CI run fail at the lint step. A later run on the same branch passed.

[Failed run](https://github.com/Ionnerss/CareerConnect/actions/runs/45507380879) · [Successful follow-up](https://github.com/Ionnerss/CareerConnect/actions/runs/45541449957)

## Static Analysis and Improvements

ESLint, TypeScript, and SonarCloud help identify coding errors, accessibility concerns, and maintainability issues.

For example, [PR #362](https://github.com/Ionnerss/CareerConnect/pull/362) addressed notification-related issues by:

- Fixing asynchronous Promise handling.
- Addressing an accessibility warning while preserving the native dialog element.
- Expanding notification tests and supporting dialog behaviour in the test environment.

The recent CI run completed its SonarQube scan successfully. The scan step completing is separate from the SonarCloud quality-gate result.

[SonarCloud dashboard](https://sonarcloud.io/dashboard?id=Ionnerss_CareerConnect) · [Analysis configuration](https://github.com/Ionnerss/CareerConnect/blob/dev/sonar-project.properties)

## Remaining Quality Limitations

- Some interface code and conditional paths still have limited coverage.
- The CI workflow does not run a full browser-based end-to-end test suite.
- Automated AI tests check controlled responses and failure handling; they do not prove that every live recommendation is useful or accurate.
- Acceptance-test execution results should be recorded separately from automated test results.
- Passing checks reduce regression risk but do not guarantee that the application is defect-free.