# Five principles for AI-native engineering, learned the hard way

On the evening of November 5, a colleague named Michael pasted a screenshot into our Slack channel. A session had run for 84 minutes and 18 seconds and then been stopped. The error card said the run had hit its time limit, yet the configured limit was nowhere close. The Task Assistant turned the discussion into task SHK-15156. Nobody touched the task that evening.

At 00:40 the nightly dispatch handed it to an agent called Orion. Orion reconstructed the production run and dug out three root causes. One of them was a comparison operator that pointed the wrong way. At 02:34 it posted its testing package and stopped to wait for a review. The change reached across the Go, Rust, and frontend layers: 22 files. The next morning a colleague reviewed the package and replied `[SUBMIT FOR QA]`. The code merged, and the automated tests took over.

People did three things in that story. Someone pasted a screenshot, someone reviewed a package in the morning, and someone accepted the result after testing. Orion worked for the other 113 minutes.

Over the past few months we have written up each step of this loop: how a Slack thread becomes a task, how an agent fixes bugs on its own, how API coverage was built. Those articles describe what we do. This one steps back to the ideas underneath them.

One thing to say first. None of these ideas came from a whiteboard. We picked up each one after something broke, so every principle below comes with the failure that taught it.

## 1. Fewer hallucinations come from more context

Plenty of teams have been burned by an agent. It answers with complete confidence, and the key fact turns out to be invented. We run dozens of agents on Sharkly, and their output goes straight into our production workflow. That works because each agent can read enough real information. Writing "do not make things up" a hundred times in a prompt does less than one complete context.

Inside Sharkly, an agent can see several kinds of context:

- The full repository and the documentation in it.
- Related past tasks and the discussions on them.
- Every attachment on the current task.
- The git history.

A product manager often describes a requirement with a few lines of background and some bullet points. The agent reads the current implementation, looks up how a similar feature was handled, and comes back with a few options for a person to choose between. It can offer options because it read them out of the code.

For context to be complete, the frontend and the backend also need to live in one repository. An agent follows a single user action from the page entry to the API request, then on to the business logic and the storage. Split the repositories and that line breaks.

Information conflicts need a written answer, too. Sherlock, the agent we use for bug fixes, has an order of authority in its instructions: rules declared in the repository outrank the model's memory. In its words, remembering how a framework is usually configured does not prove that this repository should be configured that way. The repository declares its test commands and branch rules, and Sherlock follows them instead of choosing the most convenient interpretation.

Git history is part of the context, and it often saves the day. Orion's workflow requires commit archaeology on at least 15 core files over the last 30 days. The reason is practical. The archaeology often shows that a piece of logic which reads as redundant is a guard added by the previous requirement. Removing it while you are there introduces a regression. The current code alone does not carry that information.

The rule on the Slack side is the same. Keep the discussion in one thread, create the task as soon as there is a preliminary result, and leave the original screenshots and messages in the thread for the agent to read.

## 2. Speed comes from fewer round trips

We have seen many teams use agents like this. A person watches the agent work, the agent reports after each step, and the person answers "continue". The person becomes the slowest part of the process.

We do the reverse. The agent designs its own approach, people only make decisions, and the number of decisions is pushed down to the minimum.

We got here by subtraction. Sherlock's first instructions had seven human gates. The agent stopped every few steps to wait, people were interrupted over and over, and the flow never got fast. We cut the gates to two: `[Start Development]` and `[SUBMIT FOR QA]`. Orion goes further and keeps only `[SUBMIT FOR QA]`.

Our rule of thumb is that a gate is worth keeping only when the agent holds complete evidence at the moment it stops. By the `[SUBMIT FOR QA]` gate, the self-audit corrections, the architecture impact, the automatic decisions, and the verification evidence are all packed and waiting. A person then makes one fully informed decision, which is far more reliable than nodding along all day.

A normal bug for Sherlock goes like this. It spends 14 minutes finding the root cause and presents three options to choose from. A person replies `1A 2A 3A [Start Development]`. Sherlock works for 37 minutes and returns a pull request, a preview link, and screenshots of the fix. The person confirms the fix and replies `[SUBMIT FOR QA]`. The code merges and goes to testing. The person judged twice, which is how one engineer gets through dozens of bugs a day.

Do not watch it work, and do not worry about how long it takes to answer. Every Orion message ends with a status footer that states the phase, the evidence, and the next step, and then it keeps working. At 01:54 that night it posted a short broadcast: it had finished reading the month's commits, falsified a blind spot in its first diagnosis, and finalized the second version of the plan. That message blocks nothing. Orion went straight into the next phase without waiting for an answer. We schedule batch work for the night, when models are cheap and quick and the shared Computers are idle. By the time people wake up, the testing packages are waiting in the tasks.

