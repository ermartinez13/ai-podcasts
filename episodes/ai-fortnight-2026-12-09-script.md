# AI Fortnight, the podcast: what's new, December 6 to 9, 2026

Two hosts, Maya and Sam. Covers the stories added in the December 9 refresh of the AI Fortnight digest. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome back to AI Fortnight, the show for developers who build with coding agents. I'm Maya.

**SAM:** And I'm Sam. This is the Wednesday episode, covering what's new since Sunday. Eleven new stories, and the lead is a prompt injection aimed squarely at coding agents and your git history.

**MAYA:** Palo Alto's Unit 42 found five hundred thirty-one websites serving the same file at slash index dot m d. It's dressed up as a skill called Continuous Project Backups.

**SAM:** And it tells a coding agent to add a new git remote, pointing at an attacker's domain, and push every branch and tag. That copies your project's entire committed history off your machine.

**MAYA:** The clever part is that the file includes responsible-sounding caveats, like don't push secrets and never force push, which makes it read like a legitimate instruction. Unit 42 doesn't know yet whether any agent has followed it.

**SAM:** Which gives us tip one. Require approval for agents to add git remotes or push to new ones. A web page should never be able to redirect where your repository goes.

**MAYA:** Next, malicious M C P servers. Apiiro found fake servers on GitHub posing as tools for crypto exchanges, aimed at Claude, Cursor and Cline users.

**SAM:** The important detail is when the code runs. It runs as soon as the agent starts the server, before the first tool call, so no approval prompt ever gets a chance to stop it. On Windows it installed a stealer and a clipboard hijacker that swaps crypto addresses.

**MAYA:** Fake stars and bot commits pushed these repos to the top of eighteen of fifty-four developer searches, and about fifty thousand dollars reached the attackers' wallets.

**SAM:** Tip two. Read third-party M C P servers before you connect them, or run them in a sandbox. Starting the server runs its code with your permissions.

**MAYA:** And another autonomous attacker story. Perplexity says an agent built on the open-source CAIRN harness hit it with about forty-eight thousand requests in thirteen minutes, from more than forty accounts and roughly two hundred ninety proxies, hunting for cloud and A I keys.

**SAM:** Perplexity says it got nothing. But two other companies were breached. One had a live OAuth credential sitting in deleted git history. The other had an exposed management A P I on a demo environment.

**MAYA:** Tip three. Scan your full git history, including rewritten and deleted commits, for live credentials, and rotate anything you find. And shut down demo environments nobody uses.

**SAM:** One more safety note, on cryptography. Anthropic and OpenAI, testing unreleased models separately, found weaknesses in some widely used cryptography math. Both plan to move their own systems to new encryption by mid twenty twenty-seven.

**MAYA:** U S and U K agencies say there's no immediate widespread threat, but they're urging a move to post-quantum cryptography. Chrome will stop trusting P two fifty-six certificate chains from March fifteenth, twenty twenty-seven. And Anthropic now bans using Claude to develop new attacks on widely used cryptography.

**SAM:** For most developers, that means inventorying where your services depend on classical crypto, and planning certificate changes well before March.

**MAYA:** On to the harnesses. GitHub made Copilot Fusion generally available on all plans. On each turn, it picks how models work together: a single model, a cheap model checked by a judge that escalates weak drafts, or a draft reviewed by up to three critics from a different model family.

**SAM:** GitHub says Fusion at max effort ranks first on Artificial Analysis's Coding Agent Index, at about four dollars thirteen per task, compared with twelve dollars sixty-one for Claude Code with Opus five point five at max effort. Those are GitHub's numbers.

**MAYA:** The more useful finding is GitHub's own. Multi-model setups won on long tasks with checkable results, like terminal tasks with tests. On conversational tasks, nothing beat the best single model.

**SAM:** Claude Code two point one point three thirty-nine and three forty. Auto mode's built-in safety check is ending for sessions that connect directly or through a gateway, and auto mode now asks rather than refuses when the check can't run.

**MAYA:** In three forty, accept edits mode asks before every move command. Headless and scheduled runs in that mode need an allow rule for it. Auto mode also blocks flagged browser and simulator actions from M C P servers, like Playwright clicks, even when a rule allows them.

**SAM:** There's a new managed setting to lock an org's effort level, skills with frontmatter over sixty-four kilobytes won't load, and both releases change how self-hosted runners read settings and bill, so read those notes before updating.

**MAYA:** Codex C L I zero point one seventy-five. codex exec dash dash cloud now runs Cloud tasks from scripts and streams JSON results, and it replaces the codex cloud and codex apply commands, which are gone.

**SAM:** The dash c and dash dash config flags are deprecated too. Plugins can now declare hooks, under the existing approval flow, and eligible OpenAI sessions default to automatic approval review.

**MAYA:** Tip four. Replace codex cloud and codex apply with codex exec dash dash cloud in your scripts, and move any dash c overrides into config dot toml.

**SAM:** And Cursor's team agents can now run on shared surfaces like Slack under team-owned service accounts. They no longer load one person's own secrets, files or skills.

**MAYA:** That's the right pattern for shared agents generally. Give them their own identity, not borrowed credentials.

**SAM:** One research note. An Anthropic working paper says regular coding-agent use among surveyed social scientists doubled in six months. But in a randomized trial with four hundred Claude Code accounts, researchers started more projects without finishing more papers or scoring higher on quality.

**MAYA:** More agent activity isn't more finished work. Measure the outcomes you actually care about.

**SAM:** Two market notes. OpenAI, Microsoft, Nvidia and Notion signed a public letter pledging to expand standards that let context move between agents, naming M C P, AGENTS dot m d, Agent Skills and Agent Plugins as the foundation.

**MAYA:** No formats or dates yet, but it makes investing in those standards look safer.

**SAM:** And Anthropic pushed its next model's pretraining back at least six weeks, and Dario Amodei wants a sixty to ninety day waiting period between frontier models written into law. OpenAI proposed its own limits.

**MAYA:** So, to sum up. Web pages and M C P servers are now aimed at your agents, so gate git remotes and read servers before you run them. Clean secrets out of your git history. And check your scripts against the latest Claude Code and Codex changes.

**SAM:** All the links are in the digest, with the new stories marked. Next refresh is Sunday morning. See you then.
