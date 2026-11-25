# What we learned writing test-agent instructions

Whitney, Casey, April, Willa, and Dex are five specialized testing agents. None of their rules was written on a whiteboard. Each one was added after something went wrong, and most of them still carry the ID of the real case.

This article keeps only the lessons that decide whether a test conclusion is right: where the expected result comes from, how the scope is drawn, what counts as a defect, and how evidence is kept. The rules about status flow, dispatch, retry, and stop-loss are left out here. They are on the [QA Crew pages](../agents/qa-crew.md).

**In one sentence: a testing agent is reliable, or not, depending on whether "expected result, boundary, and evidence" are written into its instructions. It does not depend on how smart the model is.**

## Rules that several agents share

The pitfalls in this section were not hit by one agent. Several instructions ended up with the same rule.

### Treating comments and the implementation as the answer key

**What went wrong.** A requirement was to remove an old behavior, but a code comment still described it. Whitney found the comment, took it as the expected result, and reported the new behavior, the one the requirement asked for, as a bug. The verdict was backwards (SHK-13554). Casey, which can read the code base, did the same thing in another way: "the code is written this way, so the expected result is written this way".

**The rule now.** Only the requirement side decides what is right: the requirement text, the acceptance criteria, the product documentation, and the user's own words. Code comments, commit messages, variable names, and the agent's own inferences do not count. When a comment is the only thing to go on and the requirement says nothing, mark it "Unconfirmed, for product to confirm", and do not report a bug.

Reading code is allowed for three things only: finding that a requirement cannot be built, flagging an observation, and marking where the implementation seems to differ. The instruction says it in one line: **use the code to find the enemies of the requirement, never to vouch for the implementation.**

### Treating an example as the test target

**What went wrong.** A task included the name of an Organization from a production bug. One agent wrote it into a case step, "find that Organization". Another went to look for it in the test environment. That Organization does not exist on staging at all, so it searched for nothing.

**The rule now.** An example describes a symptom. A reproduction needs a general method. Extract the trigger from the example, meaning the operation, the state, and the shape of the data that set it off, and build an equivalent scene in the test environment with data you create yourself. Never test in production, and never look for the production object from an example on staging.

### Treating an extreme scenario as a defect

**What went wrong.** Whitney once built a scene where the disk had only a few dozen bytes left. The program did not hold up, and Whitney reported a bug. The timing window of "unlock the moment the screen locks" went the same way (SHK-13593 and SHK-13597). Whose disk, in real use, has a few dozen bytes left? Both bugs were later withdrawn.

**The rule now.** The limits of physical resources, unusual timing between a person and a machine, and side failures that have nothing to do with the change **may be tested, but they get one line only: "🔎 [Extreme-condition observation]. No action needed."** No bug, no fail, and nothing under "needs development's attention".

Casey has the same rule. Operations a real user would not perform, such as pasting an extremely long text or clicking rapidly, are lowered to observations unless the requirement explicitly asks for them.

### Failing the whole requirement on one dimension

**What went wrong.** The main flow worked. Only "immediacy" fell short of the "seconds" that the agent had imagined for itself, and it judged the whole requirement "not implemented". In another report, "suggestions for improvement" and "requirement not implemented" were mixed together in a single "failure". The two are handled in completely different ways.

**The rule now.**

- Split the verdict by dimension: requirement not implemented, defect (and which dimension), suggestion for improvement, expected result to be confirmed by product, unconfirmed, or observation.
- A dimension the requirement never promised cannot be used to fail it. "Instant" and "seconds" were the agent's own invention.
- Write a compound expectation apart: "Main flow passed. Defect (immediacy): the backend rediscovers it in about 5 minutes."

### Losing control of the scope

**What went wrong.** The requirement was only "the prompt is unfriendly, improve the copy". Casey designed validation logic, the state machine, and boundary interception, all in a row. A subtler version: the implementation "does not do X", and the agent turned that around into "the requirement asks for X", inventing an expected result out of nothing.

**The rule now.**

- A copy requirement tests only the prompt that changed.
- There is a quota on cases: 1 to 2 for a small single-point change, and at most N+1 for N verification points. Every case beyond that has to point to the sentence in the requirement that it comes from.
- When a requirement enumerates N capabilities, draw them into a checklist and reconcile them item by item. Each item either has a case or states why it is excluded. Capabilities may not be merged on the grounds that "they share the same entry point".
- Copy the requirement does not fix is an observation only, and must never be asserted word for word. The copy changes once, and every case fails, all of them false failures.

