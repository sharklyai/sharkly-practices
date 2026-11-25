# Agent instructions

These are the instructions of the agents we run every day on our own team. Each page holds one agent's prompt in full, a short account of what it does, and a section on what to change before you use it.

The prompts are a snapshot. They change whenever an agent teaches us a new rule, and [how a pitfall becomes a rule](../practices/testing-agent-lessons.md#how-a-pitfall-becomes-a-rule) shows the way they change.

## Development

| Agent | What it does | Page |
| --- | --- | --- |
| Sherlock | Fixes bugs whose requirements are clear, and takes on small engineering tasks. Two human gates: `[Start Development]` and `[SUBMIT FOR QA]`. | [Sherlock: bug fixing and small engineering tasks](sherlock.md) |
| Foster | Carries a task through the whole development cycle, from a diagnosis driven by evidence to the submission for QA. The same two gates. | [Foster: full-cycle development with evidence-driven diagnosis](foster.md) |
| Orion | Takes a task from its first diagnosis to the submission for QA with nobody watching. One human gate, `[SUBMIT FOR QA]`. | [Orion: unattended autonomous development](orion.md) |

## Testing

| Agent | What it does | Page |
| --- | --- | --- |
| The QA Crew | Strings the testing agents into one pipeline, and says who hands work to whom. | [QA Crew: test pipeline orchestration](qa-crew.md) |
| Fiona | The crew lead. Checks the state of a task, summons the members, picks an executor, dispatches, and retries. | [Fiona: QA Crew lead](fiona.md) |
| Whitney | The white-box pre-check on a task that moves to Ready for QA: is the code merged, what is the blast radius, where are the risks. | [Whitney: white-box pre-check](whitney.md) |
| Casey | Designs a lean set of test cases from the requirement, and recommends who runs them. | [Casey: test case design](casey.md) |
| Willa | Runs the cases in a real browser, and returns screenshots, recordings, and an HTML report. | [Willa: web black-box and UI execution](willa.md) |
| Dex | Runs the cases in the macOS desktop app, and verifies upgrades and the onboarding of a new user. | [Dex (macOS): desktop app execution](dex.md) |
| April | Keeps the API cases in step with the code: on a task, on a version, and on an existing feature. | [April: API case maintenance](april.md) |
| Reed | QA operations: version refresh batches, `staging_tag` registration, bug filing, load reports. | Not published yet |
| Iris | Runs the cases in the iOS simulator. | Not published yet |

April stands outside the Crew, and Reed sits beside the relay rather than on it. [The Crew page](qa-crew.md) explains the division of work.

The agents of other pipelines, such as the planning and writing agents of the [documentation pipeline](../practices/docs-pipeline.md), are not published yet either.

## Skills

A prompt sometimes loads a Skill: a separate set of instructions for one job, such as diagnosing a bug or assembling a testing package. The Skills themselves are not published yet. The page of an agent lists the ones its prompt loads.

## Before you use one

- **Start with what the team needs first.** [What the team needs in place first](../practices/building-sharkly-with-sharkly.md#what-the-team-needs-in-place-first) lists it: one repository for the frontend and the backend, tests that can be repeated, and acceptance criteria for every feature.
- **Change what is ours.** The names of the agents, the statuses, the branches, the accounts, and the IDs belong to our Space. Values in angle brackets are placeholders.
- **Keep the parts that keep an agent honest.** An agent never sends `[SUBMIT FOR QA]`. A testing agent changes no status, with one exception written into Whitney's instructions. A result counts only when it is a comment on the task.
