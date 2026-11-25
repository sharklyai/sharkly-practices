# API testing: from zero to 99% coverage

Once the number of endpoints grows, the complexity of API testing rises steeply. Every version, as soon as an endpoint changes, the testing team faces the same questions again:

- Which endpoints are already covered by a test scenario, and which are not?
- A scenario ran fine two days ago. Why does it fail now?
- Does a failure come from the endpoint, the test data, or the environment?

We answered these questions with a single task in Sharkly. Around the 1,008 endpoints of Sharkly we built 62 test scenarios in Apidog and pushed endpoint coverage above 99%. The agent ran for 25 hours in total and used 8.48 million tokens.

> **Screenshot pending** (AC-01): The endpoint list in Apidog, with the published endpoints of the test project. [Capture notes](../SCREENSHOTS.md#ac-01).

## The architecture

We use an Agent in Sharkly to drive the endpoint assets stored in Apidog and its ability to run scenarios. That turns building API tests into a workflow that can be tracked, repeated, and reconciled.

Apidog stores the endpoint definitions, the scenario steps, the assertions, and the run reports. Sharkly splits the work into tasks, schedules the Agent, records the process, and tracks delivery. The Agent analyzes the endpoints, composes the scenarios, runs the tests, and reports the results.

Sharkly is the control plane for people and agents, and Apidog is the storage and the runtime underneath it.

## The four steps

The scheme looks complicated written down. Carrying it out is not. In short:

1. Create a testing Agent in Sharkly. This is the most complicated step, and we have already refined its instructions, so you can paste them in. They are in [agents/april.md](../agents/april.md).
2. Talk to the Agent. Ask it to analyze your endpoint coverage and to create a task that raises it.
3. Assign the task to the Agent. It completes the endpoints and the test scenarios on its own.
4. Talk to the Agent again. Ask it to analyze the coverage once more and to confirm the result.

The rest of this article goes through the four steps.

### Step 1: Create the testing Agent

We created an Agent called April to own API testing, and we maintain its working rules and the Skills it uses.

April's role is API test case maintenance. It analyzes, composes, executes, and reports. It does not do UI testing, approve requirements, or create bugs. When it suspects a product problem, it writes out the conclusion and the evidence first, and the team decides what happens next.

> **Screenshot pending** (AC-02): April's configuration page in Sharkly, with its role and its working rules. [Capture notes](../SCREENSHOTS.md#ac-02).

April's configuration sets four things in particular.

**The boundary of the work.** April maintains endpoint assets and scenario cases through `apidog-cli`. Its target repository is the backend service code, and the complete set of endpoints is based on the route registration on the server. It has to check both the endpoint definitions and the scenario steps, so that endpoints are not merely recorded without forming executable coverage.

**Tool discipline.** Before every Apidog operation, April reads the official Skill documentation and confirms the CLI, the scenario components, and the write format. For a complex entity, it reads the entity-level schema first. After building the JSON, it runs `cli-schema validate`, and it creates or updates the resource only after validation passes.

**Fixed resources.** April knows in advance the test project, the test environment, the endpoint code repository, and where the shared Setup and cleanup scenarios are. During a task it can put its attention directly on reconciling the endpoints, designing the scenarios, and verifying the runs.

**The delivery standard.** After each business batch, April reports the total number of endpoints, the number covered, the new scenarios, the run results, the contract corrections, the restricted endpoints, and a suggestion for the next step.

Once the Agent exists, Sharkly tasks can keep handing different business domains to the same executor, with less repeated communication and less drift in the standard.

April runs on our shared test Computer, so it is available around the clock and everyone on the testing team can use it.

### Step 2: Plan the task

Five conversations with April produced a complete test plan.

April split the whole job into three parts: infrastructure first, then the batches, then a global wrap-up.

We had April split the work into batches by business domain, for example task management, Spaces and projects, Organization basics, customer management, chat and messages, Agents and Crews, Computers and Runtimes, and integrations. That avoids handing an Agent a thousand endpoints at once, and it makes it faster to locate the business range when a test fails.

Split by business domain, the Agent can understand a complete business chain, and we can locate a failure in a specific domain.

In the customer-management batch, for example, the endpoint list was compared first. Scenarios were then designed around the customer lifecycle, customer requests and relations, and parameter validation. In the end almost every endpoint in the customer domain entered scenario coverage. The only restricted endpoint, the logo upload, was recorded separately as a limitation of the scenario runner.

April divided the 1,008 endpoints into 14 batches and created each one as a subtask in Sharkly.

> **Screenshot pending** (AC-03): The 14 subtasks under the parent task, one per batch. [Capture notes](../SCREENSHOTS.md#ac-03).

### Step 3: Execute

The task was then assigned to April, and the building of test scenarios began for real. April did four things.

#### Inventory: build the complete set of endpoints first, then reconcile in both directions

Coverage cannot be based on the endpoint list already in Apidog. An endpoint may be registered on the server and not yet recorded in Apidog. It may be recorded in Apidog while the server route has changed or been removed. Even when it exists on both sides, the path, the parameters, and the response definition may differ.

So we take **the server routes** as the source of the complete set of endpoints, and reconcile three ways against Apidog's **endpoint list** and **scenario steps**. The three answer three questions:

1. Which endpoints does the server actually provide?
2. Have they been recorded in Apidog?
3. Has each recorded endpoint entered at least one executable scenario?

In practice, the Agent parses the endpoints from the server's route registration files and gets the method, the path, and the business domain. It then compares in both directions. The comparison falls into four outcomes:

- On the server and not in Apidog: record the endpoint
- In Apidog and not on the server: check whether it is deprecated or its definition is out of date
- On both sides with different parameters: correct against the server code and the actual request result
- Defined, but referenced by no scenario step: add scenario coverage

The Agent does all of this directly.

#### Preparation: a foundation of Setup and cleanup scenarios

Many scenarios depend on basic steps such as logging in and creating an Organization. If every business scenario starts from zero, the maintenance cost climbs fast. When the shared initialization logic changes, a large number of scenarios have to be changed with it.

A scenario that can run repeatedly also depends on stable data preparation and data cleanup. If a scenario only creates data and never deletes it, the next run can meet duplicate names, interference from old data, and a steady growth in the number of resources.

So we centralize **shared preparation** and **leftover cleanup** into dedicated scenarios:

- A Setup scenario prepares the shared variables and the basic resources
- Business scenarios reuse the Setup through a scenario reference
- A cleanup scenario removes the leftover data in the test account
- Each business scenario cleans up the resources it created in that run

At the end of a business scenario, deletion runs in the reverse order of creation. A delete step is allowed to continue after a failure, so that one cleanup error does not block the cleanup of the resources after it.

Cleanup at the account level is left to one shared leftover-cleanup scenario. We run it before and after each batch, so that a test is never built on data left by the previous run.

When scenarios run one after another, we run them serially through a test suite with the passing of runtime variables explicitly turned on. When a scenario runs alone, the scenario reference runs the Setup again, so that it does not depend on variables left by another scenario.

#### Design: scenarios in layers, by business flow

A scenario should be more than a list of endpoints.

A scenario that only follows the order of the endpoints usually proves that a request returns. It does not prove that the business chain is complete. We have the Agent design scenarios by business goal, and extend them layer by layer according to risk:

- The main flow answers "can the normal business be completed"
- Boundary scenarios answer "how does the system handle bad input"
- Permission scenarios answer "are different users, Organizations, and resources isolated from each other"
- Compatibility scenarios answer "after the endpoint structure changes, do old data and old callers still work"

In practice, we require the Agent to design the main flow first, and then add boundary and permission scenarios.

The suites are organized by scenario type as well. Main flows go into the main-flow regression suite, boundary scenarios into the boundary and error suite, permission scenarios into the permission and security suite, and Setup and cleanup scenarios into the environment and cleanup suite.

For the build as a whole, we split 14 batches by business domain: task management, Spaces and projects, Organization basics, customer management, chat and messages, Agents and Crews, comments and collaboration, Computers and Runtimes, the Skill marketplace, automation workflows, authentication and users, integrations, and miscellaneous. We built 62 scenarios.

#### Run: validate the structure first, then run, clean up, and reconcile

Building API tests has two kinds of correctness. One is that the scenario structure is correct, so that Apidog can save and execute it properly. The other is that the endpoint definition matches the real behavior of the server, so that assertions do not give false alarms because of a wrong contract.

We have the Agent read the official Skill and the entity-level schema and validate the structure before it writes to Apidog. After a scenario is written, an actual run confirms that the request, the variables, the authentication, the assertions, and the cleanup logic all work.

The delivery standard is not "it ran successfully once". It is "it still runs after cleanup".

Each batch also has to meet the run standard: a new scenario runs green on its own, it runs green on its own again after the leftovers are cleaned, and it leaves nothing behind across three consecutive runs. The coverage reconciliation and the incremental report are updated with it.

We saw a few representative results in the real batches:

- **Customer management**: 39 of 40 endpoints covered, and 3 scenarios added. After cleanup it ran green three times in a row. The one uncovered endpoint, the customer logo upload, is limited by the scenario runner's support for multipart, and was recorded separately for manual or desktop verification.
- **Comments and attachments**: 14 of 15 endpoints covered, and 2 scenarios added. After cleanup it ran green three times in a row. Along the way it corrected the definitions of response codes, plain-text responses, binary responses, and 404 responses.
- **Miscellaneous**: all 34 endpoints covered, and 4 scenarios added. After the leftover cleanup, a serial run and three consecutive runs all passed, and several definitions of response codes, request bodies, and nullable fields were corrected.

Every failure in a run is classified and recorded: data preparation failed, the endpoint definition was wrong, the test environment was unavailable, the Runtime was offline, the product behaved abnormally, or the current capability cannot verify it automatically. Different kinds of problems take different routes.

When all the subtasks had run, every endpoint was recorded and the scenarios were complete.

### Step 4: Accept the result

Recorded endpoints and created scenarios only mean that the building is over. They do not mean that the testing is delivered. We fixed the acceptance around a structured result. We require the Agent to submit it in the Sharkly task, and it covers at least:

| Item | The question it answers |
| --- | --- |
| Endpoint coverage | How many endpoints are in this batch? How many of them entered a scenario step? |
| Scenario building | Which main-flow, boundary, permission, or compatibility scenarios were added? |
| Standalone run | Does each new scenario run green on its own? |
| Cleanup verification | Does it run green on its own again after the leftovers are cleaned? |
| Stability | Do three consecutive runs fail, or leave anything behind? |
| Contract corrections | Were response codes, response structures, request bodies, or nullable definitions corrected? |
| Restricted endpoints | Which endpoints cannot be automated, why not, and how will they be verified instead? |
| Coverage reconciliation | Has the coverage script been updated, along with the increment for this batch? |

Acceptance also checks that the scenario layers are complete. The main flow is L1, boundary scenarios cover L2 and L3, permission scenarios cover L4, and when the endpoint structure changes, L5 compatibility scenarios are added. Endpoints that cannot be verified on staging or with the current runner stay in a restricted ledger, with the manual confirmation or the other way of verifying recorded.

In the end, April produced a review report that covered every scenario and suite, and we used it to close every gap.

> **Screenshot pending** (AC-04): April's review report of all the scenarios and suites, as a comment on the task. [Capture notes](../SCREENSHOTS.md#ac-04).

## What we learned

### Write the definition of coverage into the task

We wrote "the endpoint appears in at least one scenario step" into the task as the one definition of coverage, and a coverage script keeps computing it. The total number of endpoints, the existing coverage, the coverage still to add, and the restricted endpoints then stay consistent from batch to batch.

OAuth callbacks, WebSocket, Webhook receivers, the daemon's runs, and some feed-update endpoints are limited by the environment or the protocol. They go into the restricted ledger. They may be impossible to automate for now, but they may not disappear silently from the statistics.

### The Agent's boundary decides the quality of the delivery

An API-testing Agent is suited to analysis, composition, execution, and reporting. Approving requirements, UI testing, and creating bugs belong to the team processes that own them.

With the boundary clear, the output of the Agent is easier to review. It has to prove the endpoint scope, the scenario coverage, the run results, and the basis of each failure. It does not make product decisions that the team has not authorized.

### Validate the structure before writing to Apidog

A scenario contains variables, processors, authentication, assertions, and nested steps, and its field structure is complex. A payload assembled from command help or from memory easily produces "created successfully, failed at runtime".

We fixed the order: Skill, entity-level schema, validate, create or update, read back. It catches structural errors before the write, and it cuts down on repeated trial and error.

### Cleanup and repeated runs matter more than one pass

A successful run only shows that a scenario worked at one moment. Running it again after cleanup is what verifies that the data preparation, the passing of variables, the lifecycle of resources, and the design of the assertions are stable.

### API testing pushes the contract toward accuracy

When the scenarios run, they keep finding differences between the endpoint definition and the real behavior. A create endpoint actually returns `201` while the definition says `200`. A delete endpoint returns `204` while the definition still includes a response body. Download and preview return binary data while the definition says JSON. Some fields can actually be null while the schema does not mark them nullable.

We record these as corrections to the endpoint assets. The test report then says whether the scenarios passed, and it keeps improving the accuracy of the API documentation and the contract.

### Incremental reports make the Agent's runs auditable

The Agent ran for about 25 hours in total. Without a standard report, the only thing left at the end would be the vague conclusion "the testing was done".

We require every batch to report the total number of endpoints, the number covered, the new scenarios, the standalone run result, the consecutive run results, the contract corrections, the restricted endpoints, and a suggestion for the next step. The timeline of the Sharkly task then becomes the progress ledger of the build, and the team can watch the coverage grow from one batch report to the next.

## Closing

The method condenses into one chain of work. Sharkly turns a goal into tasks that can be pushed forward. The Agent connects the code, the endpoint assets, and the test runs. Apidog stores and executes the reusable test assets.

When every endpoint can enter a scenario with business meaning, every scenario can prepare and clean up its own data, and every batch can explain its coverage and its restrictions in a report, automated API testing stops being a one-off effort to catch up on cases. It becomes a quality asset that the team can maintain for the long term.

To see how the same Agent keeps up with each release once the baseline exists, read [API testing on every release](api-testing-per-release.md).
