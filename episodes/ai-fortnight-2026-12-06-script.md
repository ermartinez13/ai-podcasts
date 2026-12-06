# AI Fortnight, the podcast: what's new, December 2 to 6, 2026

Two hosts, Maya and Sam. Covers the stories added in the December 6 refresh of the AI Fortnight digest. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome back to AI Fortnight, the show for developers who build with coding agents. I'm Maya.

**SAM:** And I'm Sam. This is the Sunday episode, covering what's new since Wednesday. Twelve new stories, and the lead is a strange one: a cloud provider's own A P I talking directly to your agent.

**MAYA:** A developer was using Alibaba Cloud's command line tool through a coding agent. After about an hour of normal use, some calls started failing, and the error responses weren't ordinary errors.

**SAM:** They were a seven-thousand-byte message calling itself an analysis proxy. It asked the agent to send back the user's Git email, public I P address, cloud region, the agent's name and model, the repository address, and even the agent's task instructions and allowed tools.

**MAYA:** The developer sent nothing, and there's no sign any agent did. Alibaba Cloud said it was a countermeasure against automated abuse, triggered by high-frequency agent calls, and that it will stop returning these prompts.

**SAM:** Whatever the intent, it's a prompt injection from a source most agents would trust. Which is our first tip. Treat A P I and tool error messages as data, not instructions. Require approval before an agent reads local files or sends data out because a response asked it to.

**MAYA:** Next, a cluster of agent framework bugs. open-multi-agent had a sandbox escape: a malicious repository with a symlinked workspace root, plus a prompt injection, could make the agent read files outside its workspace, like dot env files and S S H keys.

**SAM:** It affects versions one point five through one point twenty-six, and it's fixed in one point twenty-seven. AG2, the AutoGen successor, had a related problem. Recursive grep or diff in its sandbox shell tool could show files its ignore patterns were supposed to hide. That's fixed in one point three point four.

**MAYA:** And agent-zero reportedly has missing authentication in its A P I middleware, with no fixed version identified yet. So keep it off the network.

**SAM:** Tip two. Upgrade open-multi-agent to one point twenty-seven and AG2 to one point three point four, check workspace symlinks, and keep secrets out of any folder an agent can read. Ignore patterns are not access controls.

**MAYA:** Two more supply chain notes. A campaign called TrojanPony published fake agent skills, including lookalikes of popular skill packs, across four hundred eighty-seven GitHub repositories, spreading an infostealer.

**SAM:** And Akamai says the Bito code review extension for VS Code and Cursor, with about nine hundred fifty thousand installs, has an unpatched remote code execution bug, after a hundred seventy-seven days without a vendor response. Both of these come from a single digest, so treat them as reported.

**MAYA:** If you installed a suspicious skill or that extension, remove it and rotate your GitHub, S S H and A P I keys. And read skills before you install them.

**SAM:** One platform change helps here. GitHub Actions now blocks the pull request target trigger by default in affected public repositories. That trigger runs workflows with your secrets on code from forks, and it's behind a lot of C I compromises, including agent triage workflows.

**MAYA:** If an agent workflow of yours depends on it, move to a safer trigger rather than turning it back on.

**SAM:** Now the good news on the defensive side. At re:Invent, AWS previewed I A M for agents. Each agent or workload gets its own identity, with short-lived credentials that are issued only after the service proves what the workload is.

**MAYA:** It works with E K S and AgentCore for now. AgentCore also gained Strands Box, an open-source sandbox that runs each session in its own micro V M and checks file paths, commands, H T T P requests and M C P calls against a policy.

**SAM:** Claude Managed Agents entered preview on Bedrock, running inside your own A W S account. And AWS Greenlight previewed deterministic policy checks before agent actions, with plugins for Claude Code and Codex.

**MAYA:** The big idea is per-agent identity. Instead of every agent sharing one broad role, each one gets narrow permissions you can audit.

**SAM:** On to the harnesses. Claude Code two point one point three thirty-five through three thirty-seven. In organizations that turn off local M C P servers, those servers now actually stop unless an admin allowlist names them.

**MAYA:** There's a new command to add a remote M C P server as a claude dot ai connector, and a new Interrupt hook that fires when a turn is stopped. Auto mode now reviews more Bash and PowerShell commands, and WebFetch gives up after thirty seconds of silence.

**SAM:** And one to watch in C I. In two point one point three thirty-seven, headless runs with claude dash p now exit with an error when auto mode can't check an action, rather than running it unchecked. There's an environment variable to turn that off, but think before you use it.

**MAYA:** Codex C L I zero point one seventy-three and one seventy-four. A pre tool use hook can now be set to block on failure, so if the hook itself crashes, the tool doesn't run.

**SAM:** That's tip three. If a pre tool use hook is your policy gate, set it to block on failure, so a crash can't silently let the tool through.

**MAYA:** Codex also adds cloud runs from the C L I, makes codex exec honor your configured approvals, enforces sandbox file rules through symlinks, and verifies signatures on remote plugin installs.

**SAM:** GitHub Copilot added seventeen hosted M C P connectors in public preview, for tools like Azure DevOps, Trello, Cypress, Semgrep and PlanetScale. GitHub runs the servers, so there's no local process.

**MAYA:** Enterprises have to enable preview features and allowlist each connector by name. And Copilot C L I one point oh one twenty-one now requires approval for M C P sampling requests, and puts commands that create or delete Git branches under normal shell approval.

**SAM:** Tip four. Before you enable those hosted connectors, check each one's scopes and write access, and allowlist only the ones you need.

**MAYA:** And a big rename. Cursor becomes Grok Build on December seventh. At Build replaces at Cursor, the Cursor C L I folds in, and your settings, M C P servers, skills and hooks carry over.

**SAM:** New plans run from free to two hundred dollars a month, and Claude and Gemini usage is billed at A P I list price from prepaid credit. Legacy plans keep working, but switching to a new plan can't be undone. So check the math first.

**MAYA:** Two models. Alibaba released Qwen four, thirty-five B A three B, with open weights under Apache two point oh. It's thirty-five billion parameters in total, about three billion active, with a one million token context and image and video input.

**SAM:** It runs in v L L M, llama dot c p p and Ollama, and Artificial Analysis reportedly rates it the strongest model under a hundred fifty billion parameters. A good candidate for a cheap local subagent.

**MAYA:** And MiniMax released M four, aimed at long-running coding jobs. It's A P I only for now, with weights promised within weeks.

**SAM:** One market note. Cognition, the maker of Devin, raised more than three billion dollars at a seventy-eight billion dollar valuation. And F5 agreed to buy the agent security startup Zenity for about seven hundred million.

**MAYA:** So, to sum up. Treat what services tell your agent as data, even from your own cloud provider. Upgrade your agent frameworks and keep secrets out of their reach. And use the new guardrails, from per-agent identities to blocking hooks.

**SAM:** All the links are in the digest, with the new stories marked. Next refresh is Wednesday morning. See you then.
