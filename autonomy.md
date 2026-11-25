# Autopilots: what starts without being asked

Nobody asks the white-box agent to take a look at a task. When the task moves to Ready for QA, a rule fires in Sharkly, and the agent wakes up with the task and an instruction. Sharkly calls these rules Autopilots.

> **Screenshot pending** (AU-01): The list of Autopilots in our Space: the night dispatch, the three QA rules, and the daily documentation plan. [Capture notes](SCREENSHOTS.md#au-01).

This page lists the Autopilots we run on our own team. It is a snapshot. The full instructions of each agent are in [agents](agents/README.md).

## The Autopilots we run

| When it fires | Agent it wakes | What it is told |
| --- | --- | --- |
| A task with a pull request moves to Ready for QA | Whitney and April | Whitney: confirm the pull request, run the white-box pass, post the risks, do not design cases. April: once that result is in, say whether the diff touched an API, and which API cases that adds or retires. |
| A version is ready for QA | Reed | List the tasks and pull requests in this version. Move only those tasks to In QA. |
| A task moves to In QA | The QA Crew | Take the task from here: the cases first, then the right executor. Watch the run, retry what blocks, post the verdict. |
| Every night at 00:40 | Orion | Scan the tasks that carry the `workflow:auto` label and sit in Not started, sort them by priority and task number, and take them one by one. |
| Every day before the team starts work | The documentation-planning agent | Scan the tasks released in the last 24 hours, and create a documentation plan for a person to review. |

Three of these carry the QA loop, and nothing else does. The night dispatch belongs to [Unattended development at night](practices/unattended-development.md), and the daily plan to [A documentation pipeline that follows releases](practices/docs-pipeline.md).

April has two other starts, and they are not in the table. When a build on the test environment succeeds, an Agent connected to the Slack CLI tells April, and April creates the version task. After a version ships, the release notification starts the merge of the test branch. [API testing on every release](practices/api-testing-per-release.md) describes both.

Two more Autopilots exist on our team and are not described here yet: a production release risk check, and a configurable API test and report.

## What we learned writing them

### An Autopilot has three fields

Each row above is the same three things: when it fires, which agent it wakes, and what it is told. The trigger picks the moment. The agent carries the Skills. The instruction states the job in a few lines and points at the agent's own instructions for the rules.

Every run keeps its own log: the instruction, what the agent read, and what it wrote back. That is how a quiet loop stays distinguishable from a broken one.

### The status is the handoff

From In QA on, nobody routes a task by hand. The crew lead reads the state of the task and dispatches the next member, and the specialists do not pass work by talking to each other. Every handoff is a comment on the task, from the agent that finished.

That has a consequence for people. The status is the signal, so it has to be trustworthy. The specialists leave it alone. Whitney's instructions forbid status changes, and the Crew treats the task fields as read-only. The status that means "we believe this", the move to Ready to ship, belongs to a person.

### An Autopilot does not re-fire

A status-triggered rule fires once, on the change. If the run it starts dies, the task sits in its new status and nothing wakes it again. The loop broke once, visibly. On a Monday morning, 69 Crew dispatches failed on a Runtime handshake timeout, and an Autopilot does not re-fire on a task that is already In QA.

The Crew's watchdog re-entered the same tasks, and 63 of the 71 failed dispatches recovered within the week. The watchdog inside the Crew brought them back, not the Autopilot. A status-triggered rule needs something that re-reads the state of the tasks and re-enters the ones that stopped.

### Completion is a comment, not a run status

One execution run carried the status `completed`, and its output held a single line, `ECONNREFUSED`. There were no verdicts, no report, and no screenshots. Reading only the run status would have counted the task as tested.

So the result is recognized only when it has landed in the comments of the task. A run marked `completed` without its comment is not finished. It needs a retry.

### Every wake-up starts with a state check

The same pre-check message was once delivered twice, and the lead re-summoned a member on each delivery. A single task walked the same segment of the pipeline several times.

On every wake-up, the agent reads the comments of the task first. It does not redo an artifact that is already there. It does not re-send a dispatch that has no failure reply. Idempotence does not come from memory. It comes from reading the task again.

### A scheduled Autopilot has to cope with running again

The documentation plan runs every day, whether or not anything shipped. The planning agent records the period it scanned and the tasks it has already covered, and the next run skips them.

The goal of a scheduled rule is not to produce a new task every day. It is to produce something a person can review, on the days when there is something to review.

### People keep the two ends

Our Autopilots start work and they report results. None of them sends the token that submits a task for QA, and none moves a task to Ready to ship. People write the rules, decide what a partial pass means, and accept the result.

That division is what makes it safe to leave a loop alone. The agents say what they saw, pinned to a build, and a person decides what it means.
