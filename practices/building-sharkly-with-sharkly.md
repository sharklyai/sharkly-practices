# Building Sharkly with Sharkly

The Sharkly team ships somewhere between a dozen and a few dozen feature updates and experience improvements every day. A feature request raised by a user in our community channel can go live the next day.

How do we get that pace? The core of it is that **we use Sharkly itself to develop Sharkly, which makes the whole development flow AI-native. People do very little of the work, and agents do most of it.**

This article describes how the team works and what it has in place to make that possible.

## How we work

We use five working paths:

- Slack channels as the source of requirements
- Requirement design by product managers
- End-to-end development and verification
- Designers who write code
- Automated testing across the whole flow

### Slack channels as the source of requirements

Our feedback and discussion channels are the source of many requirements. We used to spend a great deal of time organizing user suggestions and chasing development progress, and customers pressed us for updates from time to time. **Now these channels are connected to Sharkly. A user suggestion can be turned into a requirement with one action, agents develop and test it, and progress syncs back to the channel.**

Our colleagues and our users raise many problems and feature suggestions every day. When a discussion in a channel reaches a conclusion, we **mention the Sharkly Task Assistant to create a task. The agent gathers the context of the discussion, summarizes the solution that the group settled on, creates a task in Sharkly, and assigns it to the right person. From then on, every update on that task syncs back to the same thread, so that everyone who took part in the discussion sees it. The task closes the loop inside Slack.**

