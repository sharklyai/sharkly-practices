# Sharkly Practices

How the Sharkly team works with AI agents, written down so that another team can do the same. This repository holds the practices we run every day, the numbers behind them, and the full instructions of nine agents and one Crew.

Sharkly is a collaboration platform for AI-coding teams, for many people and many agents. A task can be assigned to a colleague or to an AI agent, and the progress, the blockers, and the result are visible to the whole team on one board. We build Sharkly, and we run our own work in it. A requirement can cover the whole distance in a day.

> [!NOTE]
> The text is complete. The screenshots are not. A page that needs a screenshot carries a placeholder with its caption, and [SCREENSHOTS.md](SCREENSHOTS.md) lists every shot that is still to be taken.

## Start here

1. Read [Five principles for AI-native engineering](principles.md) first. Each principle comes with the failure that taught it.
2. Pick the article for the step of the loop you want to change. Each one follows a real task.
3. Copy the prompt of the agent for that step from [Agent instructions](agents/README.md), and change the parts that belong to our Space.

## The practices

| Step | Article | What it follows |
| --- | --- | --- |
| A discussion becomes a task | [From Slack thread to task](practices/slack-thread-to-task.md) | A thread in a channel, and the task the Task Assistant creates from it |
| Development | [How to build an AI agent that fixes bugs reliably](practices/sherlock-bug-fixing.md) | One bug fix by Sherlock, and the state machine behind it |
| Development at night | [Unattended development at night](practices/unattended-development.md) | One task that Orion takes from a screenshot to a testing package in 113 minutes |
| Testing | [What we learned writing test-agent instructions](practices/testing-agent-lessons.md) | The pitfalls that decide whether a test conclusion is right |
| Testing | [API testing on every release](practices/api-testing-per-release.md) | The analysis on a requirement, the cases for a version, and what to settle before you adopt the flow |
| Testing | [API testing: from zero to 99% coverage](practices/api-testing-coverage.md) | How 62 scenarios were built around 1,008 endpoints |
| After a release | [A documentation pipeline that follows releases](practices/docs-pipeline.md) | A plan that an agent writes every day, and the person who reviews it |
| What starts by itself | [Autopilots: what starts without being asked](autonomy.md) | The five Autopilots we run, and what writing them taught us |
| The whole team | [Building Sharkly with Sharkly](practices/building-sharkly-with-sharkly.md) | Five working paths, how Sharkly is configured for them, and what the team needed first |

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

Three snapshots, from the day each article was written:

- Sherlock completes 90% of its tasks. Its instructions once had seven human gates and now have two.
- 85% of the tasks Orion takes on at night reach the delivery channel.
- The API tests reach above 99% of the endpoints.

## Rules that run through all of them

The articles explain each rule with the failure that brought it in. These are the rules themselves:

1. **The status is the handoff.** From In QA on, nobody routes a task by hand. The agents read the state of the task, and the next one picks it up where it stopped. [Autopilots: what starts without being asked](autonomy.md#the-status-is-the-handoff)
2. **A result is a comment on the task.** A run that ends as `completed` without its comment is not finished. The conversation carries the handoff signals, and the comment holds the result. [Autopilots: what starts without being asked](autonomy.md#completion-is-a-comment-not-a-run-status)
3. **Only a person approves.** No agent can send `[SUBMIT FOR QA]`, and "ok" or "continue" in a chat message unlocks nothing. [Five principles](principles.md#5-shared-resources-and-open-permissions-decide-how-far-the-rest-goes)
4. **The requirement decides what is right.** The requirement text, the acceptance criteria, and the user's own words define the expected behavior. Code, comments, and commit messages do not. [What we learned writing test-agent instructions](practices/testing-agent-lessons.md#treating-comments-and-the-implementation-as-the-answer-key)
5. **If the test did not run, it does not count as passed.** [What we learned writing test-agent instructions](practices/testing-agent-lessons.md#saying-passed-when-the-test-never-ran)
6. **Read the code before asking a person.** When an API changes behavior, the agent reads the code, answers the four questions, and brings a recommendation. A person makes the final call. [What we learned writing test-agent instructions](practices/testing-agent-lessons.md#throwing-the-question-at-a-person)
7. **Evidence has to be reachable.** A reference to a recording carries the file name, the case ID, and the second. [What we learned writing test-agent instructions](practices/testing-agent-lessons.md#evidence-nobody-can-find-is-no-evidence)

## Use it on your team

A team that wants to try this does not need to roll everything out.

1. **Prepare three things.** Enough context for the agent, a repository with tests you can trust, and one shared Computer that stays on around the clock. [What the team needs in place first](practices/building-sharkly-with-sharkly.md#what-the-team-needs-in-place-first) has the longer list.
2. **Pick the most painful step.** Give that one step to an agent, whether it is triaging requirements or testing a release.
3. **Copy the prompt, then change what is ours.** Most agent pages end with a section on the parts to change: the names of the agents, the statuses, the branches, the accounts, and the IDs.
4. **Let the failures write the rules.** When an agent gets something wrong, the fix is a line in its instructions, and the same line goes into every agent that can make the same mistake. [How a pitfall becomes a rule](practices/testing-agent-lessons.md#how-a-pitfall-becomes-a-rule) shows the loop.

## Screenshots

The screenshots are the second batch. Of the images the articles call for, two workflow diagrams are final. The other 57 are placeholders, each with the caption it will carry.

They will all be captured from one build of Sharkly, in English, in a demo workspace, and a number in a screenshot has to agree with the number in the text. [SCREENSHOTS.md](SCREENSHOTS.md) has a caption, a list of what to show, and capture notes for each one.

## Community

- [Sharkly](https://sharkly.ai), and its [blog](https://sharkly.ai/blog) and [help center](https://help.sharkly.ai)
- [Slack community](https://join.slack.com/t/sharklycommunity/shared_invite/zt-46r3onj5y-ym2juhZJULQyFbyjwuCJig)
- [Discord](https://discord.gg/ymKZrSRj5f)
- [X](https://x.com/SharklyAI)

## Sources

One of the articles was first published on the Sharkly blog: [How to build an AI agent that fixes bugs reliably](https://sharkly.ai/blog/how-to-build-ai-agent-fixes-bugs-reliably-practice-in-sharkly/).

## License

The agent instructions under `agents/` are under the [MIT License](LICENSE). The articles, the diagrams, and the screenshots are under [Creative Commons Attribution 4.0](LICENSE-DOCS.md).
