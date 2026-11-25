# Screenshots

The text of this repository is complete. Most of its screenshots are not.

- **57 shots are pending.** Each one has a placeholder in the article it belongs to, and an entry below.
- **2 images are final:** the two diagrams (`sherlock-workflow.svg` and `orion-workflow.svg`).

The screenshots from the earlier editions of these articles are not reused. Every product shot is taken again from the current build, in English.

## How a pending shot is marked

In an article, a pending shot is a single line under the paragraph it illustrates:

```text
> **Screenshot pending** (SB-01): The caption. [Capture notes](../SCREENSHOTS.md#sb-01).
```

The caption is written as the final caption will be, so the surrounding text can be read and checked before any image exists.

## Capture conventions

1. **One build, one language.** Every product shot comes from the same Sharkly build, with the language set to English. That includes the text inside tasks, comments, and the output of agents. An agent comment that exists only in another language is produced again in English. It is never translated inside an image editor.
2. **A demo workspace.** The shots come from a Space that holds demo tasks and fictional members. No real names, avatars, email addresses, internal repository names, internal hostnames, IP addresses, or credentials. Task IDs keep the `SHK-` prefix.
3. **Real output wherever possible.** What an agent wrote is shown as the agent wrote it. A comment typed by hand for a screenshot is the last resort, and the entry says so.
4. **Framing.** Capture the region the caption names, at 2x, from a window 1440 px wide. A dialog comes with enough of the page behind it to show where it opened from. A long comment is one tall image.
5. **Files.** Save a product shot as `assets/images/<prefix>-<slug>.webp`, at most 2400 px wide, at quality 84. A chart or a diagram is an SVG, following the two diagrams already in the repository.
6. **To place a shot.** Replace the placeholder with the image and an italic caption line under it, then set the entry below to Done. If a shot turns out not to be worth taking, delete the placeholder and the sentence that needs it.
7. **Numbers have to agree.** Where an article quotes a number from a task, a run, or a report, the shot comes from that task, run, or report, or the number in the article is corrected.

## The shots

### Sherlock: bug fixing

Article: [How to build an AI agent that fixes bugs reliably](practices/sherlock-bug-fixing.md). The five shots follow one bug: the list of temporary directories in the Clear Build Cache dialog cannot be scrolled.

#### SB-01 <a name="sb-01"></a>

**Caption.** Oliver's bug report in our Slack channel, followed by Emma's request to the Sharkly Task Assistant.

**Show.** A Slack thread in a demo channel. The first message reports that the list in the dialog cannot be scrolled. The next message mentions the Sharkly Task Assistant and asks it to create a task.

**Notes.** Two fictional members. If the confirmation of the assistant is in the frame, it carries the link to the task that BS-02 to SB-05 use.

#### SB-02 <a name="sb-02"></a>

**Caption.** Sherlock's diagnosis after investigating the task.

**Show.** Sherlock's comment on the task: the reproduction steps, the component that draws the list, the root cause, and the evidence.

**Notes.** Real agent output on the demo task. Crop to the comment.

#### SB-03 <a name="sb-03"></a>

**Caption.** The three decisions Sherlock put to Emma, each with its options and a recommended one.

**Show.** The proposal comment, with three numbered decisions. Each one has its options, the trade-offs, and a recommendation. Below it, the reply from Emma: `1A 2A 3A [Start Development]`.

**Notes.** The token reads exactly `[Start Development]`.

#### SB-04 <a name="sb-04"></a>

**Caption.** The visual evidence attached to Sherlock's testing package.

**Show.** The testing package in the conversation: the screenshots of the dialog before and after the fix, and the links to the pull request and the preview.

**Notes.** The screenshots sit in the conversation itself, not behind a file path. That is the point of the paragraph above the shot.

#### SB-05 <a name="sb-05"></a>

**Caption.** The task after the second token, with the change merged and the status set to Ready for QA.

**Show.** The task header with the status Ready for QA. Below it, the reply `[SUBMIT FOR QA]` and the delivery comment of Sherlock with the merge.

**Notes.** The repository in the frame has a demo name.

### Unattended development

Article: [Unattended development at night](practices/unattended-development.md). All four shots come from one real task, SHK-15156, because the article quotes its numbers.