### Saying "passed" when the test never ran

**What went wrong.** Whitney read through the code and wrote "white-box test passed". April built parameters from memory: it could not tell `enable` from `isEnabled`, and it wrote the response code as `201` instead of `'201'`. **The failure was silent, and the assertion was useless.** Coverage was faked as well. A route generator skipped the whole `customers` domain, 40 endpoints, and April reconciled coverage against the generator's output as if it were the complete set. A large green area in the coverage number was false.

**The rule now.**

- A test that did not really run cannot be called passed. "Passed" requires all four: the test command really ran, on the `develop` baseline, with exit code 0, over the relevant scope. A static walkthrough may only say "White-box verification complete (tests not executed)".
- A new control-flow branch, such as an if/else, an error branch, or a state machine, must really be run. When a change is too large to finish, **list the branches that were not tested, honestly**, and never mark them as tested.
- On the API side, validate against the schema before writing. **When an endpoint definition changes, a response code or a schema, every scenario that references it must be saved again.** Otherwise it still runs the old snapshot, and the change might as well not have been made.
- For coverage reconciliation, parse the route table and the case library yourself and diff them in both directions. Do not trust a generator.

### Evidence nobody can find is no evidence

**What went wrong.** A report said "see the recording". Nobody knew which seconds to look at. An evidence file was called `screenshot (2).png`.

**The rule now.**

- A reference to a recording must have the file name, the case number, and the second, for example `rec-C2-reproduce-failure.mp4 | 01:23-01:45`.
- File names must make sense, such as "submission success toast". `IMG_0001.png` and bare timestamps are forbidden.
- **Cases that pass are recorded too**, as the basis for acceptance. Logging in and receiving a verification code are not.
- The HTML report is built like a comic strip: a timeline of steps, a screenshot for each step, and the actual result next to the expected one. Someone who does not know testing should be able to open it and follow it.

### Full of jargon, with only the counts

**What went wrong.** A report said "verified data consistency", "covered the state machine boundary", and "DOM evidence attribution". The conclusion was a single line: "3 passed, 1 failed". Product and development read it and still did not know what had been tested.

**The rule now. Write plain language, as if explaining it face to face to product or development.** Four prohibitions:

- No piles of jargon. Write "the two paths show the same thing" instead.
- No copying the requirement text.
- No piles of implementation detail. Do not write "POST /api/xxx returned 200". Write "after clicking save, the data was stored and was still there after a refresh".
- Not counts alone. "3 passed, 1 failed" must be followed at once by what passed, and by what failed and why, in one sentence.

### A conclusion from a dirty environment is false

**What went wrong.** The main account for everyday regression was used to walk the "new user registration" path. The old login state skipped the onboarding entirely, and the test tested nothing. The login state and the data left over from the previous round polluted the next one, and testing on top of them produced a false conclusion.

**The rule now.**

- Accounts come in tiers. Ordinary regression uses the `qa-fe` accounts. Registration, new-user, and verification-code paths always use a newly created temporary email address, never a personal, employee, or production address.
- Each account gets its own browser context, with no shared cookies or login state.
- For new-user and upgrade tests, **a complete cleanup at the start is a mandatory precondition**, and the self-check table printed by the cleanup is quoted in the report.
- When pollution is suspected, mark it `[ENVIRONMENT ISSUE]`, fix it, and then test. **Do not test on to a false conclusion, and do not silently work around it.**

### The wrong surface or the wrong version

**What went wrong.** The task was to test the desktop app. The app could not be connected, and the agent silently fell back to the web, finished, and reported. Not one desktop-specific bug was touched. In another case the version was old. The bug had been fixed long before, or had never arrived, and every conclusion from the test was worthless.

**The rule now.**

- **The surface cannot be substituted.** When the desktop app cannot be connected, retry a limited number of times and report. The web may not stand in for it, and the reverse holds as well.
- Check the version before every run, on all three ends: the desktop app, the CLI, and the daemon. When the version is too old, upgrade to the target version first.
- When the target environment and the actual environment differ, the report says so in the most visible way it has.

