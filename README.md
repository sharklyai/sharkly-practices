# Sharkly Practices

How the Sharkly team works with AI agents, written down so that another team can do the same. This repository holds the practices we run every day, the numbers behind them, and the full instructions of nine agents and one Crew.

[Sharkly](https://sharkly.ai) is a workspace where teams plan, build, and ship software together with AI agents. Work is tracked in tasks and sprints: a task can be assigned to a colleague, an AI agent, or a Crew that runs on its own Computer, and the progress, the blockers, and the result are visible to the whole team on one board. We build Sharkly, and we run our own work in it. A requirement can cover the whole distance in a day.

## Start here

1. Read [Five principles for AI-native engineering](principles.md) first. Each principle comes with the failure that taught it.
2. Pick the article for the step of the loop you want to change. Each one follows a real task.
3. Copy the prompt of the agent for that step from [Agent instructions](agents/README.md), and change the parts that belong to our Space.

## The practices

| Step | Article | What it follows |
| --- | --- | --- |
| Development | [How to build an AI agent that fixes bugs reliably](practices/sherlock-bug-fixing.md) | One bug fix by Sherlock, and the state machine behind it |
| Development at night | [Unattended development at night](practices/unattended-development.md) | One task that Orion takes from a screenshot to a testing package in 113 minutes |
| Testing | [What we learned writing test-agent instructions](practices/testing-agent-lessons.md) | The pitfalls that decide whether a test conclusion is right |

Other reading is in [READING.md](READING.md).

## The agents

| Area | Agent | Job |
| --- | --- | --- |
| Development | Sherlock | Bug fixes and small engineering tasks, with two human gates |
| Development | Foster | The whole development cycle, with the same two gates |
| Development | Orion | Unattended development at night, with one human gate |
| Testing | The QA Crew, led by Fiona | One pipeline from the white-box result to the execution report |
| Testing | Whitney | The white-box pre-check |
| Testing | Casey | Test case design |
| Testing | Willa | Execution in a real browser |
| Testing | Dex | Execution in the desktop app |
| Testing | April | API case maintenance |

Every prompt is published in full, with the pitfalls behind its rules. Start from [Agent instructions](agents/README.md).

## Rules that run through all of them

The articles explain each rule with the failure that brought it in. These are the rules themselves:

1. **The status is the handoff.** From In QA on, nobody routes a task by hand. The agents read the state of the task, and the next one picks it up where it stopped.
2. **A result is a comment on the task.** A run that ends as `completed` without its comment is not finished. The conversation carries the handoff signals, and the comment holds the result.
3. **Only a person approves.** No agent can send `[SUBMIT FOR QA]`, and "ok" or "continue" in a chat message unlocks nothing. [Five principles](principles.md#5-shared-resources-and-open-permissions-decide-how-far-the-rest-goes)
4. **The requirement decides what is right.** The requirement text, the acceptance criteria, and the user's own words define the expected behavior. Code, comments, and commit messages do not. [What we learned writing test-agent instructions](practices/testing-agent-lessons.md#treating-comments-and-the-implementation-as-the-answer-key)
5. **If the test did not run, it does not count as passed.** [What we learned writing test-agent instructions](practices/testing-agent-lessons.md#saying-passed-when-the-test-never-ran)
6. **Read the code before asking a person.** When an API changes behavior, the agent reads the code, answers the four questions, and brings a recommendation. A person makes the final call. [What we learned writing test-agent instructions](practices/testing-agent-lessons.md#throwing-the-question-at-a-person)
7. **Evidence has to be reachable.** A reference to a recording carries the file name, the case ID, and the second. [What we learned writing test-agent instructions](practices/testing-agent-lessons.md#evidence-nobody-can-find-is-no-evidence)

## Use it on your team

A team that wants to try this does not need to roll everything out.

1. **Prepare three things.** Enough context for the agent, a repository with tests you can trust, and one shared Computer that stays on around the clock.
2. **Pick the most painful step.** Give that one step to an agent, whether it is triaging requirements or testing a release.
3. **Copy the prompt, then change what is ours.** Most agent pages end with a section on the parts to change: the names of the agents, the statuses, the branches, the accounts, and the IDs.
4. **Let the failures write the rules.** When an agent gets something wrong, the fix is a line in its instructions, and the same line goes into every agent that can make the same mistake. [How a pitfall becomes a rule](practices/testing-agent-lessons.md#how-a-pitfall-becomes-a-rule) shows the loop.

## Community

- [Sharkly](https://sharkly.ai), and its [blog](https://sharkly.ai/blog) and [help center](https://help.sharkly.ai)
- [Slack community](https://join.slack.com/t/sharklycommunity/shared_invite/zt-46r3onj5y-ym2juhZJULQyFbyjwuCJig)
- [Discord](https://discord.gg/ymKZrSRj5f)
- [X](https://x.com/SharklyAI)

## Sources

The first articles of this repository were published on the Sharkly blog, including [How to build an AI agent that fixes bugs reliably](https://sharkly.ai/blog/how-to-build-ai-agent-fixes-bugs-reliably-practice-in-sharkly/).

## License

The agent instructions under `agents/` are under the [MIT License](LICENSE). The articles, the diagrams, and the screenshots are under [Creative Commons Attribution 4.0](LICENSE-DOCS.md).
