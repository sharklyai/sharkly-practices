# From Slack thread to task

A lot of work starts with one message in a Slack channel.

Someone says that login is failing in production, and then posts a screenshot of the error. Product adds the scope of the impact. Development mentions that related code was changed recently. Testing says that the same problem was seen before.

A few people talk for ten minutes and reach a conclusion: **someone needs to follow up.**

And then the matter stops right there in the channel.

There is no clear title, no structured background, and no acceptance criteria. A few days later, when someone asks about the progress, everybody has to dig through the chat history again. After development starts, the person who raised the problem still does not know how far the code has got, whether the tests have run, or which permission is still missing.

We solved this by connecting Sharkly to Slack.

**Sharkly is a collaboration platform for AI-coding teams, for many people and many agents. A task can be assigned to a colleague or to an AI agent, and the progress, the blockers, and the result are visible to the whole team on one board. What it does is turn AI tools that live in a personal terminal, such as Claude Code and Codex, into executors that a team can assign, track, and run in parallel.**

Slack stays the place where the team discusses and gives feedback. Sharkly turns a discussion into a task, hands the task to an agent, and syncs the process and the result back to the original thread.

## What it does

### It turns a discussion into a task

In a Slack thread, **mention the Sharkly Task Assistant, and it reads the context of the thread**: the background of the problem, the symptom, the scope of the impact, and the conclusion that the group has reached.

You do not have to copy the chat history out and paste it into a task system by hand.

Ask the agent to turn the current discussion into a task. It distills a title and a body, brings the screenshots, recordings, and logs into the task, and lists the information that is missing.

> **Screenshot pending** (SL-01): A Slack thread on the left and the task created from it on the right, with the title, the body, the screenshots and logs, and the list of missing information. [Capture notes](../SCREENSHOTS.md#sl-01).

### Task progress is linked to the thread

This is the most valuable part of the connection.

After the task is created, Sharkly links it to the Slack thread automatically.

The problem is raised in the thread. The task is born from the thread. Development progress returns to the thread. Test results return to the thread.

The original discussion and the task never split apart. A message added in the Slack thread enters the context of the task, and the progress and the comments on the Sharkly task can sync back to the original thread.

> **Screenshot pending** (SL-02): The same thread later, with the progress and the comments of the task synced back into it. [Capture notes](../SCREENSHOTS.md#sl-02).

### It lets an agent take the development forward

Once the task exists, it can go straight to an agent.

The agent reads the title of the task, its description, its comments, its attachments, the code base, and its own instructions. It then starts a Runtime such as Claude Code or Codex on a Computer, enters the code directory, changes files, and runs commands.

Product, development, and testing no longer need to copy the requirement into different tools. Everyone can see the current progress, the execution record, the reason for a blocker, and the final result on the task.

### It lets an agent run the tests

After development, an agent can run the tests, the lint, the type check, and the build of the project.

If a test fails, the agent can record the failing command, the specific case, the error message, and the steps to reproduce it. The developer adds comments on the same task, and the agent changes and verifies again on the same context.

A team can also set up an Autopilot that has an agent check for failing tests on a schedule, or run one round of checks when a task enters Pending acceptance.

## How to set it up

### 1. Bind the Task Assistant

In Sharkly, open Organization settings, then External integrations, then Slack, then Task Assistant, and click Bind Slack.

> **Screenshot pending** (SL-03): The Task Assistant page under External integrations. [Capture notes](../SCREENSHOTS.md#sl-03).

You need to choose a Runtime, which decides which Computer the assistant runs on. The Slack Task Assistant usually needs to run around the clock, so the best choice is a shared Computer that stays on 24 hours a day, with Sharkly and a coding agent such as Claude Code or Codex installed on it.

> **Screenshot pending** (SL-04): The dialog that binds the Task Assistant, with the Runtime selected. [Capture notes](../SCREENSHOTS.md#sl-04).

Click Bind Slack, and then follow the prompt to create and authorize the app in Slack. That completes the binding.

### 2. Turn a discussion into a task in Slack

When a problem worth tracking appears in a channel, **mention the Task Assistant in the thread**.

> **Screenshot pending** (SL-05): A message in a Slack thread that mentions the Task Assistant and asks it to create a task. [Capture notes](../SCREENSHOTS.md#sl-05).

**Tell it "create a task" or "new requirement". The Task Assistant reads the messages, the images, the quoted content, and the member information that it can access in the thread, and creates a task from them.**

The task is linked to the Slack thread automatically. When the discussion continues in the thread, new messages also enter the comments of the task. New comments and status changes on the Sharkly task sync back to the thread.

### 3. From product to development, testing, and release

Then the real development can start.

The Task Assistant has already created the task. The product manager can review the task and the solution in it, and confirm that it is right.

Once the task is confirmed, development can start in Sharkly, and a developer can assign their own agent to it.

When development is done and the task is submitted for QA, testing can use their own testing agents for white-box and black-box tests and UI tests, and keep every kind of test evidence.

The development and testing steps are described in [Building Sharkly with Sharkly](building-sharkly-with-sharkly.md).

In the end, the owner of the task completes the acceptance, and the task can ship. The whole flow syncs back to the original Slack thread, and everyone involved can see the entire path.

With a few steps, a thread in Slack becomes a Sharkly task that stays in sync.

## Going further

### Connect any agent to Slack

Besides creating tasks, agents in Sharkly do many other things, such as updating documentation, running automated tests, and watching the market. Any of them can be connected to Slack, triggered from Slack, and made to return the result to Slack.

There are two steps:

1. Create an Agent in Sharkly, with its instructions and a Runtime.
2. Under External integrations, then Slack, find "Bind Agents". Select the Agent you created, and authorize it in Slack. The Agent can then be called from Slack.

> **Screenshot pending** (SL-06): The dialog for binding an Agent to Slack. [Capture notes](../SCREENSHOTS.md#sl-06).

### Receive Sharkly notifications in Slack

The flows above let Slack operate Sharkly. Sharkly does not yet have permission to notify you in Slack about the changes to the tasks that concern you. For that, link your Slack account in Sharkly.

Open Organization settings in Sharkly, go to External integrations, then Slack, and choose "My Slack account".

> **Screenshot pending** (SL-07): The "My Slack account" section on the page of the Slack integration. [Capture notes](../SCREENSHOTS.md#sl-07).

Once your Slack account is linked, the Sharkly app sends you the changes to the tasks that concern you.

> **Screenshot pending** (SL-08): Notifications from Sharkly in Slack, such as a run that finished and a change of status. [Capture notes](../SCREENSHOTS.md#sl-08).

## Three habits

After connecting Sharkly to Slack, we recommend three habits to the team.

**First, keep every discussion about a task in one Slack thread.** That keeps the context clear, and the agent misses nothing. When the communication is scattered around the channel, an agent can hardly tell which messages belong to the task, and it easily leaves something out.

**Second, create the task as soon as the discussion has a preliminary result.** If some research or data is needed before things can move on, create a draft task first and let the agent doing the research fill in the information. The whole process syncs to the Slack thread. Do not wait until the information is complete and everyone agrees before bringing in an agent.

**Third, give plenty of context.** Put the original conversation with the user, the screenshots, and everything else that bears on the problem into the Slack thread. The agent can use all of it as the reference for development and testing later, and that protects the quality of the result.

Slack is for fast communication. Sharkly is for pushing things forward.

Once they are connected, the "can someone follow up on this?" in a channel can become a task with a background, an owner, a record of what was done, and test results.

And the process does not disappear into the chat history.