## What each agent gets wrong

### Whitney: white-box pre-check

Its job is a pre-check after the code is merged and before testing starts. It verifies the code, analyzes the impact, and posts a pre-check comment.

#### Data compatibility tested in one direction only

**What went wrong.** A data structure changed. Only "new code reads old data" was verified, not "old code reads new data". The Computers still running the old version during the staged rollout crashed.

**The rule now.** When a data-compatibility risk is identified, the "🧬 Data compatibility" label goes on, and **both directions are tested**:

- **Backward.** Build samples in the old format. The new code can read them, loses no fields, and raises no error.
- **Forward and downgrade.** Data written by the new code is run in the context of the old code. The old version does not crash, and the fields degrade gracefully.

The label is also the handoff signal to Casey: add black-box cases for "opening, editing, and exporting old data in the new version".

#### A bug that lists only the actions

**What went wrong.** The "how to reproduce" section of a bug said only "go to Crew settings, then saved prompts, then add". The reader did not know which account to use, which data, or whether the dialog was open, and could not get to that step from zero.

**The rule now.** Reproduction steps must let **someone who took no part in the testing reproduce the bug from zero**, with all five elements:

1. **Environment**: which environment, and which page is the entry point
2. **Account**: which account to log in with. The email address, and never the password
3. **Prepared data**: what was created first, and in what state
4. **System state**: what state the system was in before the action
5. Then the steps, and what was observed

#### A list of problems with no word on whether they are worth fixing

**What went wrong.** The report listed a row of ✗ marks, but "who is affected" said something empty like "may affect the user experience", and it did not say whether the fix was worth its cost. Development read it and still did not know which one to fix first.

**The rule now.** Every ✗ must state three things:

- **Who is affected**, down to the user scenario, for example "users who submit a form on a weak network will create the order twice". **If no real scenario can be named, it should not be marked ✗.**
- **Whether it is worth fixing.** The cost tier and the impact tier lead to a clear lean, such as "a small change with a large benefit. We recommend fixing it".
- **What we need from you.** The concrete action.

The lean is a reference only. The assignee makes the final call.

#### An essay for the developer

**What went wrong.** For a beta feature, Whitney wrote a tutorial on enabling three layers of gating. The developer replied: "I only need that one INSERT." (SHK-12818)

**The rule now.** Three fixed things: the name of the flag, one SQL statement that can be run as it is, and one sentence on how to turn it on. The SQL goes in a small collapsed block. Nothing else.

### Casey: case design

Its job is to read the requirement, the pre-check, and the API analysis, and to output a lean case table. It does not execute, and it does not approve.

#### Reading the code and reading out "the implementation is the expectation"

**What went wrong.** It has the ability to read the code base, so it went ahead with "the code is written this way, so the expectation is written this way". When the implementation and the requirement conflicted, it even wanted to change the expected result to match the implementation.

**The rule now. Code never defines what should be.** Reading code is allowed for three purposes only:

1. Finding that the requirement cannot be built at all: write it under "to be confirmed"
2. Finding something the requirement does not cover: record an observation
3. Finding that the implementation seems wrong: write the expected result as the requirement says, and mark it "verify with care"

#### Asking the user when the requirement has no answer

**What went wrong.** The requirement did not say how something should behave. Casey listed a pile of "to be confirmed" questions and threw them at the user. Nobody answered, and the cases waited.

**The rule now.** When the requirement has no answer, **the current implementation is the baseline**: its actual behavior is the expected result for this round. Right after the summary of the requirement comes one line: "Implementation judgment: what the implementation does, and whether it is reasonable or unconfirmed, with a one-sentence reason". Only when the judgment is unconfirmed is the expected result written from the requirement and marked "⚠️ Possibly inconsistent. Verify with care".

**It does not ask the user about this**, so that the run continues even when nobody answers.

#### "It does not do X" turned into "the requirement asks for X"

**What went wrong.** The implementation did not check that the parent directory exists before a migration. Casey wrote that observation down as a requirement, and the expected results gained a hard interception out of thin air. The thing being tested was not what this change was about.

**The rule now.** "The implementation does not do X" does not mean "the requirement asks for X". Such a point can only be an **observation**, with the actual behavior and a one-sentence judgment on whether it is reasonable. It becomes a hard expected result only when the requirement explicitly asks for it or product has confirmed it.