> **Screenshot pending** (BS-01): A Slack thread on the left and the Sharkly task list on the right. The thread is a discussion about long comments, and the task list shows the task it became, with its status and assignee. [Capture notes](../SCREENSHOTS.md#bs-01).

The agent reads the code base and combines earlier tasks with this conclusion to create the task. Assign the task to an agent, and it develops the feature on its own.

> **Screenshot pending** (BS-02): The task created from the thread, with the background, the requirement, the screenshots, and the agent's comment on its progress. [Capture notes](../SCREENSHOTS.md#bs-02).

When the agent finishes developing, it verifies the result by itself and attaches screenshots as evidence. It then links its commit to the task.

> **Screenshot pending** (BS-03): The agent's commit and its verification evidence on the task: the result of running the code and screenshots of the interface. [Capture notes](../SCREENSHOTS.md#bs-03).

With that, we resolve user feedback more than ten times faster than before. Most problems are solved the same day and released the next.

### Requirement design by product managers

Beyond what users ask for, more requirements come from research and design by product managers. Product managers used to spend a great deal of time on research, PRDs, and prototypes. **With Sharkly, a product manager only has to write a short description, and an agent can do the research and write a sound product requirement.**

On our team, a product manager starts by listing the background and the main points of a requirement, or asks an agent to research the current implementation and how similar products handle it.

> **Screenshot pending** (BS-04): A conversation in which a product manager asks an agent to research the current implementation. [Capture notes](../SCREENSHOTS.md#bs-04).

An agent in Sharkly is not a simple chat agent. It holds the rich context of the whole product, including:

1. **The code base and the documentation in it**
2. **Earlier related tasks in Sharkly**

The agent combines that with the new requirement and proposes a design.

After its research, the agent presents a few options that need a product decision. The product manager discusses them with the agent, and once they agree, the agent turns the result into a task.

> **Screenshot pending** (BS-05): The agent's proposal with the options for the product manager to choose from, and the task created from it. [Capture notes](../SCREENSHOTS.md#bs-05).

Product managers hand complex tasks to developers. For the simpler ones, they assign the task straight to an agent.

### End-to-end development and verification

Once a requirement is confirmed, it goes to the agent for fast development and bug fixes to carry out. **The agent produces a technical plan on its own, works for hours at a time, and gives reliable verification.**

After the task is assigned, the agent starts by reading the code base, creates an isolated worktree for the requirement, and marks the task as In progress.

The agent then confirms the technical details of the implementation with the requester, based on the content of the task.

> **Screenshot pending** (BS-06): The task detail, where the agent sets out the implementation details for the requester to confirm. [Capture notes](../SCREENSHOTS.md#bs-06).

When the requester confirms those details, the agent starts writing code. In the example in the screenshot, the agent worked for 57 minutes, finished the whole requirement with its tests, and committed the code in one pass.

For most requirements that are not especially complex, the agent gets it right the first time.

At the human review step, the agent provides three things:

1. **A verification link and an account, so that a person can log in and check the result**
2. **The code diff**
3. **Screenshots of the interface**

> **Screenshot pending** (BS-07): The verification link and account, and the interface screenshots, on the task. [Capture notes](../SCREENSHOTS.md#bs-07).

When the developer confirms that the result is right, the agent opens a pull request and moves the task to Ready for QA.

> **Screenshot pending** (BS-08): The pull request with the code diff on GitHub, and the task at Ready for QA. [Capture notes](../SCREENSHOTS.md#bs-08).

We keep our common replies as saved prompts, so that each one is a click away.

> **Screenshot pending** (BS-09): The saved prompts on a task. [Capture notes](../SCREENSHOTS.md#bs-09).

The design of this agent and its full instructions are in [How to build an AI agent that fixes bugs reliably](sherlock-bug-fixing.md).

### Designers who write code

It may look as if the practices above skip designers. In fact, designers are a very important part of how we develop. What is different is when they take part: on our team, design comes later in the process than it does on a traditional product team. **Our designers have stopped using design tools such as Figma altogether. Designers write code and commit code with agents.**

A designer's work falls into two parts. The first is defining the design language and building the components, and that part comes first.

The second is designing each individual screen. With agents, a designer no longer has to draw every screen. Because the language and the components are ready, **most requirements can be built by a developer or a product manager without a design file. The designer then reviews the tasks that were submitted, in a walkthrough, and when a screen has a problem, asks an agent to change it.**

With that way of working, design does not become a bottleneck.

Here is a designer's task board on our team. Most changes that are pure frontend styling are made by designers directly.

> **Screenshot pending** (BS-10): A designer's task board, with tasks in progress, ready to ship, and released. [Capture notes](../SCREENSHOTS.md#bs-10).

### Automated testing across the whole flow

When an agent finishes a task, commits the code, and moves the task to Ready for QA, the task enters the automated testing flow. **Our agents run white-box tests, generate test cases, prepare data, execute the cases, and return test evidence. The whole flow is automated.**

Testing is done by five agents working together: Whitney, Casey, Reed, Willa, and Dex.

> **Screenshot pending** (BS-11): A diagram of the five testing agents and what each of them produces. [Capture notes](../SCREENSHOTS.md#bs-11).

Whitney judges from the code and the test results whether the implementation is right. Casey generates the test cases. Willa and Dex execute the cases for real. Reed makes sure each task matches the version it is tested on.

Each task takes the testing path it needs. Willa and Dex both do black-box testing. An ordinary web feature goes to Willa, and a feature that involves installing or upgrading the desktop app, or the local environment, goes to Dex.

> **Screenshot pending** (BS-12): The testing flow, from the agent's commit to the task marked Ready to ship. [Capture notes](../SCREENSHOTS.md#bs-12).

The rules inside the testing agents are in [What we learned writing test-agent instructions](testing-agent-lessons.md).

## How we configure it

To keep these agents working together, the division of labor has to be written into Sharkly's Agent configuration, its Autopilots, the task fields, and the test environments.

### Agents

Product design, white-box analysis, case design, and execution each need an Agent in Sharkly, with its instructions and a Git connection.

> **Screenshot pending** (BS-13): The Agents page with Whitney selected, showing its tasks and its instructions. [Capture notes](../SCREENSHOTS.md#bs-13).

These agents run in local mode. They do their work on the Computer and the Runtime bound to them.

### Autopilots

In Sharkly's Autopilots, you set a trigger, the Agent to run, and the instruction to run it with. Tasks then move through the flow on their own.

The testing flow, for example, often uses these two:

> **Screenshot pending** (BS-14): Two Autopilot rules. One fires when a task moves to Ready for QA and runs Whitney for the white-box pre-check. The other fires when a task moves to In QA and hands the task to the QA Crew, which starts with the case design. [Capture notes](../SCREENSHOTS.md#bs-14).

The detail page of an Autopilot shows its prompt and its run history.

> **Screenshot pending** (BS-15): The detail page of the Autopilot for the white-box test after submission for QA, with its prompt and its run history. [Capture notes](../SCREENSHOTS.md#bs-15).

Besides Autopilots triggered by a status change, we use scheduled ones. One of them updates the help documentation and the changelog every day. [A documentation pipeline that follows releases](docs-pipeline.md) describes it.

### Shared Skills

Import a Skill into Sharkly once, and several agents can share it. A change reaches the whole team.

The Electron Skill and the Sharkly Staging test-procedure Skill, which the testing team uses, are two examples.

> **Screenshot pending** (BS-16): The Skills page of the Space. [Capture notes](../SCREENSHOTS.md#bs-16).

### Chat integration

Sharkly connects to Slack and Microsoft Teams. A task can be created and assigned from a chat thread, and results can be pushed back to it. [From Slack thread to task](slack-thread-to-task.md) has the details.

> **Screenshot pending** (BS-17): A message in a Slack thread with the version verification result for Sharkly Staging, posted by a testing agent. [Capture notes](../SCREENSHOTS.md#bs-17).

### Git integration

Sharkly connects to GitHub, GitLab, and other code hosts. It ties each task to its code, which is what makes automated testing possible.

### Saved prompts

From any task, a person can open a conversation with another agent and send it a saved prompt with one click. It is especially useful in testing.

> **Screenshot pending** (BS-18): The menu for starting a conversation with another agent from a task, with the saved prompts. [Capture notes](../SCREENSHOTS.md#bs-18).

## What the team needs in place first

For agents to carry a requirement from research through automated testing, the team has to prepare several things.

### Frontend and backend in one repository

With the frontend and the backend in one repository, an agent can follow a user's action all the way through the implementation: from the page entry, to the API request, to the business logic and the storage. A developer can then implement both sides in one go, and testing can find exactly where a bug appears.

The repository should also state clearly how to start the frontend and the backend, how to run the tests, how to install dependencies, and how to prepare the test database, so that nobody has to rediscover the environment each time.

### Repeatable unit tests and UI tests in the repository

Test cases are the core infrastructure behind an agent getting a requirement right the first time. Unit tests, UI tests, and end-to-end tests all belong in the repository.

For an agent to use them well, four things have to be true:

- **They cover the logic that matters and breaks quietly.** Permission checks, status transitions, boundary conditions, and data transforms have tests behind them, so that an agent can verify the expected result at once when it makes a change, instead of reasoning line by line.
- **They are stable and deterministic.** They do not depend on the external network, on the local state of one particular machine, on the current date, or on random values.
- **The commands are written into the repository.** A repository often holds several languages, each with its own test suite, for example the frontend, the backend, and the desktop app. It has to say how to run every test and how to run only the tests related to one change, so that the agent picks the smallest verification that is relevant.
- **Tests run in the commit gate.** The affected tests run automatically before a change is accepted onto the branch, so that basic problems are stopped before they reach a version, and the white-box pre-check has less noise to deal with.

### Deliver features full stack

A feature should have one owner who carries it across the frontend and the backend, and who delivers the interface, the API behavior, the permission rules, and the data changes as a whole.

That does not require one person to write all the code. It requires someone to be responsible for the complete user path. When a feature is submitted for QA, the frontend and backend changes, the deployment conditions, and the acceptance rules should already be aligned, so that the testing agents can verify the same business chain from one end to the other.

**At the moment about 50% of our feature requests need no professional developer. A product manager assigns the requirement to an agent, and the agent writes the code, opens the pull request, and submits it for QA. Only the more complex and riskier requirements bring in a professional developer.**

**Professional developers spend most of their time on infrastructure, and on designing and iterating agents, so that the code base is friendlier to AI and so that the mechanisms for keeping quality and for automated testing keep improving. That is how product managers and designers can also produce, with agents, code that is high quality, high performance, and reliable.**

### A shared test Computer that stays online around the clock

Automated testing works best on a dedicated, shared test Computer. It should stay online, so that an agent is not interrupted when a personal laptop sleeps, shuts down, or is taken up by everyday work.

The shared Computer needs the browser, the test client, the Runtime, and the test tools installed in advance. It needs a dedicated test account logged in, and the Organizations, Spaces, and role permissions that are required.

### Test environment setup as scripts

The repository provides unified commands for installing dependencies, initializing the database, starting the services, and running the tests, so that an agent can repeat them.

Environment checks should be automated as well. Before testing starts, confirm that the service is reachable, the database migrations are done, the test Computer is online, and the Runtime is available. When preparation fails, report the specific cause, instead of spending a long time exploring the environment.

### Acceptance criteria for every feature

A requirement should state at least the main flow, the permission limits, the behavior in error cases, and what is expected after saving.

"Support switching the Runtime" is not enough. It has to say whether a switch affects the current conversation or the whole Agent. It has to say whether a switch is possible during a run, what happens to paths after a change of Computer, and which Runtime a failed run uses when it retries.

Decide those rules first, and an agent can judge right from wrong by them. That reduces the number of times the current implementation is taken as the expected result.

## Closing

Look at the whole flow. A user's feedback appears in a Slack channel. An agent creates the task, finishes the development, and submits the evidence. Automated testing checks it, and it ships. A requirement can cover the whole distance in a day. People keep the direction. They raise requirements, make decisions, set standards, and judge the result. The repetitive and deterministic work goes to agents.

The core of this method is not any single tool or configuration. It is redesigning the development process into a form that AI can take part in: **requirements settled into executable tasks, acceptance criteria written clearly, an environment that can be prepared automatically, and results that can be checked against evidence. Once that foundation is in place, adding agents is not a simple increase in efficiency. The rhythm of the whole team changes.**

The flywheel effect is worth more attention. We use Sharkly to develop Sharkly. Each time the product solves one of our own pain points, it takes a step forward. The Skills, Autopilots, and practices that the team builds up while using it make the product understand development better in return. Tool and team shape each other.

AI-native development has only just started. As agents get more capable, the boundary of human and AI collaboration will keep widening, and more steps will become automated, reusable, and worth keeping. If you want to try it, start with the step that hurts the most: hand requirement triage to an agent, or hand testing to one. Get the team moving first, and then widen the part AI plays.