#### UD-01 <a name="ud-01"></a>

**Caption.** Orion's Agent page in Sharkly, with its recent runs and their status.

**Show.** The Agents page with Orion selected, and its recent runs: completed, failed, and cancelled.

**Notes.** The article quotes 52 tasks and 69 runs. If a panel of totals is in the frame with other numbers, crop it out or correct the article.

#### UD-02 <a name="ud-02"></a>

**Caption.** Task SHK-15156, with the screenshot that started it, the reproduction information, and the annotations.

**Show.** The title and the description of SHK-15156, with the screenshot that was pasted into Slack and the annotations on it.

**Notes.** The error card in the screenshot is in English and reads: "The session reached the limit for run duration or for a long time without progress." The people in the frame are named Michael and William.

#### UD-03 <a name="ud-03"></a>

**Caption.** The SHK-15156 task detail, with the requirement description, the self-audit summary, the v1-to-v2 correction table, the tests and evidence, and the residual risks.

**Show.** The testing package that Orion posted at 02:34: the summary, the correction table from v1 to v2, the test results, the two screenshots of the timeout card, and the three residual risks.

**Notes.** A long comment, captured as one tall image.

#### UD-04 <a name="ud-04"></a>

**Caption.** The test cases on SHK-15156 and the conversation in the task.

**Show.** The task after the reply `[SUBMIT FOR QA]`: the API test analysis, the white-box verification, the three cases, and the acceptance.

**Notes.** The same task as UD-02 and UD-03.

### Building Sharkly with Sharkly

Article: [Building Sharkly with Sharkly](practices/building-sharkly-with-sharkly.md). The shots form three stories: a requirement that starts in Slack (BS-01 to BS-03), a requirement designed by a product manager (BS-04 to BS-09), and the testing flow (BS-10 to BS-18).

#### BS-01 <a name="bs-01"></a>

**Caption.** A Slack thread on the left and the Sharkly task list on the right. The thread is a discussion about long comments, and the task list shows the task it became, with its status and assignee.

**Show.** Two frames side by side. A Slack thread about a problem with long comments, and the task list with the task created from it.

**Notes.** The title of the task in the list visibly matches the thread.

#### BS-02 <a name="bs-02"></a>

**Caption.** The task created from the thread, with the background, the requirement, the screenshots, and the agent's comment on its progress.

**Show.** The task from BS-01: its description, its attachments, and the first progress comment of the agent.

**Notes.** The description was written by the Task Assistant.

#### BS-03 <a name="bs-03"></a>

**Caption.** The agent's commit and its verification evidence on the task: the result of running the code and screenshots of the interface.

**Show.** The delivery comment of the agent on the same task: the commit, the link to the diff, the result of the tests, and the screenshots of the interface.

**Notes.** The repository has a demo name. The commit can be the real one.

#### BS-04 <a name="bs-04"></a>

**Caption.** A conversation in which a product manager asks an agent to research the current implementation.

**Show.** A conversation with an agent. The first message lists the background and the main points of a requirement, and asks for research into the current implementation. The answer of the agent follows.

**Notes.** Use one requirement for BS-04 to BS-07, so that the shots tell one story.

#### BS-05 <a name="bs-05"></a>

**Caption.** The agent's proposal with the options for the product manager to choose from, and the task created from it.

**Show.** The options the agent presented, the choice of the product manager, and the new task with the agreed requirement.

**Notes.** The same conversation as BS-04.

#### BS-06 <a name="bs-06"></a>

**Caption.** The task detail, where the agent sets out the implementation details for the requester to confirm.

**Show.** The task in In progress. The comment of the agent with the technical plan, and the confirmation from the requester.

**Notes.** The article says that this run took 57 minutes. Use that task, or correct the number.

#### BS-07 <a name="bs-07"></a>

**Caption.** The verification link and account, and the interface screenshots, on the task.

**Show.** The delivery comment of the agent: a preview link, a test account, the link to the diff, and the screenshots of the interface.

**Notes.** The account is a demo account made for screenshots. A real credential never enters a frame.

#### BS-08 <a name="bs-08"></a>

**Caption.** The pull request with the code diff on GitHub, and the task at Ready for QA.