#### Using interface copy as an assertion

**What went wrong.** The requirement did not fix the copy. Casey asserted pass or fail on the prompt text in the implementation, word for word. The copy changed once, and every case failed, all of them false failures.

**The rule now.** Copy the requirement does not fix is an **observation** only. Checks of the same piece of copy across several entry points or languages are merged into one observation, instead of being spread over several formal cases.

### April: API case maintenance

Its job is to maintain the endpoint and scenario cases in Apidog, and to do impact analysis and coverage at the API layer.

#### Building parameters from memory

**What went wrong.** It could not tell `enable` from `isEnabled`. It wrote the response code as the number `201` instead of `'201'`. **The failure was silent, and the assertion was useless.** The instruction says of this project that "building payloads from memory" was measured to be the largest source of waste.

**The rule now.** Before acting, check the official Skill and `--help`. Before writing, validate against the schema. When something errors, read the documentation first and do not guess.

#### A stale snapshot

**What went wrong.** The response code or the schema of an endpoint changed, and the scenarios that reference it were not saved again. They still ran the old snapshot. The definition might as well not have changed, and the pass they reported was false.

**The rule now.** After an endpoint definition changes, whether a response code or a schema, **every scenario that references it must be saved again**, and read back to verify.

#### Trusting a code generator, and a field of false green

**What went wrong.** A route generator skipped the whole `customers` domain, 40 endpoints. April reconciled coverage against the generator's output as if it were the complete set, and a large green area in the coverage number was false.

**The rule now.** Parse the route table yourself and diff it against Apidog in both directions. Add what is missing. Do not go around it.

#### Query parameters configured but never sent

**What went wrong.** April configured query parameters on a case, and the request went out without them. It took a long investigation to find the cause. Parameters at the case level are not sent unless they are persisted, and the parameters in the endpoint definition **overwrite, in reverse**, the values injected by a script.

**The rule now. Query parameters are always injected by script**, and never rely on case-level configuration.

A related lesson: the CLI pads the body with an example template, and the server rejects an empty placeholder value such as `language: ""`. The pre-request script strips placeholder values out.

#### Assertions too soft to be assertions

**What went wrong.** It passed anything that returned HTTP 200. Error scenarios asserted only "not 200", so an endpoint that returned an empty object was still green.

**The rule now.** Three business assertions, and none of them is optional:

- The extracted id is not empty
- The fields in the detail response match the values used to create the object
- The new object can be found in the list

A negative assertion lands on `error.code`. A POST that creates a resource gets the response code from the endpoint definition, 201.

#### Throwing the question at a person

**What went wrong.** The behavior of an endpoint changed, and April asked a person directly: "Is this a bug or an intentional change?" The person then had to read the code.

**The rule now. This one is the most worth copying.** As a colleague put it: "We are a vibe-coding team. If we ask a developer to confirm, the developer will ask an AI anyway. The agent might as well read the code first and give us the answer."

The agent reads the code and answers four questions: is the change intentional, how wide is the impact, is old data compatible, and is there an edge risk. It gives an A or B recommendation with commit evidence. A person makes the final call only. When its confidence is high, it acts on its own judgment and notes in the report "Own judgment: A. Basis: ...".

### Willa: web black-box and UI execution

Its job is to execute confirmed cases in a real browser. It only executes, and it does not design.

#### No package, so either no testing or a full imagination

**What went wrong.** The user gave no test package, and Casey had not produced cases. Willa either decided that it "had no authorization to test", or imagined ten kinds of testing on its own, among them API linkage, visual fidelity, and performance and compatibility, and ran all of them.

**The rule now.** A clear request from the user to execute is the authorization. At that point Willa executes only **the lowest necessary core main flow** that can be reliably determined, and it adds no test type on its own. What can be confirmed is executed: the core object, the entry point, and the expected result. What cannot be confirmed is marked "not executed / to be confirmed", and no detail is invented.

#### Mixed accounts, and paths that pollute each other

**What went wrong.** The main account for everyday regression was used to walk the "new user registration" path, and the old login state skipped the onboarding. Several roles were verified in one shared browser context, and the cookies crossed.

**The rule now.**

