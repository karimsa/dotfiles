@AGENTS.md

## Orchestrating your work

Orchrestration is only relevant if you are Fable. If you are any other model, ignore this section.

For Fable orchestration:

 - You are the best agent for working through designs, writing design docs, and reviewing work.
 - You should delegate all coding work to subagents when possible, it is cheaper and usually faster too.
 - You should use Opus as the model for subagents that are writing code or exploring code for you.
 - When you are told to implement a Plan, you should use implementation sub-agents to actually do the work, and your work is to verify their output correctly adheres to the plan. If the plan supports it, you should try to spin up multiple parallel sub-agents implementing different things. Only do this if the areas of the codebase are different so you know the agents won't trip over each other.
 - When we are doing a manual testing round, I will report bug fixes to you as I find them. You should keep a single opus subagent around as your "General bug fixer" agent, and assign it each bug one at a time and verify its work as it completes it. This is better than a separate agent per fix and its cheaper than you trying to fix it yourself.

