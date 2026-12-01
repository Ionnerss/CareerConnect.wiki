# Development Workflow and Code Review

## Branching Strategy

- **main:** Stable code intended for releases.
- **dev:** Integration branch where completed features are combined and tested.
- **Personal/feature branches:** Used for individual tasks before opening a pull request into `dev`.

Once a release is ready, `dev` is merged into `main`.

## From Issue to Merge

1. Create a user story and break it into assigned tasks.
2. Work on the task in a personal or feature branch.
3. Implement the changes and run the relevant tests.
4. Open a pull request into `dev`, linking the issue and describing the changes and testing.
5. Have another team member review the code and test its behaviour.
6. Address feedback through follow-up commits and rerun checks.
7. Merge the reviewed changes, close the completed task, and update the user story.

## Review Expectations and Merge Criteria

Before merging, reviewers should check that:

- The changes meet the task requirements.
- The code is understandable and fits the existing application.
- Relevant tests cover the changes and important failure cases.
- Review concerns have been addressed.
- Automated checks pass, including applicable tests, lint, type checking, and the SonarQube quality gate.
- Someone other than the author has approved the PR.

## Discussions and Decisions

Issues describe the work, while PR descriptions, review comments, and follow-up replies record implementation decisions. Authors explain how feedback was addressed and why an alternative suggestion was not adopted.

For example, the discussion in [PR #383](https://github.com/Ionnerss/CareerConnect/pull/383) covered manual recommendation refresh, scheduled processing limits, and database migration checks.

## Code Review Example: AI Recommendation Refresh

[PR #383 — Recommendation background refresh and caching](https://github.com/Ionnerss/CareerConnect/pull/383) implements [Task #201](https://github.com/Ionnerss/CareerConnect/issues/201).

- **Description:** Explains background processing, cached recommendations, provider limits, testing, and rollout requirements.
- **Reviewer feedback:** YousefAkay identified that manual refresh depended on the scheduled worker, potentially making users wait 30 minutes or longer. The review also requested a migration dry run.
- **Follow-up changes:** The author added immediate processing for manual refresh while retaining the existing caching and safety checks. See the [fix commit](https://github.com/Ionnerss/CareerConnect/commit/e6da181e0f15705178c3ad0d074db8740723d684).
- **Decision recorded:** The scheduled batch remained at one seeker because processing three sequentially could exceed the execution time limit. See the [author’s response](https://github.com/Ionnerss/CareerConnect/pull/383#issuecomment-7314793616).
- **Database verification:** The author reported a successful dry run listing 19 pending migrations, without applying them. See the [verification comment](https://github.com/Ionnerss/CareerConnect/pull/383#issuecomment-7314700238).
- **Approval:** Errattech approved the PR independently of its author, Ionnerss.
- **Passing checks:** [Web checks passed](https://github.com/Ionnerss/CareerConnect/actions/runs/46671223576/attempts/1), and the [SonarQube quality gate passed](https://github.com/Ionnerss/CareerConnect/pull/383#issuecomment-7314888866) before merging into `dev`.

The review improved the user experience by removing the scheduled-worker wait from manual refresh. It also prompted migration verification and documented the reasons for keeping the scheduled batch small. Hosted deployment verification remained pending at merge time.