**Show.** Two frames. The pull request on GitHub with the diff, and the header of the task with the status Ready for QA.

**Notes.** The same task as BS-06 and BS-07. The repository has a demo name.

#### BS-09 <a name="bs-09"></a>

**Caption.** The saved prompts on a task.

**Show.** The reply box of a task with the menu of saved prompts open. The entries are the common replies of the team, and `[SUBMIT FOR QA]` is among them.

**Notes.** The prompts are in English.

#### BS-10 <a name="bs-10"></a>

**Caption.** A designer's task board, with tasks in progress, ready to ship, and released.

**Show.** A board filtered to the tasks of one designer. The columns are In progress, Ready to ship, and Released, and the titles are changes to frontend styling.

**Notes.** The assignee is a fictional member.

#### BS-11 <a name="bs-11"></a>

**Caption.** A diagram of the five testing agents and what each of them produces.

**Show.** Not a screenshot. A diagram of Whitney, Casey, Reed, Willa, and Dex, each with its output.

**Notes.** Draw it as an SVG.

#### BS-12 <a name="bs-12"></a>

**Caption.** The testing flow, from the agent's commit to the task marked Ready to ship.

**Show.** The comments of one task in order: the white-box verdict, the API analysis, the version gate, the cases, the execution report, and the move to Ready to ship by a person.

**Notes.** The task from BS-08 can be used if its testing ran through the Crew.

#### BS-13 <a name="bs-13"></a>

**Caption.** The Agents page with Whitney selected, showing its tasks and its instructions.

**Show.** The Agents page with Whitney selected, its recent tasks, and its instructions.

#### BS-14 <a name="bs-14"></a>

**Caption.** Two Autopilot rules. One fires when a task moves to Ready for QA and runs Whitney for the white-box pre-check. The other fires when a task moves to In QA and hands the task to the QA Crew, which starts with the case design.

**Show.** The Autopilot list with the two rules visible, and the trigger and the agent of each one.

#### BS-15 <a name="bs-15"></a>

**Caption.** The detail page of the Autopilot for the white-box test after submission for QA, with its prompt and its run history.

**Show.** The detail page of the Autopilot: the trigger, the agent, the instruction, and the recent runs with their statuses.

**Notes.** The instruction in the frame holds no token and no internal address.

#### BS-16 <a name="bs-16"></a>

**Caption.** The Skills page of the Space.

**Show.** The Skills page with the list of the Space. The Electron Skill and the Skill with the test procedure for Sharkly Staging are among them.

**Notes.** The names of the Skills are in English.

#### BS-17 <a name="bs-17"></a>

**Caption.** A message in a Slack thread with the version verification result for Sharkly Staging, posted by a testing agent.

**Show.** A Slack channel for releases. The message of a testing agent lists the tasks in a version and the result of the verification on Sharkly Staging.

**Notes.** The task IDs carry the `SHK-` prefix. The links to the build hold no internal hostname.

#### BS-18 <a name="bs-18"></a>

**Caption.** The menu for starting a conversation with another agent from a task, with the saved prompts.

**Show.** A task page with the conversation menu open: the list of agents and the saved prompts.

**Notes.** If the product has one menu for BS-09 and BS-18, one capture serves both.

### From Slack thread to task

Article: [From Slack thread to task](practices/slack-thread-to-task.md). SL-01, SL-02, and SL-05 come from one thread about a login failure in a demo environment.

#### SL-01 <a name="sl-01"></a>

**Caption.** A Slack thread on the left and the task created from it on the right, with the title, the body, the screenshots and logs, and the list of missing information.

**Show.** Two frames side by side. The Slack thread with the report, and the task that the Task Assistant created from it.

**Notes.** The task is the real output of the Task Assistant.

#### SL-02 <a name="sl-02"></a>

**Caption.** The same thread later, with the progress and the comments of the task synced back into it.

**Show.** The thread of SL-01 after the task has moved on: a status change and a comment from the task, posted into the thread.

**Notes.** The same thread as SL-01.

#### SL-03 <a name="sl-03"></a>

**Caption.** The Task Assistant page under External integrations.

**Show.** Organization settings, then External integrations, then Slack, then Task Assistant. The button for binding is visible.

