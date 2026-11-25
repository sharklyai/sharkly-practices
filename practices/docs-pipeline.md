# A documentation pipeline that follows releases

Updating the help documentation and the changelog used to depend on the memory of the team. Product sent a message, development added the details, and the owner of the documentation went looking through tasks for screenshots and release times.

When things got busy, two things happened most often:

- A new feature was live, and the help documentation was still the old one
- A lot of fixes and improvements had shipped, and users had nowhere to learn about them

We then tried handing the job to agents and Autopilots in Sharkly. Every day, on a schedule, an agent checks the tasks that have been released. A plan of "what should change" is produced first, a person reviews it, and a documentation agent then makes the changes, commits the code, and pushes a preview branch. The point of the flow is not to have an agent edit the documentation directly. It is to automate "noticing the change" and "deciding what to write" ahead of time, and to keep the human review.

The whole flow can be summarized as:

**Scan the released tasks → generate a documentation plan → human review → the agent writes and commits → human review → automatic deployment**

> **Screenshot pending** (DP-01): The Autopilot that produces the daily documentation plan, with its run history. [Capture notes](../SCREENSHOTS.md#dp-01).

## Stage 1: an agent that produces the plan

### 1. Create a documentation-planning agent

The job of this agent is not to change files. It is to answer a more important question: of the features released recently, which ones truly need a documentation update?

> **Screenshot pending** (DP-02): The page of the planning agent in Sharkly, with its role and its instructions. [Capture notes](../SCREENSHOTS.md#dp-02).

To answer well, it has to see at least three kinds of information at the same time: the released tasks in Sharkly, the details and the discussion of each task, and the existing help documentation and changelog in the code repository.

**Step 1.** Have the agent find the tasks in Sharkly whose status is Released within a given period. Sharkly ships quickly, so we set the window to the past 24 hours. When the plan is generated later, every reference links straight back to the original task, so that the reviewer does not have to search for the context by hand.

**Step 2. Have the agent read the code and the existing documentation. A task title alone rarely shows whether a change affects users. The code helps the agent confirm the real behavior. The existing documentation tells it whether to add a page, complete a step, or only change one paragraph.**

The key here is to separate **deciding** from **writing**. The planning agent only proposes where to change, why, and in what direction. It never writes into the repository.

To judge whether the help documentation needs an update, look at "how the user does it". When a released task brings a new entry point, a new setting, a change to a flow, a change to permissions, or a new restriction, the help documentation usually deserves an update.

To judge whether something belongs in the changelog, look at "what the user notices". An important new capability, a clear improvement to the experience, and a fix that really affects users fit a public release note. An internal refactor, a monitoring adjustment, and engineering work that the user never sees usually do not.

**Step 3. Have the agent gather the candidates into one Sharkly task, assign it to the owner of the documentation, and add the people who need to know as watchers. The body of the task should contain the period that was scanned, the documentation it suggests changing, the reason for each change, a link to the released task, and a draft changelog entry that can be used as it is.**

Before the task is created, have the agent review its own list in reverse: go through the released tasks one by one, and check whether each one really deserves a documentation change. Remove the ones that only touch the internal implementation, that the user never notices, or that the documentation already covers.

That step matters. It prevents "updating for the sake of updating". It gives the human reviewer a plan that has already been narrowed down, instead of an unfiltered list of tasks.

The instruction of the planning agent can be written as seven steps:

1. Find the Sharkly tasks whose status is Released within the given period.
2. Read the details of each task, the code that implements it, and the existing help documentation.
3. Decide which tasks need a help documentation update, and give the location, the reason, and the approach for each.
4. Decide which tasks belong in the changelog, and draft the entry.
5. Review the whole list again, and remove the changes that are not necessary.
6. Create one "help documentation update" task, assign it to the owner of the documentation, and add the watchers.
7. Every reference to an original task carries a clickable link in the name of the task.

### 2. Run it every day with an Autopilot

Once the agent is configured, connect it to an Autopilot in Sharkly.

Set the trigger to Scheduled, and run it once a day before the team starts work. Set the action to the planning agent you have just created. When each run finishes, a new task exists and is assigned to the owner.

For the Autopilot to work reliably, the agent needs read access to the repository, and the help documentation and the changelog need to live in the repository next to the code. That is how it can understand the implementation, the structure of the documentation, and the way things were written before, instead of guessing from the task description.

It is best to prepare a shared Computer for the team as well, with Sharkly installed and logged in, to run the scheduled agent continuously. A shared Computer is steadier than depending on one member's personal laptop. It also makes it easier for the team to maintain the repository permissions, the runtime environment, and the state of the Autopilots in one place.

Repeated runs need handling too. The simplest way is to record the period that was scanned and the released tasks that the plan task has already covered, and to have the next run skip the tasks that have already been referenced.

The goal of the Autopilot is not to produce a new task mechanically every day. It is to produce a plan that can be reviewed, reliably, whenever the documentation really changed.

> **Screenshot pending** (DP-03): The task that the planning agent created for one day, with the released tasks, the changes to the documentation, and the drafts for the changelog. [Capture notes](../SCREENSHOTS.md#dp-03).

## Stage 2: review the plan, then hand the task to a writing agent

### 1. Create a documentation-writing agent

The second agent only executes.

It no longer decides "which features are worth writing about". It reads the Sharkly task that has already been reviewed, and updates the help documentation and the changelog according to the plan in it. This separation of roles reduces wrong changes by a wide margin. The planning agent discovers and analyzes. The writing agent carries out the scope that was confirmed.

> **Screenshot pending** (DP-04): The configuration of the writing agent, with the paths in the repository, the style guide, the preview branch, and the limits on the scope in its instructions. [Capture notes](../SCREENSHOTS.md#dp-04).

The instruction of the writing agent should be as specific as possible. Besides the directories of the help documentation and the changelog in the repository, state the style guide of the changelog, the target preview branch, the requirements for committing and pushing, and the limits on the scope of a change.

"Stop guessing when the information is insufficient" deserves its own line in the instruction. Documentation looks easier to change than code, but a wrong explanation misleads users directly. A reliable writing agent should know when to execute, and also when to hand the question back to a person.

### 2. Four actions a day

Once the pipeline is in place, what the team really needs to do every day becomes simple:

1. Look at the task that the planning agent created in Sharkly. Confirm the scope, the priority, and the direction of the wording. The point of this review is not to polish word by word. It is to judge whether these product changes deserve to enter the help documentation or the changelog, and whether the plan has missed a key user scenario.
2. Once the plan is confirmed, assign the task to the documentation-writing agent. The agent reads the context and the plan in the task, enters the repository, updates the files, and commits the result to the preview branch.
3. A person reviews the preview. Three things matter: whether the facts are accurate, whether the steps can really be followed, and whether the changelog expresses the value that the user gets instead of restating the internal implementation.
4. After the review passes and the change is merged, the existing pipeline deploys it. From a released task to the live documentation, there is no longer any copying of task content, hunting for files, rebuilding the background, or committing by hand.

People have not left this flow. Their attention has moved to where it is worth more: deciding which changes are worth telling users about, and whether the final content is accurate. Searching tasks, comparing the code with the documentation, assembling drafts, changing files, and committing to a branch are done continuously by the Autopilots and the agents.

> **Screenshot pending** (DP-05): The commit of the writing agent, pushed to the preview branch. [Capture notes](../SCREENSHOTS.md#dp-05).

## What is valuable here

**What is truly valuable is not "having AI write a document". It is turning a documentation workflow that one person configured into a capability that the whole team can repeat every day.**

The core of this practice is not full automation. It is a controlled, semi-automatic pipeline: automatic discovery, automatic analysis, human confirmation, automatic execution, human acceptance, and automatic deployment. Each step has clear inputs and outputs, and each one can be traced in a Sharkly task.

When the help documentation and the changelog flow naturally from the Released status, documentation stops being homework that comes after a release. It becomes part of delivering the product.

> **Screenshot pending** (DP-06): The changelog for one day, with new capabilities, improvements, and fixes. [Capture notes](../SCREENSHOTS.md#dp-06).

What Sharkly does here is more than run an agent. It connects tasks, Autopilots, repository permissions, and human review, and it brings that capability into the everyday work of the team.
