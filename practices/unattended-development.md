# Unattended development at night

Every night at 00:40, a scheduled Autopilot in our Sharkly Space starts and scans every task that carries the `workflow:auto` label and sits in Not started. It sorts them by priority and task number, then hands them out one by one to a single agent.

The agent is called Orion.

We run batch work at night for a practical reason. Models are cheaper and faster in off-peak hours, and by the time people wake up the testing packages are already waiting in the tasks for a review.

Orion runs on the Sharkly team's shared development Computer, with the Antigravity Runtime and the gemini-4-argon-high model. Orion went live at the end of October. In its last 10 days it has taken 52 bugs and small requirements: 35 released to production, 8 in testing, and 1 ready to ship. That is 44 tasks (85%) through development and into the delivery channel. 7 are still in development, and testing has sent only 1 back. The 52 tasks produced 69 runs: 52 completed, 16 failed, and 1 cancelled. A failed run is retried, and the state machine resumes from its last checkpoint. The median completed run took about 72 minutes, and the longest took 202.

![Orion's Agent page in Sharkly, with its runtime, Skills, and automation settings](../assets/images/ud-orion-agent-runs.webp)

*Orion's Agent page in Sharkly, with its runtime, Skills, and automation settings.*

The full text of Orion's instructions is in [agents/orion.md](../agents/orion.md).

## How Orion works

A real case shows the workflow.

On November 5 at 17:31, a colleague named Michael pasted a screenshot. A session had run for 84 minutes 18 seconds and then been stopped, and the error card said "The session reached the limit for run duration or for a long time without progress." The configured limit was nowhere close. William forwarded it to the Task Assistant: "Create a bug, label `workflow:auto`." At 17:35 task SHK-158 existed, with priority high and Jim as the human assignee.

![Task SHK-158, with the screenshot that started it, the reproduction information, and the annotations](../assets/images/ud-task-description.webp)

*Task SHK-158, with the screenshot that started it, the reproduction information, and the annotations.*

Nobody touched the task that evening. At 00:40 the night-dispatch Autopilot assigned it to Orion. At 00:41 Orion started.

It first reconstructed the production run behind the screenshot and found what had happened in those 84 minutes 18 seconds. The last tool call occurred at 54 minutes 11 seconds. After that, the model stream timed out on its first packet five times in a row, 300 seconds each, and for 30 minutes 6 seconds no new trace message arrived. A server-side sweep that stops runs after 30 minutes of inactivity took it down. The run had nothing to do with the 24-hour limit on run duration. Following that line, Orion dug out three root causes:

1. A tool called with empty ACP parameters, such as `await`, which waits for a background task, does not report progress while it runs. Any long-running tool therefore triggers the 30-minute inactivity check.
2. The comparison operator in the Daemon's idle watchdog was reversed, with `<` written as `>`, so the 30-minute window was in practice checked only once every 15 minutes.
3. The copy on the error card and the button "Go to run settings to adjust the duration" did not distinguish between the two kinds of timeout. They sent users to a setting that would not help.

At 01:54 it posted a **non-blocking broadcast**, which means it keeps working after posting and does not wait for a reply. The self-audit had read 54 related files and verified 21 core files from the month's commit archaeology. After cross-checking three earlier requirements, it had confirmed where the reused copy had come from. The blind spot in the v1 diagnosis had been falsified, the final v2 plan was settled, and it was entering coding.

At 02:34 the testing package was delivered and the run ended. From 00:41 to 02:35, 113 minutes 33 seconds, with nobody in attendance. In the testing package, Orion provided:

- Fixes for the three root causes, across three layers: the Go server-side sweeper, the Rust CLI Daemon, and the frontend view. 22 files, +212 and -42 lines.
- A self-audit summary: 54 related files read, against a threshold of at least 50; commit archaeology over 30 days on 21 core files, against a threshold of at least 15; and `coverage.mjs --verify` with exit code 0.
- A v1-to-v2 correction table. The archaeology showed that a "Pending empty-argument noise filter" built by another requirement must not be removed in passing, and should only be bypassed in the executing phase. The button gating needed two more entry points. The watchdog must attribute unconditionally when it fires.
- Two automatic decisions awaiting ratification. The timeout-splitting strategy came with options A, B, and C, and A was chosen, the one with zero database migrations. The copy for the no-progress timeout came with five candidates in multiple languages.
- Tests and evidence: 914 vitest tests passed, the Go and Rust tests were green, and two real browser sessions each triggered a different timeout card and each left a screenshot.
- Three residual risks written out honestly. One of them, "a real 30-minute model stall is hard to construct in the test environment", carried the note "hard to reproduce" on the submission for QA.

![The SHK-158 task detail, with the requirement and fix summary, the self-audit summary, the v1-to-v2 correction table, the tests and evidence, and the residual risks](../assets/images/ud-testing-package.webp)

*The SHK-158 task detail, with the requirement and fix summary, the self-audit summary, the v1-to-v2 correction table, the tests and evidence, and the residual risks.*

The next morning Jim reviewed the package, confirmed the fix, and replied `[SUBMIT FOR QA]`. Orion merged the code into the `staging` branch, and the task moved to Ready for QA.

The testing flow ran on its own as well. The API test analysis confirmed zero API changes, so no new cases were needed. The white-box verification ran three sets of focused unit tests, Rust, Go, and frontend, and all passed. The case design produced 3 cases. The chain of testing agents relayed all of it without a person routing it, and Jim confirmed that it passed acceptance.

![The test cases on SHK-158 and the conversation in the task](../assets/images/ud-qa-thread.webp)

*The test cases on SHK-158 and the conversation in the task.*

### Timeline

| Time | Event | Who |
| --- | --- | --- |
| Nov 5, 17:31 | The screenshot is posted: a run of 84 minutes was stopped as a timeout | A person, with one screenshot |
| Nov 5, 17:35 | Task SHK-158 is created with priority high and the label `workflow:auto` | Task Assistant |
| Nov 6, 00:40 | The night-dispatch Autopilot scans the tasks that are Not started and hands one out | Autopilot |
| Nov 6, 00:41 to 02:35 | Diagnosis, self-audit, implementation, clean-room review, and verification, in 114 minutes | Orion |
| Nov 6, 01:54 | Non-blocking broadcast of the final plan: reading, archaeology, and falsification | Orion |
| Nov 6, 02:34 | The testing package is delivered, and Orion stops to wait for `[SUBMIT FOR QA]` | Orion |
| Nov 6, morning | Jim reviews the package, confirms the fix, and replies `[SUBMIT FOR QA]` | Jim |
| Afterwards | Merge into `staging`, the task moves to Ready for QA, and the testing agents relay | Orion and the testing agents |

People did three things on this task. Someone pasted a screenshot to start it, someone reviewed the package once in the morning and confirmed that the code could merge, and someone confirmed that testing passed.

## Orion's workflow

Orion's instructions are not a role prompt. They are a fixed flowchart with 13 stages. From initialization to the wait for the submission for QA, every stage advances without a break in the same run:

![How Orion moves a requirement forward: init, screenshot_context, initial_diagnosis, and initial_idea lead into a self_audit panel with four attacks. What survives becomes v2, then plan, implement, clean_room_review, verify, pending_review, the single human gate wait_confirm_ship, ship, and done](../assets/images/orion-workflow.svg)

*Orion's workflow. Stages 1 to 11 run straight through. Only stage 11 waits for a person.*

The 13 stages in detail:

1. **init.** Confirm the workspace you are in. Read the repository's own rules, such as `AGENTS.md`, the test commands, and the branch strategy. Read the task snapshot and every attachment, and pick the baseline branch by the task priority. Pull the lessons ledger at the same time, and read every lesson a human has corrected once before starting.
2. **screenshot_context.** Screenshots, recordings, red boxes, arrows, and attachments are first-class evidence. Understand the symptom before going into code. The entry point for SHK-158 was that screenshot of 84 minutes 18 seconds.
3. **initial_diagnosis.** Write falsifiable candidate root causes in `diagnosis-v1.md`, and map the visible symptom to candidate code paths and core files. Diagnosis only at this point, and no code changes.
4. **initial_idea.** Draft a first plan in `idea-v1.md`, and grade every change: `CORE_FIX` for the core fix, `REQUIRED_SUPPORT` for the support it needs, or `ARCHITECTURE_FOLLOW_UP` for an architectural follow-up that is not touched this time.
5. **self_audit.** This is the heart of the flow. Orion has no human gate for confirming the plan, so the reliability of the plan rests entirely on this stage. It works by launching four attacks on the v1 diagnosis and the v1 plan it has just written. What survives is recast as the final v2, `diagnosis.md` and `idea.md`, with a v1-to-v2 correction table. Orion then posts a **non-blocking broadcast of the final plan** and goes straight into the next stage. The 01:54 message above is one: it states the blind spot in v1, the archaeological findings, and the corrections, and its status is marked Running.

   1. **Commit archaeology.** At least 15 core files over the last 30 days, to learn who recently changed this code and why. This is not only about finding the root cause. It is also a guard against mistakes, because the archaeology often shows that a piece of logic which reads as redundant is a defense added by the previous requirement, and removing it introduces a regression. For SHK-158, Orion examined 21 core files at this step and cross-checked three earlier requirements before it confirmed who had reused the misleading copy.
   2. **Breadth ledger.** At least 50 related files go into the reading ledger `read-ledger.json`, which a script keeps, so that the agent cannot conclude after reading three files. SHK-158 finished with 54.
   3. **Forced falsification.** Three falsification charges against the v1 diagnosis and plan, written into `self-audit.md`. At this step the v1 of SHK-158, "the duration-limit check seems to be wrong", was falsified into "the 30-minute inactivity sweep killed the run". Along the way Orion found the reversed comparison operator in the watchdog, a defect that is hard to notice even when the code is read in full.
   4. **Scripted hard gate.** The numbers above are verified by the dual-mode script `coverage.mjs --collect/--verify`. A non-zero exit code blocks the move into implementation. **Whether Orion has read enough is decided by a script, never by its own account.**

6. **plan.** Produce the implementation plan from v2.
7. **implement.** Change code, add tests, and follow the repository's existing patterns.
8. **clean_room_review.** Set aside the role of implementer and check the work again to a reviewer's standard. Is the root cause actually solved? Have all the callers been migrated? Do the tests cover the risks? Is an old path left behind? A blocking issue leads to a patch and a second review, for at most 6 rounds. If a blocking issue remains after 6 rounds, a circuit breaker hands the task to a person. That stops the agent from running forever in a loop where it writes, reviews, and repairs its own work.
9. **verify.** Run the tests the repository declares, and verify for real according to the nature of the change. Passing tests are only half of the evidence. A UI change needs a real browser and a screenshot, and a backend change needs API, log, or command output. For SHK-158, Orion opened two real sessions in the local task environment, triggered each of the two timeout cards, and left a screenshot of each.
10. **pending_review.** Assemble the testing package: a before-and-after comparison of the behavior, a summary of the self-audit corrections, a layered architecture impact table that shows which layers changed and which were verified to have no change, every automatic decision with its candidates, the verification evidence, and the Compare link.
11. **wait_confirm_ship.** The only gate. Only a message from the task assignee that ends with exactly `[SUBMIT FOR QA]` unlocks delivery. "OK", "continue", and "approved" never unlock it, and the agent never sends the token to itself. To choose a different option, reply `Q2=B [SUBMIT FOR QA]`, and both take effect.
12. **ship.** Rebase onto the latest baseline, merge, push, run the `git merge-base --is-ancestor` check, update the task status, and add the "QA note" label for testing. The label carries only information that cannot be seen in the code, such as "hard to reproduce" on SHK-158.
13. **done.** At wrap-up, write the task's new class-level lessons back to the lessons ledger, both to the global ledger and to the Space knowledge base, so that the next task pulls them automatically at initialization.

## Why Orion is designed this way

### One human gate, because review became measurement

A traditional flow uses a "plan confirmation" gate to protect against the risk that a wrong plan means wasted code. Orion has no such gate. In its place are the four measurable requirements of the self-audit: commit archaeology on 15 files, a reading ledger of 50 files, three forced falsifications, and the hard gate of the script's exit code. When every claim in the plan can be traced back to archaeological evidence and the reading ledger, the marginal value of a person confirming the plan is low. What is really worth a person's time is the final ratification, at the moment when the evidence is most complete.

### Conservative automatic decisions, and a circuit breaker on hard limits

Without a person confirming the plan, what happens when the agent meets an open question? The answer is a conservative automatic-decision protocol. At the point of discovery, Orion enumerates every reasonable candidate and decides by the smallest blast radius. It takes only the core fix plus the necessary support, and does not expand public APIs, schemas, or migrations without authorization. Every decision, with its candidates and the reasoning, goes into `state.auto_decisions` and is handed to a person for ratification in one go at the `[SUBMIT FOR QA]` gate. For SHK-158, the timeout split went with option A, zero database migrations, rather than option B, which was prettier but needed a cross-version change to an enum. That is this principle at work.

Only four kinds of hard limit allow Orion to really stop and wait for a person:

- An irreversible or destructive change
- Requirements that directly contradict each other
- A system-level block: missing metadata, corrupted state, or more than 6 review rounds
- Repository rules that conflict with each other

When a hard limit triggers, Orion lists the options in a compact choice table. A person's reply to "waiting for human input" is itself the decision. No confirmation token is needed, and Orion records the reply and continues.

### A state machine and stage artifacts

- **A persistent state machine.** `.sharkly-task/state.json` is the only authority on the stage. It is written atomically and can be recovered from a checkpoint. When a session breaks, the run resumes from the state file and the stage artifacts, and it never rebuilds progress from chat memory.
- **Stage artifacts as evidence.** `diagnosis-v1.md`, `idea-v1.md`, `self-audit.md`, `read-ledger.json`, `review-report.md`, `verification/matrix.md`, and `ship-summary.md`. Without the corresponding file, the stage cannot be declared complete, and a "diagnosis complete" in the chat has no effect.
- **Stage-specific Skills.** The main instructions cover only the flow and permissions. Six protocol Skills, context, idea, selfaudit, implement, verify, and deliver, cover how each stage is done in detail. Before entering a stage, Orion must read the Skill in full and leave a trace in the state history, and the artifact must match the Skill's template.
- **A reply contract.** Every message ends with a status footer: phase, status, evidence, blocker, authorizer, Skills loaded, and next step.

For more on the persistent state machine and stage artifacts in Orion's instructions, read [agents/orion.md](../agents/orion.md).

## Lessons

### Fewer gates, more throughput

The early version of this flow had several human gates. The agent stopped every few steps to wait, people were interrupted again and again, and the flow never got fast. We kept subtracting, and now only `[SUBMIT FOR QA]` is left. What we learned is that **the value of a human gate is not in how many there are, but in whether the evidence is complete at the moment it stops.** Before the `[SUBMIT FOR QA]` gate, the self-audit corrections, the architecture impact, the automatic decisions, and the verification evidence are all packed. A person makes one fully informed ratification, which is far more reliable than nodding along throughout the process.

### Fewer gates, more demanded of the reviewer

Subtraction removed the process burden, not the burden of judgment. It compresses the frequent nods that used to be spread across several gates into one careful review before `[SUBMIT FOR QA]`. Whether that review is done carefully decides the floor of the whole flow:

- **Read the package.** The root cause, the architecture impact, the automatic decisions, and the residual risks are all in the testing package. Stamping it without reading is dismantling the last line of defense with your own hands. The package for SHK-158 stated that "a real 30-minute model stall is hard to construct in the test environment". A person who reads that line accepts the "hard to reproduce" scope of the tests, instead of asking afterwards why they did not cover it.
- **Be able to choose differently.** Every automatic decision comes with its candidates: the timeout split had options A, B, and C, and the copy had five candidates. Ratifying is not the same as agreeing. When a better option is visible, a one-line reply of `Q2=B [SUBMIT FOR QA]` switches to it. That requires the reviewer to understand the trade-off: why the default was option A with zero database migrations, rather than the more thorough split of the enum.
- **Discipline binds people too.** The token gate stops the agent from acting on its own initiative. It does not stop a person from waving something through. Once `[SUBMIT FOR QA]` is sent, everything is ratified, so it has to be treated as the final review before code merges, and not as a read receipt.

With fewer gates, a person's check matters more, not less. Never wave one through.

### Night runs are cheap, fast, and uncontended

Scheduling batch work after midnight has two practical gains besides freeing people's time. Models are cheaper and faster off peak, and the shared development Computers are idle at night, so 20 concurrent runs do not interfere with the interactive tasks that people are watching during the day. Dispatch at 00:40, deliver within two hours, review in the morning. The timetable is itself part of the design.

### One protocol, three clones

Orion is not one agent. It is one main agent plus two clones, and all three use the same instructions. The main agent runs the Antigravity Runtime with gemini-4-argon-high. Orion AgyK also runs Antigravity, on a different Computer. Orion OMP switches to the oh-my-pi Runtime with the GPT model. The three share the same instructions byte for byte, so an upgrade to the instructions takes effect on all three at once, and differences in behavior can only come from the Runtime and the model.

The division of labor is designed as well. Night dispatch deals tasks out one to one between the main agent and AgyK, so two Computers take turns and serve as a check on each other. OMP is not on night dispatch. It takes work that is assigned directly, much of it urgent hotfixes based on the `main` branch. Three ways in, one discipline out.

| | Orion (main) | Orion AgyK | Orion OMP |
| --- | --- | --- | --- |
| Runtime and model | Antigravity and gemini-4-argon-high | Antigravity and gemini-4-argon-high | oh-my-pi and GPT |
| Where tasks come from | Night dispatch and direct assignment | Night dispatch and direct assignment | Direct assignment only |
| Tasks | 52 | 27 | 22 |
| Runs | 69: 52 completed, 16 failed, 1 cancelled | 34: 26 completed, 5 failed, 3 cancelled | 22: 22 completed, 0 failed |
| Median completed run | 72 minutes | 69 minutes | 56 minutes |

With one protocol and one set of health metrics, completed count, failure rate, and duration, in one table, we can choose a Runtime and a model more effectively. There is a practical engineering gain as well. The three Computers add up to 60 concurrent tasks, and when one Runtime fails the other two keep taking work.

### Automatic decisions stay conservative, and lessons close the loop

- The deciding principle is always the smallest blast radius. Downgrade an uncertain plan, and leave expansive options for `ARCHITECTURE_FOLLOW_UP`.
- Being sent back is not the problem. Not recording it is. The only task testing sent back in 10 days, SHK-14811 on the core path of the network proxy, happened to be of the most deeply coupled kind. That kind of lesson goes into the lessons ledger and constrains the next task of the same kind.
- Evidence appears where the decision happens. Screenshots go straight into the conversation. Evidence that can only be found by clicking through several levels of directories might as well not exist.

## Closing

Once review is measured, decisions are recorded, and evidence is checked by a script, **the "plan confirmation" gate can be removed**. People step back from approving the process to ratifying the result. What needs a person's words is down to a few `[SUBMIT FOR QA]` a day.

The place where trust rests has moved as well, from controlling the process to controlling the evidence. The state machine decides how far Orion goes. The stage artifacts keep the evidence of what it did. The coverage script stops self-deception. One token gate guards the last step onto the team's branch. Every step can be checked, interrupted, and recovered. That is what makes unattended operation safe enough to be really unattended.

An unattended process does not mean an unchecked result. An agent cannot take responsibility. People still have to review what the agent produced and decide in the end whether it passes. That is how efficiency and quality hold together.
