# PackPlate CI evidence

## Latest verified main checks — November 28, 2026

Verified branch: `main`\
Verified commit: [`5fca940fb8dbe57a62fa953829815dd3efc92d76`](https://github.com/closeabigaile/PackPlate/commit/5fca940fb8dbe57a62fa953829815dd3efc92d76) (`Follow main for project badges`)\
Hosted result: **Tests, the main test-badge publisher, and Project 3 M0 passed**, attempt 1

| Check | Verified result | Evidence |
|---|---|---|
| Application tests | **389 backend + 85 ingestion = 474/474 passing; 0 skipped, failures, or errors** | [Tests run](https://github.com/closeabigaile/PackPlate/actions/runs/46215829026) |
| Frontend build and generated documentation | Production build passed; generated API/reference files match the code | [Tests run](https://github.com/closeabigaile/PackPlate/actions/runs/46215829026) |
| Project 3 M0 | Recorded outcomes reproduced and faulty controls checked: 6/6 authorized journeys and 0 unauthorized accesses in 21 denied attempts | [M0 run](https://github.com/closeabigaile/PackPlate/actions/runs/46215829003) |
| Test-badge publication | Published the measured `main` result to `ci-badges/tests/main.json` | [Publisher job](https://github.com/closeabigaile/PackPlate/actions/runs/46215829026/job/141199943701) |
| Coverage | Upload succeeded and Codecov processed the report; the combined Python coverage badge reads **89.62%** | [Codecov main report](https://app.codecov.io/github/closeabigaile/PackPlate/tree/main) |

The [retained test and coverage artifact](https://github.com/closeabigaile/PackPlate/actions/runs/46215829026/artifacts/15291074208)
contains the backend and ingestion JUnit reports and coverage XML files for
this exact commit. The counts above were read from those JUnit reports.
Artifacts have 30-day retention under the current workflow configuration.
The test count covers the two application pytest suites; M0 journeys and the
frontend build are reported separately. Codecov's number measures the
reported Python code, not frontend coverage.

### Main-branch badge configuration

Current-project build, test, coverage, Project 3 M0, style, format, and type
badges follow `main`. Coverage uploads authenticate with the configured
`CODECOV_TOKEN`; Codecov is reporting results for this fork. The test-count
badge reads `tests/main.json` from the dedicated `ci-badges` branch and does
not require a Gist token. Only pushes to `main` can update that feed, using
the publisher job's repository-scoped `GITHUB_TOKEN`. It keeps the latest
completed result visible while another run is pending and prevents an older
run from replacing a newer result. The previous cleanup feed is retained
separately as history. Historical upstream M0 badges keep their attribution.

The latest applicable main-branch checker runs also passed:
[Ruff](https://github.com/closeabigaile/PackPlate/actions/runs/46212317414) · [Black](https://github.com/closeabigaile/PackPlate/actions/runs/46212317420) · [ESLint](https://github.com/closeabigaile/PackPlate/actions/runs/46212317381) · [Prettier](https://github.com/closeabigaile/PackPlate/actions/runs/46212317404) · [Typecheck](https://github.com/closeabigaile/PackPlate/actions/runs/46212317410).
Those runs checked application revision
[`218edea`](https://github.com/closeabigaile/PackPlate/commit/218edea3e63184b54c955749628df587732e190e).
Their path filters do not rerun them for README, CI-evidence, or test-badge
publisher-only edits; the checked application/configuration files are
unchanged by this badge update.

The links above attest to the exact listed revision. Live main badges track
later completed runs. The earlier measurements below remain dated history.

## Historical hosted snapshot — November 28, 2026 (dev before Codecov setup)

Verified branch: `dev`\
Verified commit: [`7db9bcaf35bffe86c48825b2b03b761578da66d7`](https://github.com/closeabigaile/PackPlate/commit/7db9bcaf35bffe86c48825b2b03b761578da66d7) (`Update posters`)\
Hosted result: **Tests and Project 3 M0 passed**, attempt 1

| Workflow | Verified result | Evidence |
|---|---|---|
| Tests | Backend and ingestion tests, generated documentation check, and frontend production build passed | [Tests run](https://github.com/closeabigaile/PackPlate/actions/runs/46203585734) |
| M0 Project 3 | Recorded outcomes reproduced and faulty controls checked successfully | [M0 run](https://github.com/closeabigaile/PackPlate/actions/runs/46203585631) |

The Tests run also successfully saved its Python test and coverage reports.
The [report artifact](https://github.com/closeabigaile/PackPlate/actions/runs/46203585734/artifacts/15286369093)
contains the backend and ingestion JUnit results and coverage XML files.
Artifacts have 30-day retention under the current workflow configuration.

The test-count publication step was **skipped**: this fork does not have
`GIST_SECRET` or `TEST_BADGE_GIST_ID` configured. The coverage-upload step
completed, but the fork's Codecov badge returned **unknown** when checked;
`CODECOV_TOKEN` is not configured. The README therefore links to this fork's
verified CI reports for test counts and coverage. It does not use the
previous team's metric feeds to report current-project results.

The earlier revision
[`26ba31e91dba3cb51dcc4310e2f541ed023407b4`](https://github.com/closeabigaile/PackPlate/commit/26ba31e91dba3cb51dcc4310e2f541ed023407b4)
also passed the [Tests run](https://github.com/closeabigaile/PackPlate/actions/runs/46159544339)
and [M0 run](https://github.com/closeabigaile/PackPlate/actions/runs/46159544488)
on November 28. Both are retained as evidence for that exact revision.

These hosted results verify the committed revisions above. They do not
claim hosted verification of subsequent documentation edits on
`Abigail/project3-docs-cleanup`.

## Historical local validation — November 24, 2026

Recorded branch: `Abigail/documentation` (local worktree)\
Recorded base commit: `02a64d5e853ce8bd2924261b82c8e77a3f721459` (not pushed when recorded)\
Generated: 2026-11-24T21:16:01Z\
Local result at that time: **all local validation checks passed**\
Hosted status at that time: **pending**

The following measurements describe the November 24 local application and
workflow edits. Only
**Project 3 M0** is part of routine CI. The inherited M0 workflows are
manual-only, and their 148 instrument tests are outside the current
application test workflow. They were not run in this local verification.

The input files are identified by the source fingerprint in
[local-validation.json](ci-evidence/local-validation.json):
`5c15c87f005260fd0f0faf4a3da03892fc8769822a3088b779040e605f4bd461`. The checks used Python 3.12.10, Node 22.23.5, and Postgres
16.15 in an isolated Docker container, on macOS arm64. Hosted CI runs on
Ubuntu; these local results do not certify a future GitHub-hosted run.

| Check                                              | Local result                                                                                              |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Backend tests                                      | **389/389 passing**                                                                                       |
| Ingestion tests                                    | **85/85 passing**                                                                                         |
| Combined application tests                         | **474/474 passing; 0 skipped, failures, or errors**                                                       |
| Project 3 M0                                       | **6/6 authorized journeys; 0 unauthorized accesses in 21 denied attempts; both faulty controls detected** |
| Project 3 M0 recorded outcomes                     | reproduced; reliability and privacy targets met                                                           |
| Generated API/reference documentation              | success                                                                                                   |
| Python lint and syntax checks (Ruff)               | success                                                                                                   |
| Python format (Black)                              | success; 165 files checked                                                                                |
| Frontend format (Prettier)                         | success                                                                                                   |
| Frontend lint (ESLint)                             | success                                                                                                   |
| TypeScript type checking                           | success                                                                                                   |
| Frontend production build                          | success under Node 22                                                                                     |
| GitHub Actions workflow syntax (actionlint 1.7.12) | success                                                                                                   |
| Test-count output                                  | `message=474 passed`, `color=brightgreen`                                                                 |
| Optional badge configuration handling              | success for complete settings, missing token, missing gist ID, and both missing                           |

The production build initially could not download its configured Google
Fonts inside the restricted sandbox. It succeeded when that network access
was permitted. All results in the table are the final completed checks.

### Test-count scope

The **474** count in this local report is the backend and ingestion pytest total. Both
suites ran against a dedicated local Postgres database with
`REQUIRE_TEST_DB=1`; the JUnit reports record no skipped tests, failures, or
errors. The Project 3 evaluator's six journeys and 21 denied attempts are
reported separately and are not added to the pytest count. A frontend build
is not a frontend test suite; automated browser coverage is not claimed.

The earlier hosted **622** count included **148 inherited M0 instrument
tests**. The decrease to 474 reflects the requested CI scope change, rather
than a changed count of application tests. The original hosted count remains
recorded in [summary.json](ci-evidence/summary.json).

### Verified local Python coverage

| Measured scope                    | Line coverage | Covered / executable lines | Branch coverage      |
| --------------------------------- | ------------- | -------------------------- | -------------------- |
| Backend `app`                     | **96.94%**    | **2314/2387**              | **563/616 (91.40%)** |
| Ingestion and shared `db` modules | **82.40%**    | **1058/1284**              | **179/240 (74.58%)** |

These values come from the local `pytest-cov` XML reports. Line percentages
use covered executable lines divided by measured executable lines; branch
percentages use covered branches divided by measured branches. The
configuration enables branch coverage and excludes `*/tests/*`.

These are separate Python measurement scopes. They do not measure frontend
code, every repository line, or coverage of the Project 3 evaluator itself.
They are **local measurements**, not a claim about Codecov's hosted report.
The portable XML copies below retain the original counts and coverage hits;
machine hostnames are omitted and source roots are made repository-relative.

### Workflow changes prepared on November 24

- Project 3 M0 runs on pushes and pull requests. Both inherited M0 workflows
  run only when manually dispatched. Their source and historical results
  remain available.
- The Tests workflow runs the backend and ingestion suites, the generated-doc
  check, and the frontend build. The count and external coverage inputs use
  the two active Python suites.
- Test and coverage XML reports are configured as a GitHub Actions artifact
  with 30-day retention. This provides source measurements independently of
  an external coverage service.
- The gist badge publisher checks for both `GIST_SECRET` and
  `TEST_BADGE_GIST_ID` before attempting publication. Missing configuration is
  recorded in the run summary and the optional publishing step is skipped.
  It is not reported as a successful publication. Configured publication
  failures and application test failures still fail the workflow.

Workflow syntax and the configuration branches were checked locally. At the
time of this report, artifact upload and any configured gist publication
were awaiting hosted verification. The latest hosted results above confirm
artifact upload and the skipped badge-publication path.

## Historical hosted snapshot — November 22, 2026

Branch: `dev`\
Commit: [`eeefa498df914ebec1c1ceb65f22b12304f129c7`](https://github.com/closeabigaile/PackPlate/commit/eeefa498df914ebec1c1ceb65f22b12304f129c7)\
Run date: November 22, 2026 (UTC), attempt 1\
[GitHub Actions Tests run #22](https://github.com/closeabigaile/PackPlate/actions/runs/45071945540)

That earlier run reported **622 passed**, but the overall Tests workflow
failed at **Update test badge**, with **“Missing auth secret.”** The source
annotation and step statuses are preserved in
[steps.json](ci-evidence/steps.json). The later workflow guard addresses the
missing-configuration path; the earlier hosted result remains a failure.

The older snapshot's workflow list includes the inherited M0 runs that were
active at that time. It is retained as historical evidence and does not
represent the current required M0 scope. Its numeric hosted coverage was not
verified: the run retained no Actions artifacts, and the Codecov commit
lookup returned 404. The local coverage above is a separate measurement.

## Historical supporting reports

- [local-validation.json](ci-evidence/local-validation.json): November 24 local
  check results, tool versions, M0 outcomes, coverage, and source hashes.
- [Backend JUnit report](ci-evidence/local/backend.xml).
- [Ingestion JUnit report](ci-evidence/local/ingestion.xml).
- [Backend coverage XML](ci-evidence/local/coverage-backend.xml).
- [Ingestion/database coverage XML](ci-evidence/local/coverage-ingestion.xml).
- [summary.json](ci-evidence/summary.json): the earlier hosted run snapshot,
  including its exact commit, attempts, and publication failure.
- [steps.json](ci-evidence/steps.json): earlier hosted Tests and Project 3 M0
  job/step metadata and failure annotation.

The November 24 local report was prepared before its workflow edits were
committed or pushed and before the README badge sources were updated. Its
measurements and supporting files remain as dated historical evidence.
The latest verified hosted revisions and runs are listed at the top of this
document.