**Notes.** The names of the pages in the frame must match the article. Correct the article if the product says otherwise.

#### SL-04 <a name="sl-04"></a>

**Caption.** The dialog that binds the Task Assistant, with the Runtime selected.

**Show.** The dialog for binding, with the list of Runtimes open and a shared Computer selected.

**Notes.** The Computer has a demo name, such as `shared-dev-01`.

#### SL-05 <a name="sl-05"></a>

**Caption.** A message in a Slack thread that mentions the Task Assistant and asks it to create a task.

**Show.** The message that mentions the Task Assistant, cropped from the thread of SL-01.

**Notes.** One capture can produce SL-01 and SL-05.

#### SL-06 <a name="sl-06"></a>

**Caption.** The dialog for binding an Agent to Slack.

**Show.** The dialog that binds an Agent to Slack, with one demo Agent selected.

**Notes.** The same settings page as SL-03.

#### SL-07 <a name="sl-07"></a>

**Caption.** The "My Slack account" section on the page of the Slack integration.

**Show.** The section for linking a personal Slack account, with one demo account linked.

**Notes.** The account in the frame is a demo account.

#### SL-08 <a name="sl-08"></a>

**Caption.** Notifications from Sharkly in Slack, such as a run that finished and a change of status.

**Show.** A Slack channel or a direct message with the Sharkly app. Two notifications: a run that finished, and a change of status.

**Notes.** The titles of the tasks are in English.

### Documentation pipeline

Article: [A documentation pipeline that follows releases](practices/docs-pipeline.md). All six shots come from one run of the pipeline on one day.

#### DP-01 <a name="dp-01"></a>

**Caption.** The Autopilot that produces the daily documentation plan, with its run history.

**Show.** The detail page of the Autopilot: the schedule, the planning agent, and the run history.

**Notes.** The name of the agent matches DP-02 and DP-04.

#### DP-02 <a name="dp-02"></a>

**Caption.** The page of the planning agent in Sharkly, with its role and its instructions.

**Show.** The Agents page with the planning agent selected: its role, its instructions, and its connections.

**Notes.** The instructions in the frame follow the seven steps in the article.

#### DP-03 <a name="dp-03"></a>

**Caption.** The task that the planning agent created for one day, with the released tasks, the changes to the documentation, and the drafts for the changelog.

**Show.** The plan task. The period that was scanned, the released tasks with their links, the documentation it suggests changing with the reason for each, and the drafts for the changelog.

**Notes.** The assignee and the watchers are fictional members.

#### DP-04 <a name="dp-04"></a>

**Caption.** The configuration of the writing agent, with the paths in the repository, the style guide, the preview branch, and the limits on the scope in its instructions.

**Show.** The Agents page with the writing agent selected, and its instructions.

**Notes.** The instructions hold the line "Stop guessing when the information is insufficient". The paths in the repository point at a demo repository.

#### DP-05 <a name="dp-05"></a>

**Caption.** The commit of the writing agent, pushed to the preview branch.

**Show.** The commit on the code host, with the files of the documentation it changed and the changelog.

**Notes.** The repository has a demo name.

#### DP-06 <a name="dp-06"></a>

**Caption.** The changelog for one day, with new capabilities, improvements, and fixes.

**Show.** The published changelog for one day, on the documentation site.

**Notes.** The entries match the drafts in DP-03.

### API testing: coverage

Article: [API testing: from zero to 99% coverage](practices/api-testing-coverage.md). Apidog shots come from a demo project, and never from the project that holds the production tests.

#### AC-01 <a name="ac-01"></a>

**Caption.** The endpoint list in Apidog, with the published endpoints of the test project.

**Show.** The endpoint list of the API test project in Apidog, with the count of endpoints visible.

**Notes.** The article quotes 1,008 endpoints. If the demo project is smaller, crop the count out or say so in the caption.

#### AC-02 <a name="ac-02"></a>

**Caption.** April's configuration page in Sharkly, with its role and its working rules.

**Show.** The Agents page with April selected: its role, its working rules, and its connection to the Apidog CLI.

**Notes.** The instructions in the frame match [agents/april.md](agents/april.md). The same capture serves AR-11.

#### AC-03 <a name="ac-03"></a>

