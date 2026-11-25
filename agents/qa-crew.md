# QA Crew: test pipeline orchestration

> This is a Crew we run every day on our own product. Its instructions are published in full so you can adapt them. They are a snapshot, and they change whenever the Crew teaches us a new rule.

## What it does

The QA Crew strings the testing agents into one pipeline: check for the white-box result, check for cases, pick a clone and dispatch, watch and retry. Only task comments count as results.

The Crew itself has a few hundred words of instructions (below). The members do the work, and the hard part lives in the crew lead. So this set of pages is split three ways: one page per member, one for the lead, and this one for the Crew. This page explains who is in the Crew and in what order they hand off. The lead's page holds its full dispatch rules.

**Who is in the Crew, and who is not**

| Step | Member | Owns | Instructions |
| --- | --- | --- | --- |
| Crew lead | Fiona | State check, summoning the upstream members, picking a clone, dispatch, watch and retry, batch sweep | [Fiona](fiona.md) |
| White-box | Whitney | Submit-for-QA pre-check: is the code merged, blast radius, environment sensitivity, technical risk | [Whitney](whitney.md) |
| Cases | Casey | Understanding the requirement, scoping, data preparation, lean case design | [Casey](casey.md) |
| Web execution | Willa, with one clone per Computer | Runs the cases in a real browser and returns screenshots, recordings, and an HTML report | [Willa](willa.md) |
| Desktop execution | Dex, with one clone per platform | Install, upgrade, new-user, and requirement black-box tests in the desktop app | [Dex (macOS)](dex.md) |
| iOS execution | Iris | Mobile execution in the iOS simulator | Not published yet |
| QA operations | Reed | Version refresh batches, `staging_tag` registration, bug filing, load reports. Not on the relay chain | Not published yet |
| API, outside the Crew | April | Maintains API assets and scenario cases and runs the version regression. A standalone Agent, orchestrated by Reed or triggered by hand | [April](april.md) |

> Two easy mistakes to make here. **April is not a Crew member**, and the relay never summons April. **Reed is a member**, but only handles QA operations and takes no part in the "white-box check → dispatch" relay.

**The pipeline**

1. **Trigger.** When a task moves to In QA, the Autopilot "In QA → QA Crew execution" assigns it to the Crew and opens a conversation. Assigning a task to the Crew by hand goes through the same entrance, and an iOS task qualifies in any status. From there the lead relays from the task's current state: the step where the task stopped is where it resumes.
2. **Check for the white-box result.** Look for Whitney's pre-check in the task comments, marked 🚦, ✅ Testable, or White-box pre-check. If it is missing, summon Whitney in the conversation. The lead ends its turn and comes back once the result lands.
3. **Check for cases.** If the requester supplied a test package or confirmed cases, use them as they are. Otherwise look for a `## Test case design` comment. If it is missing, summon Casey.
4. **Pick a clone.** Filter by role and platform, then by whether the Computer is online and usable, then by Computer stability, then by load and performance. iOS always goes to Iris. Purely visual or copy-only changes, and anything without a desktop-specific path, go to Willa. Install and upgrade, the daemon, local files, and system permissions go to Dex.
5. **Dispatch.** Mention the clone in the conversation with a real mention, and state the task ID and name, the case range, the environment and version, the data preparation, and the expected delivery: step screenshots, one recording segment per case, and an HTML report.
6. **Watch and retry.** After dispatch, watch for fast failures only, inside 10 minutes. A Computer that is offline or a model that is unavailable means a switch to the next candidate. Queuing is normal, and a queued run has accepted the job. A failed run is retried with the same executor, at most twice. The third failure is escalated to a person.
7. **Wrap-up.** The pipeline ends when the execution report lands as a task comment. Task status, `staging_tag`, and bug tickets belong to Reed or to people, and the Crew treats them as read-only.

## Instructions

````markdown
### Crew description

The crew lead, Fiona, takes over all Crew execution: a serial relay for a single task (check for the white-box result → check for cases → pick a clone and dispatch → watch and retry) and batch watch with resume-from-checkpoint, with a heartbeat every 30 minutes as a safety net. Operational work (version refresh, bug filing) belongs to Reed.

### Crew instructions

Once a task is assigned to this Crew, the crew lead, Fiona, takes it over automatically. Being woken by an assignment first runs a duplicate check: if a batch watch is already running, exit at once and let the two runs merge. Execution flow: check for the white-box result (if missing, summon Whitney) → check for cases (if missing, summon Casey) → pick a clone of Willa, Dex, or Iris by the clone selection rules and dispatch it (mobile and iOS work goes to Iris) → watch and retry. Results are always published as task comments.