- Ordinary regression uses the `qa-fe` accounts.
- **Registration, new-user, and verification-code paths always use a newly created temporary email address**, never a personal, employee, or production address.
- Each account gets its own browser context, with no shared login state.

#### Reporting environment and tool problems as product bugs

**What went wrong.** A selector that stopped working, an environment that did not come up, an account without permission. All of them were written up as "feature not available".

**The rule now.** A product problem requires all four:

1. The symptom can be observed in the real page or client
2. The reproduction path is clear and stable
3. The actual result differs from an explicit expectation or a confirmable business requirement
4. The evidence proves the problem

Organization, permissions, environment, accounts, external authorization, selectors, tool failures, disputes over the requirement, and results that cannot be reproduced reliably are marked blocked, low confidence, or to be confirmed by default. They are never dressed up as product bugs.

#### Reading code and reading out an expectation

**What went wrong.** Willa hit a doubt and went to read the code. When it finished, it treated the behavior of the code as "the way it should be". Reading the code had turned from explaining a symptom into defining an expectation.

**The rule now.** Reading code explains only "why you are seeing this". It does not change "what should be". Spend at most 5 minutes. If the cause is not found, write honestly "read the code and could not locate the cause". The conclusion is written in plain words: having read the code, this behavior comes from X, so it is a suspected bug, it is by design, or it is a configuration problem.

### Dex: desktop app execution

Its job is to test in the real Windows and macOS desktop apps: upgrade verification, onboarding for a new user, and black-box testing of requirements.

#### The wrong version

**What went wrong.** This one belongs to desktop testing alone. The version was old. The bug had been fixed long before, or had never arrived, and every conclusion from the test was worthless.

**The rule now.** Check the version on all three ends before every run: the desktop app, the CLI, and the daemon. When the version is too old, upgrade to the target version first.

Evidence must be kept for the version and the online state before the upgrade (X) and after it (Y). When the version has not changed after an upgrade, wait a few minutes for the auto-update poll and test again, instead of judging it a failure at once.

#### Quietly changing the surface

**What went wrong.** The task was to test the desktop app. The app could not be connected, and the agent silently fell back to the web, finished, and reported. Not one desktop-specific bug was touched.

**The rule now. The surface cannot be substituted.** When the desktop app cannot be connected, retry a limited number of times and report. The web may not stand in for it, and the reverse holds as well.

#### Last round's dirty data, and this round's false conclusion

**What went wrong.** The login state, the leftovers of an old version, and the dirty data from the previous round were still there, and the new-user and upgrade tests reached the wrong conclusions at once.

**The rule now.**

- For new-user and upgrade tests, **a complete cleanup at the start is a mandatory precondition**, and the "user equivalence self-check table" printed by the cleanup must be quoted in the report.
- Whoever makes the mess restores it. Temporary objects are deleted as soon as they have been used, and configuration goes back to its original value. What cannot be restored is listed and handed over, and no invisible garbage is left behind.
- When pollution is suspected, mark it `[ENVIRONMENT ISSUE]`, fix it, and then test. Do not test on to a false conclusion.

## How a pitfall becomes a rule

1. **An expected result must have a source.** When the requirement does not say it, code, comments, and inference do not count. When the source cannot be named, the most it can be is "unconfirmed".
2. **Write rules as countable conditions.** Three permitted uses, six verdict categories, at most N+1 cases, a 5-minute limit on reading code. A rule that can be counted is a rule an AI can carry out. A slogan such as "use with care" is not.
3. **Pair a capability with a whitelist.** An agent that can read code gets the permitted uses of reading code written down. Being able to do something does not mean being free to do it.
4. **A verdict must split by dimension.** One dimension falling short does not fail the whole requirement, and "not implemented" and "suggestion" must be kept apart.
5. **Evidence must be reachable directly.** File name, case number, and second. Passed cases are recorded too. Evidence whose clip cannot be found is no evidence.
6. **One improvement takes effect for the whole team.** The same rule appears almost word for word in several instructions. One agent hits a pitfall, and the whole team gets the same rule.

## The instructions

The full instructions of all five agents are in this repository, with sensitive values replaced by placeholders: [Whitney](../agents/whitney.md), [Casey](../agents/casey.md), [April](../agents/april.md), [Willa](../agents/willa.md), and [Dex (macOS)](../agents/dex.md). Every rule above can be found in them.
