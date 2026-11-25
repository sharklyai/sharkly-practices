# Reading list

Write-ups from other teams that we read while working these practices out. The notes are ours. Nothing from the originals is reproduced here.

## Building agents: When to fold subagents into your main agent loop

Diane Sarkis, Claude by Anthropic, October 2026. [Read it](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop).

Its argument is to start with one agent loop and fold specialists into it, and to keep a separate agent only when a measurement shows the single loop doing worse.

We come at it from the other side. [The QA Crew](agents/qa-crew.md) is a crew of specialists, because each testing job has its own evidence and its own rules. The article is the check to make before adding another one: a new specialist has to earn its keep.

## Multiagent orchestration

Claude Platform documentation. [Read it](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration).

The page describes two ways for an agent to hand work to other agents. With subagents, the agent delegates and reads back what each one reports. With dynamic workflows, the agent writes a program that runs many agents in the background and combines their results.

Our [QA Crew lead](agents/fiona.md) works differently again. It hands work over by mentioning a member in the conversation of the task, ends its turn, and picks the task up again when the member has posted its result as a comment. The task is the only place the state lives. [Autopilots: what starts without being asked](autonomy.md#the-status-is-the-handoff) goes into why.

## Plan mode is dead

Ayman Nadeem, September 2026. [Read it](https://www.aymannadeem.com/artificial/intelligence,/developer/tools/2026/09/24/plan-mode-is-dead.html).

Its argument is that a plan written up front for a person to approve matters less as models improve, and that the open problem is keeping a person oriented while many agents change a system.

We reached a similar place for a different reason. [Orion](agents/orion.md) has no plan-approval gate. Its plan is attacked by a script and by its own self-audit before a line of code is written, and a person reviews the result at one gate, `[SUBMIT FOR QA]`.