**Caption.** The 14 subtasks under the parent task, one per batch.

**Show.** The parent task with its subtasks: 14 rows, named by business domain, with the status of each.

**Notes.** The names of the domains match the list in the article. One capture can serve AR-08.

#### AC-04 <a name="ac-04"></a>

**Caption.** April's review report of all the scenarios and suites, as a comment on the task.

**Show.** The final report: the coverage of each batch, the 62 scenarios, the suites, and the restricted endpoints.

**Notes.** The numbers match the article, or the article is corrected.

### API testing: every release

Article: [API testing on every release](practices/api-testing-per-release.md). AR-01 is a diagram. The other shots come from the version task for v0.4.454, which the article names.

#### AR-01 <a name="ar-01"></a>

**Caption.** An architecture diagram of the flow: the requirement, the API analysis on it, the version task, the Apidog test branch, the write-back to the requirement, and the merge after the release.

**Show.** Not a screenshot. Six boxes in the order of the caption, with the two starts marked: Ready for QA, and the notice of a successful build.

**Notes.** Draw it as an SVG, in the style of the two diagrams already in the repository.

#### AR-02 <a name="ar-02"></a>

**Caption.** The "API test analysis" comment under a requirement.

**Show.** The comment that April leaves on the requirement: the verdict, the endpoints that changed, and what the existing cases already cover.

**Notes.** The title of the comment in the frame is the name the article uses.

#### AR-03 <a name="ar-03"></a>

**Caption.** The reply with the link to the version task, in the thread of the build notice.

**Show.** A Slack thread. The build notice from the build bot, and the reply of April with the link to the version task.

**Notes.** The notice carries a version identifier and no internal hostname.

#### AR-04 <a name="ar-04"></a>

**Caption.** The delivery list of the version task for v0.4.454, with the new scenarios and the changed scenarios listed separately.

**Show.** The version task "API test case generation" for v0.4.454: the basis table and the delivery list.

**Notes.** The article names v0.4.454. Use that task, or change the version in the article.

#### AR-05 <a name="ar-05"></a>

**Caption.** The total report in the version task, with the results of the full regression and of this version's scenarios listed apart.

**Show.** The total report in the comments of the version task: the result of the full regression and the result of the scenarios of this version, each on its own, with the entry point of the detailed report.

**Notes.** The same version task as AR-04.

#### AR-06 <a name="ar-06"></a>

**Caption.** The result written back into a comment on the original requirement.

**Show.** A requirement from the basis table. The comment of April on it: the endpoints, the scenarios, the counts of passed, failed, and skipped, and the links to the branch.

**Notes.** The links point at the demo project.

#### AR-07 <a name="ar-07"></a>

**Caption.** The merge report in the version task, with the merge state of each branch.

**Show.** The merge report in the version task, after the release.

**Notes.** The same version task as AR-04.

#### AR-08 <a name="ar-08"></a>

**Caption.** The infrastructure task and its subtasks, each with its coverage and its results.

**Show.** The infrastructure task and its subtasks, with the coverage and the result of each in its report.

**Notes.** One capture can serve AC-03.

#### AR-09 <a name="ar-09"></a>

**Caption.** The Setup scenario and its steps in Apidog.

**Show.** The Setup scenario: the login, getting the Organization, getting the Space, and reading the state, with the names of the variables.

**Notes.** The frame holds variable names only. No value of an account or a token is in it.

#### AR-10 <a name="ar-10"></a>

**Caption.** The branch management page in Apidog, with the test branch of a version.

**Show.** The branch management page, with the test branch of a version, its source branch, and its name.

**Notes.** The demo project.

#### AR-11 <a name="ar-11"></a>

**Caption.** The settings of April, with the Apidog CLI connection.

**Show.** The settings of April, with the Apidog CLI connection.

**Notes.** The same capture as AC-02. The field of the token is empty or masked.

### Autopilots

Page: [Autopilots: what starts without being asked](autonomy.md).

#### AU-01 <a name="au-01"></a>

**Caption.** The list of Autopilots in our Space: the night dispatch, the three QA rules, and the daily documentation plan.

**Show.** The Autopilot list with the five rules visible, and the trigger and the agent of each one.

**Notes.** The names of the rules are in English before the capture.