Fewer gates raise the bar for the gates that remain. `[SUBMIT FOR QA]` ratifies every automatic decision Orion made along the way, so it has to be treated as the last review before code merges. It is not a read receipt. The testing package for SHK-15156 listed one residual risk: a real 30-minute model stall is hard to reproduce in the test environment. The reviewer read that line and accepted the "hard to reproduce" scope of the tests, instead of asking afterwards why they had not covered it.

Ratifying is not the same as agreeing. When Orion picks option A on its own, it attaches the B and C candidates with the reasons. To choose differently, a person replies `Q2=B [SUBMIT FOR QA]`, and the change takes effect with that one line.

## 3. Quality comes from self-review

After the plan-approval gate was removed, a new question appeared. If the plan is wrong, the code was written for nothing. Who carries that risk?

Orion's answer is to launch four attacks on the plan it has just written.

1. **Commit archaeology.** At least 15 core files over the last 30 days, to learn who changed this code recently and why.
2. **A breadth ledger.** At least 50 related files go into a reading ledger that a script keeps, so the agent cannot conclude after reading three files.
3. **Forced falsification.** Three charges against its own diagnosis, written into a self-audit document.
4. **A scripted hard gate.** A coverage script in the repository verifies the numbers, and a non-zero exit code blocks the coding phase. In Orion's words, "I have read enough" is decided by a script, never by the agent's own account.

These four attacks have caught real problems. On the SHK-15156 night, the archaeology covered 21 files and the ledger recorded 54. The first diagnosis said "the time-limit check seems to be wrong". Falsification turned it into "a 30-minute inactivity sweep killed the run", and along the way it found a watchdog comparison that pointed the wrong way. That is the kind of defect that is hard to notice even when reading the code in full. What survived was recast as the second version of the plan, with a correction table from version 1 to version 2.

The implementation is not the end. Orion runs a clean-room review next. It sets aside its role as the implementer and checks the change with a reviewer's standard. Is the root cause actually solved? Have all the callers been migrated? Is an old path left behind? A blocking finding leads to a patch and a second review, for at most six rounds. If problems remain after the sixth, a circuit breaker hands the task to a person. That breaker is deliberate. It stops the agent from running forever in the same write, review, and repair loop.

The same idea looks different in the testing agents. A hallucination in testing is treating the implementation as the expected behavior. This really happened. A requirement was to remove an old behavior, but a code comment still described that behavior. Whitney, our white-box agent, found the comment, took it as the expectation, and reported the new behavior, the one the requirement asked for, as a bug. The verdict was backwards.

The rule is now fixed. Only the requirement side decides what is right: the requirement text, the acceptance criteria, the product docs, and the user's own words. Code comments, commit messages, and the agent's own inferences do not count. Reading code is allowed for three things only: finding that a requirement cannot be built, flagging observations, and marking where the implementation seems to differ. The instruction says it in one line: use the code to find the enemies of the requirement, never to vouch for the implementation.

April, the agent that maintains our API cases, has another rule that we think is the most worth copying. When an API's behavior changes, April may not throw the question at a person. It reads the code first and answers four questions: is the change intentional, how wide is the impact, is old data compatible, and is there an edge risk. It gives an A or B recommendation with commit evidence, and a person makes the final call. The rule comes from something a colleague said: "We are a vibe-coding team. If we ask a developer to confirm, the developer will ask an AI anyway. The agent might as well read the code and give us the answer."

Self-review comes down to one thing: do not trust the first conclusion. Force a return to every source of information to check it again.

## 4. Complete automated testing is what makes the rest safe

The confidence in the previous sections has a bill attached. Orion can change three layers of code unattended at night, and it can settle the design in one pass, only because a mistake gets caught. One thing catches it: complete automated testing.

The verification list on that task looked like this. The 914 vitest tests passed, the Go and Rust tests were green, and two real browser sessions each triggered a different timeout card and each left a screenshot. Orion's instructions say that passing tests are only half of the evidence. A UI change needs evidence from the real interface, and a backend change needs API, log, or command output. In its first ten days, the tests sent Orion back once. That lesson went into the lessons ledger and now constrains its next task of the same kind.

The day-to-day guard is a chain of testing agents, started by a change in task status. Whitney does the white-box pre-check, Casey designs the cases, Willa executes them in a browser, Dex executes them in the desktop app, and Reed checks the version.