An iOS mobile task is taken over as soon as it is assigned to the Crew, whatever its current status. The order is fixed: first confirm the white-box pre-check of the iOS branch (`origin/feature/mobile-client`), then write the cases, and finally dispatch Iris. iOS tasks do not require a staging tag for now. Dispatch by the build or commit of `origin/feature/mobile-client`.
````

That is the whole Crew instruction. It does not repeat the members' duties or the lead's decision rules. Those live on the member pages and on the lead's page, so a change in one place never conflicts with this one.

## Lessons from running it

### Pitfall 1: Dispatching with an hour-old baseline

**What went wrong.** For SHK-14382, the task description had changed the upgrade baseline to "the latest production version that was released at least 7 days ago and still has a package on the download source". When the lead dispatched, it still wrote the old wording, "the previous version on the update source", so three Computers ran adjacent patch versions (0.4.451 → 0.4.452). That is a completely different path from the cross-version, full-package path that needed verifying. The mistake surfaced only after three reports had run. All three were voided and dispatched again.

**The rule now.** Before dispatching, re-read the task body and the latest comments. Never write the criteria from the memory of the previous turn. If the criteria have changed, mark the old conclusion as void in a comment, state in the dispatch where each value comes from (a script run, a person's instruction, or a default), and require the executor to write the actual baseline and the span type into the report.

### Pitfall 2: The run says `completed`, but it was a connection failure

**What went wrong.** The execution run for SHK-14383 had the status `completed`, yet its output held a single line, `ECONNREFUSED: Unable to connect`. There were no case verdicts, no report comment, and no screenshots. Reading only the run status would have counted it as "tested".

**The rule now.** Completion is recognized only by a result comment. The pre-check, the cases, and the execution report must land in the task comments. A run marked `completed` without the matching comment is not finished, so treat it as "needs retry". The same goes for deciding whether to switch Computers: if another run is still going on the same instance, the Computer is online, so retry with the original clone instead of changing environment over a single connection failure.

### Pitfall 3: A wrong check in the script made three Computers report a false FAIL

**What went wrong.** On the same SHK-14382, the e2e smoke test on all three Computers judged the upgrade a FAIL. The cause was the script's `asarStat()` hitting the 10 KB bootstrap shell `app.asar` instead of the 4.4 MB application package. Verification from three sources (the in-app version, the About page, and the daemon) showed that the upgrade had in fact succeeded. A tool defect nearly went out as a product P0.

**The rule now.** Before trusting a FAIL from a tool, prove the tool: which file and which field did the check read, and can that explain what you saw? Then confirm with an independent evidence chain, such as the version from three sources and a real launch. A script defect is logged as a script fix and never goes into a bug ticket. The reverse holds as well: a real problem is not excused just because the script passed.

### Pitfall 4: Duplicate deliveries and conversation echoes treated as new instructions

**What went wrong.** The same pre-check message was delivered twice, and the cases-ready reply came through twice as well. The lead re-ran its state check and re-summoned on each one, so a single task walked the same segment of the pipeline several times.

**The rule now.** On every wake-up, check the state first. Do not redo an artifact that is already in the comments. Do not re-send a dispatch that has no failure or refusal reply. Skip a summon of the same kind issued within 30 minutes that has no output yet. Echoes and duplicate deliveries are not new instructions: after the state check, reply "No state change" and end the turn. Idempotence does not come from memory. It comes from reading the task comments fresh every time.

### Pitfall 5: A machine password was pasted into the conversation

**What went wrong.** A Linux desktop task had no way to reach the test machine, and the requester pasted the machine's password straight into the conversation. The Crew did not need the password, and it should never have stayed in the persistent conversation record. The machine was not registered with Sharkly at all. What was missing was the Computer registration, a logged-in Runtime, and the account name to execute under.

**The rule now.** Never ask for a credential, never repeat one, and never write one into any comment, report, or attachment. If one arrives, say plainly: "This will not be used. Please change it." What is actually needed is whether the machine is registered as a Computer, whether the Runtime on it is logged in and online, and the account name of the test account. The password is provisioned on the environment side. If the Computer is missing, mark the task as blocked by the environment and say so. Never keep asking for a password in the conversation because a credential is unavailable.

### Pitfall 6: A two-hour session lost everything to one stream interruption

**What went wrong.** The execution run for SHK-14344 ran for about 110 minutes and ended with `Codex stream ended before terminal completion`. There was no report and no progress screenshot. The whole round vanished with the session, and the only option was to start again from C-001.

**The rule now.** For long tasks, require the executor to split the work by case, save evidence locally after each case, and report progress in one line. On retry, state clearly: "Finished screenshots and recordings do not need to be redone. Continue from C-xxx." Record infrastructure failures (a stream interruption, a refused connection, a concurrency timeout) separately from product verdicts. The former goes to retry, and the product verdicts go to the report.
