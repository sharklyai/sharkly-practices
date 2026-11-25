# API testing on every release

We maintain the endpoint definitions, the endpoint cases, and the test scenarios of Sharkly in Apidog. As requirements started to ship faster, the testing team found itself checking the same thing again and again: which endpoints did this submission change, and can the existing cases still verify the new behavior?

We are a product and engineering team that works in Sharkly. A Sharkly task is a work order that holds the requirement, the discussion, and the result. An Agent is an AI teammate that can read the task, analyze the code, and call tools to do the work. We have the Agent that maintains the API tests take over from the moment a requirement is submitted for QA. For the version on the test environment, it completes the definitions, completes the scenarios, runs the tests, and writes the results back to the original requirement. Only after the release does it merge the matching Apidog branch back into the main branch.

> **Screenshot pending** (AR-01): An architecture diagram of the flow: the requirement, the API analysis on it, the version task, the Apidog test branch, the write-back to the requirement, and the merge after the release. [Capture notes](../SCREENSHOTS.md#ar-01).

The full instructions of the Agent, whose name is April, are in [agents/april.md](../agents/april.md).

## A requirement moves to Ready for QA, and the analysis starts

When the owner of a requirement moves the task to Ready for QA, an Autopilot in Sharkly starts the API case Agent. An Autopilot is a rule that hands out work on an event or on a schedule. The event here is a change in task status, and the object of the analysis is the requirement that triggered it.

April first reads the requirement text, the comments, and the linked commits, and confirms which branch the code is on and which environment it targets. When the server side changed, it follows the changed files to the handler functions, and from there to the routes, and lists the endpoints that were added, changed, or deprecated. It then reads the endpoint definitions and the scenario steps in Apidog and judges whether the existing cases test the new behavior.

When the analysis is done, April leaves an "API test analysis" comment under the original requirement. It says first whether new cases are needed. The conclusion falls into four kinds:

- **No new cases needed.** There was no endpoint change, or the comment says why the existing cases are enough.
- **New cases needed.** The comment lists the scenarios, the order of operations, and the reason for each.
- **New cases needed, but the endpoint cannot be reached.** The comment says which condition is missing, and what has to be verified by hand.
- **Uncertain.** The comment states the questions that need an answer.

The comment also says what changed, how the endpoints changed, and what the existing cases already test. Even when no endpoint is new, a new authorization rule or a new field in the response may need verifying.

This step only reads Apidog. It writes no endpoints, cases, or scenarios. The changes are left to the version task.

> **Screenshot pending** (AR-02): The "API test analysis" comment under a requirement. [Capture notes](../SCREENSHOTS.md#ar-02).

## The test environment build finishes, and April creates a version task

April starts adding cases and running tests only after the test environment has been built. We receive the build notices in Slack. When the test environment has a new successful build, or when the status of a build changes from building to succeeded, an Agent connected to the Slack CLI notifies April. It acts as a user, because Slack does not let one bot mention another.

When it receives the notice, April creates an "API test case generation" version task under the parent task that owns the incremental maintenance of the version, and assigns the task to itself. The colleagues who need to follow it are added as watchers. The version task is the work order for the API testing of that build. Its body states the version identifier, the code branch, the Apidog project and environment, the test branch strategy, and the execution plan.

When the task exists, April replies with its link in the thread of the build notice. From then on, the generation of the cases, the runs, and the report all happen in the task. The task moves from Not started to In progress, and its progress and result can be found there.

> **Screenshot pending** (AR-03): The reply with the link to the version task, in the thread of the build notice. [Capture notes](../SCREENSHOTS.md#ar-03).

## Inside the version task

### Scope, and an Apidog branch

Inside the task, April first works out which requirements the version contains. It then reads the API analysis on each one, and filters out the ones that need new cases.

April puts the link to each requirement, the conclusion of its API analysis, and whether it needs new cases into a basis table in the body of the version task. The added tests and the write-back of the results both follow that table line by line.

Once the scope is settled, April creates the Apidog test branch for the version, following the team convention, and records the source branch and the version in the task. Generation, execution, and reporting all use that branch. Test changes that have not shipped are never written straight into the main branch.

### Endpoints, scenarios, and suites

April changes Apidog according to the items in the basis table. When an endpoint definition is missing, it records the endpoint from the server route first. When an existing definition does not match the actual request and response, it corrects the definition first, and then adds the cases.

One of our runs fixed exactly that kind of error. The response actually returned an object while Apidog said string, and the scenarios that referenced it kept reporting a structural mismatch. After the definition was corrected, the referencing scenarios had to be saved again, so that they stopped using the old snapshot.

Before writing, April reads the official Apidog Skill documentation, looks up the data structure of the entity, validates the content it is about to submit, and reads it back after writing. New resources are created directly on the version branch. To change an existing endpoint, scenario, or suite, it first selects it from the source branch, keeps its resource ID, and then changes it.

A check that needs a login, data creation, a read through another endpoint, and data cleanup is organized as a test scenario. Every scenario references the shared data-preparation scenario, Setup, so that none of them writes its own login flow. We also add each new scenario to a suitable test suite, so that it runs together with the others. A scenario that is merely created is not necessarily reached by the regression.

That task had both new scenarios and changes to existing ones. The delivery list states them separately, so that not every change is counted as a new case.

> **Screenshot pending** (AR-04): The delivery list of the version task for v0.4.454, with the new scenarios and the changed scenarios listed separately. [Capture notes](../SCREENSHOTS.md#ar-04).

### The runs, and the total report

April first runs the full main-flow regression, and then each scenario that this version added or changed. When scenarios run serially one after another, it adds `--carry-runtime-variables`, so that the login state and the data variables obtained earlier are passed to the scenarios that follow. The detailed report keeps the branch of this run, so that nobody opens it and takes it for a result from the main branch.

When a test fails, April reads the code and the actual response first. It separates an unavailable environment, a product problem, a case or a definition that is out of date, and a behavior change that really needs a person to confirm. When confirmation is needed, April explains the intent of the change, its scope, and its compatibility risk before it asks. It does not simply write "please confirm". This API flow only reports problems. It does not create bugs automatically.

The version task is left with four things:

- The requirements that this version touches, and what has to be added for each one
- The endpoints recorded or corrected, the scenarios created and changed, and the updates to the suites
- The result of the full regression and the result of this version's scenarios, each on its own, with the entry point of the detailed report
- The attribution of each failure, the items that were not executed, the open questions, and where the branch goes

The total report goes into the comments of the version task. That time, the detailed results were added to the body of the task as well. The results of this version's scenarios and of the full regression are listed apart, so that a pass in this version is not mistaken for a pass in everything.

After the generation and the runs, the version task stays In progress, and the branch waits for the release. April asks a person to review only when a question needs a person. Simply waiting for a release does not need repeated confirmation. The execution record keeps the working process of April, to be opened when a tool call or an error has to be traced.

> **Screenshot pending** (AR-05): The total report in the version task, with the results of the full regression and of this version's scenarios listed apart. [Capture notes](../SCREENSHOTS.md#ar-05).

### The result goes back to each requirement

After the total report, April also writes the result back, line by line, into the comments of each requirement in the table that needed new cases. The developer and the tester open their own requirement and see what changed at the API layer. They do not have to look for the version task in a channel.

The comment lists the endpoints that the requirement touches, the scenarios added or changed, and the counts of passed, failed, and skipped. It attaches links to the endpoint details, the scenario details, and the test report. The links point at the Apidog branch of this run, so that the definitions and the steps can be checked directly.

> **Screenshot pending** (AR-06): The result written back into a comment on the original requirement. [Capture notes](../SCREENSHOTS.md#ar-06).

One rule applies to that comment. The fact that an endpoint returns what was expected does not mean that the Agent has actually executed the work that follows. So the comment states what has been tested and what has not. A scenario that passes cannot count a branch it never entered as tested.

### After the release, the test branch is merged

After the version ships, the release notification triggers April. It confirms the scope of the release and merges the matching Apidog test branch back into the main branch. The trigger, the authorization, and the target branch are configured to fit the team's own release flow.

What gets merged is the endpoint definitions, the scenarios, and the suites in Apidog. The code repository is not involved. Changes that have not shipped stay on their test branches.

After the merge, April checks what was written, leaves the merge report in the version task, archives the branches that have shipped, and moves the matching task to Done.

> **Screenshot pending** (AR-07): The merge report in the version task, with the merge state of each branch. [Capture notes](../SCREENSHOTS.md#ar-07).

## What to settle before you adopt the flow

### A new system with no endpoint library starts with an infrastructure task

The version flow above maintains the increment. It assumes that Apidog already holds an executable test baseline. Sharkly also started from zero, building endpoints and scenarios: the shared preparation and a few business flows first, then coverage domain by domain, and only then the continuous follow of each version. [API testing: from zero to 99% coverage](api-testing-coverage.md) describes that build.

If your system has no endpoints and cases yet, start with an infrastructure task in Sharkly. You provide the code repository, the address of the target service, the test accounts, and the Apidog permissions, and you state the scope in which April may create, change, and clean up. April prepares the project directory and the environment variables, completes the endpoint definitions, and builds the Setup, the business scenarios, and the suites. It submits the coverage reconciliation and the test report. You are not asked to build it once by hand first.

We first had the Agent compare the server routes with the Apidog endpoints and record the missing definitions. We then had it write the coverage script, which checks all the endpoints against the scenario steps and says which endpoints are already called by a scenario and which are not.

Next came subtasks by business domain: the main flows first, then parameter boundaries, error cases, and permissions, and compatibility verification when a data structure changes. Each subtask delivers its endpoint corrections, its scenarios, and an incremental report, and the results go back to the parent infrastructure task. Anything that depends on third-party credentials, a long-lived connection, or a special runtime is listed separately.

Acceptance cannot only count scenario names. We check that each new scenario has complete steps, that it is in a suite, and that it can run on its own after cleanup. We then run it several times and check for leftovers. The coverage reconciliation only says which step called an endpoint. It is no substitute for business assertions, and the coverage target in the plan has to be kept apart from what was actually finished.

> **Screenshot pending** (AR-08): The infrastructure task and its subtasks, each with its coverage and its results. [Capture notes](../SCREENSHOTS.md#ar-08).

### Setup must be able to prepare data again and again, and to run on its own

Setup is the data preparation that the scenarios share. We put logging in, getting the Organization, getting the Space, and reading the state that later steps need into it. It creates what is missing and reuses what exists. A business scenario continues once it has the runtime variables, and it never hard-codes the ID of an object generated by one particular run.

Every business scenario references Setup at its start, so that a run on its own also starts from a clean account. When a suite runs, Setup is placed first explicitly, and `--carry-runtime-variables` is added. During the execution of a suite, scenario references are skipped. So do not assume that Setup can be left out of the suite just because every scenario references it.

The token obtained at login reaches the Bearer authentication of each step through a variable. The account and the credentials come from the execution environment, and they are never hard-coded in a task, a script, or a fixed request header. After a business scenario ends, it cleans up the data it created in reverse order. The full cleanup of the account is kept separate, and it is not mixed into the everyday regression.

> **Screenshot pending** (AR-09): The Setup scenario and its steps in Apidog. [Capture notes](../SCREENSHOTS.md#ar-09).

### Branch rules follow the release flow of the team

The base of a branch is the source branch that is chosen when the branch is created. Where a branch is created from, when it is merged, and into which target branch are all configured to fit the existing release flow of the team. Ours does not have to be copied.

Write those conventions into the instructions of the Agent, and record the branch that was actually used in the version task. When April generates the cases, runs the tests, and merges after the release, it uses the branch agreed in the task.

> **Screenshot pending** (AR-10): The branch management page in Apidog, with the test branch of a version. [Capture notes](../SCREENSHOTS.md#ar-10).

## April's instructions

The full instructions are in [agents/april.md](../agents/april.md). Before you configure them for your own team, replace the project, the environment, the repository, and the role conventions, and state the branch strategy and who may authorize a merge. Keep the boundaries between the four parts: the read-only analysis at the submission for QA, the writes on the version branch, the write-back of the report, and the merge after the release. Real credentials come from the execution environment.

April needs a connection to the Apidog CLI. Add it under the tools and knowledge settings of the Agent.

> **Screenshot pending** (AR-11): The settings of April, with the Apidog CLI connection. [Capture notes](../SCREENSHOTS.md#ar-11).