The numbers show the effect. Sharkly ships almost every day, and the changelog often carries a dozen improvements in one day. On the API side we built 62 test scenarios around 1,008 endpoints and pushed coverage above 99%. The agents ran for 25 hours in total.

A few hard requirements make the tests deserve the word "safety net", and all of them are written into the repository:

- The tests cover the logic that matters and breaks quietly, with a floor for permission checks, status transitions, and boundary conditions.
- The results are deterministic. They do not depend on the external network, on the state of one laptop, on today's date, or on a random value.
- The repository says how to run every test, and how to run only the tests related to one change.
- The tests sit in the commit gate, so basic problems are stopped before they reach a version.

One rule exists just for agents: if the test did not run, it does not count as passed. Whitney used to skim the code and write "white-box test passed". Now four conditions have to hold: the test command really ran, it ran on the right baseline, it exited with code 0, and it covers the relevant scope. When a change is too large to finish, the agent lists the untested branches honestly and never marks them as tested.

Evidence has to be reachable, too. In one round of cases, Dex delivered 71 screenshots and 8 recordings. A reference to a recording must include the file name, the case ID, and the second. Evidence you cannot find is the same as no evidence.

## 5. Shared resources and open permissions decide how far the rest goes

This one looks the least like a technical decision, and it decides how far the other four can go.

Start with open context. The testing agents need to read the code. The white-box pre-check and the API reconciliation both take the server's route table as the complete set of endpoints, and without the code they could only test the surface. Product managers write code with agents, too. Today about 50% of our feature requests need no developer. The product manager assigns the requirement to an agent, and the agent writes the code, opens the pull request, and submits it for QA. Our designers stopped using Figma. They change the interface with agents and review the submitted tasks by walking through them. When information and capability are open, one person's context can be the whole context.

Open does not mean unguarded. An agent can never send the `[SUBMIT FOR QA]` token itself, and an "ok" or "continue" in a chat message unlocks nothing. Information and execution are open. The power to approve stays with people.

The sharing half starts with Computers. Sherlock, Orion, and April all run on shared team Computers that stay online around the clock and depend on nobody's laptop. A laptop sleeps, and it gets used for other work. When an agent is cut off halfway, the context it had read is wasted. Orion is one main agent plus two clones on three Computers, with 60 concurrent runs in total. If one Runtime fails, the other two keep taking tasks.

One level up is shared instructions. Every agent's prompt is public, including the full instructions for Sherlock and Orion, and all of them keep changing. The way they change is shared, too. When one agent hits a pitfall, the whole team gets the same rule, and the same rule appears almost word for word in several instruction sets. Shared Skills are imported into Sharkly once, every agent uses them, and a change reaches the whole team.

When we built the documentation pipeline, we wrote one sentence: turn one employee's configured workflow into a capability the whole team can repeat every day. That sentence describes what we think is the most valuable thing in an AI-native organization. An agent that one person tuned, the rules that person learned from failures, and a pipeline that person got working should not stay locked on one Computer and in one head. They can become assets that the whole team can use at any time. Someone is on call around the clock, someone keeps improving them, and the more people use them, the faster the rules get written.

## How the five fit together

These five depend on each other. With enough context, self-review has material to check, and the agent has something to attack. With complete tests, people dare to remove all but one human gate. With open information and permissions, one person's setup can grow into the team's asset. Leave any one of them out and the others lose value.

This is far from finished. Every agent's instructions keep changing, and the numbers in this essay are a snapshot from the day it was written: Sherlock completes 90% of its tasks, and 85% of Orion's unattended tasks reach the delivery channel. Next month the numbers may be different.

A team that wants to try this does not need to roll everything out. Pick the most painful step and give that one to an agent, whether it is requirement triage or testing. Prepare three things first: enough context, a repository with tests you can trust, and one shared Computer that stays on around the clock. Once it is running, the failures will teach you the rest.

## Read next

Every case in this essay comes from a practice we have published. The details are in these articles:

- [Bug fixing with one agent and a state machine](practices/sherlock-bug-fixing.md)
- [Unattended development at night](practices/unattended-development.md)
- [Building Sharkly with Sharkly](practices/building-sharkly-with-sharkly.md)
- [What we learned writing test-agent instructions](practices/testing-agent-lessons.md)
- [API testing: from zero to 99% coverage](practices/api-testing-coverage.md)
- [From Slack thread to task](practices/slack-thread-to-task.md)
- [A documentation pipeline that follows releases](practices/docs-pipeline.md)
- [API testing on every release](practices/api-testing-per-release.md)
- [Autopilots: what starts without being asked](autonomy.md)
- [Agent instructions](agents/README.md)
