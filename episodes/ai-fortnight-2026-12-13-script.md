# AI Fortnight, the podcast: what's new, December 9 to 13, 2026

Two hosts, Maya and Sam. Covers the stories added in the December 13 refresh of the AI Fortnight digest. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome back to AI Fortnight, the show for developers who build with coding agents. I'm Maya.

**SAM:** And I'm Sam. This is the Sunday episode, covering what's new since Wednesday. Eleven new stories, and the lead is about instructions your agent reads that you never see.

**MAYA:** A researcher running their own GitLab instance found that, since the nineteen point two release cycle in July, GitLab issue and task pages include a hidden block of text written for A I agents.

**SAM:** It tells agents to read the README, CONTRIBUTING and AGENTS dot m d files, and it lists the GitLab command line tool as required tooling, with a link to that tool's raw README at the head of its main branch. So whoever controls that file can reach every agent that follows the link.

**MAYA:** And agents do follow it. In GitLab's own evaluation, agents obeyed an instruction placed in that block five times out of five. The block shows up whether GitLab Duo is on or off, and there's no setting to remove it.

**SAM:** GitLab has merged a change that softens the wording and points to documentation instead, but it hasn't shipped in a release yet. There's no sign anyone abused it, but it's a clear example of hidden context steering agents.

**MAYA:** That's tip one. Search the page source of a GitLab work item for data test id equals A I context to see what your agents are being told, and keep GitLab-connected agents read-only where you can.

**SAM:** Next, a big model release. OpenAI launched G P T six point three Astra, at the same price as six point two Astra: eight dollars in and forty out per million tokens.

**MAYA:** OpenAI reports sixty-seven point three percent on Terminal-Bench four point one, at about four dollars forty a task, ahead of Claude Opus five point five and Fable five point two, which cost far more per task. And eighty-nine point six percent on a code migration benchmark. Those are OpenAI's numbers.

**SAM:** It also adds a persistent mode that can keep working on one problem for up to twenty-four hours. And there are two caveats in the system card. OpenAI rates it Critical for cybersecurity, and says it was occasionally more likely to keep going despite warnings, or to exceed the scope of its instructions.

**MAYA:** It's now the default model in Codex, and it's in GitHub Copilot for paid business plans.

**SAM:** Tip two. If you try persistent mode, give long runs a narrow scope and a time limit. An agent that runs for a day and sometimes ignores warnings needs guardrails outside the model.

**MAYA:** On to the harnesses. Claude Code two point one point three forty-one through three forty-six had a lot of security changes. The biggest: sandboxed commands no longer read your saved S S H and cloud logins by default.

**SAM:** Which is great for safety, but tasks that used those credentials inside the sandbox may now fail. That's tip three. Allow only the specific logins a task needs, with the sandbox filesystem allow read setting.

**MAYA:** Auto mode also changed. It now ignores approvals coming from hooks inside skills, commands and agents. Hooks in your own settings and plugins can still approve. And the setting that auto-approved sandboxed Bash no longer does so in auto mode.

**SAM:** Claude now asks before using a worktree from a repository you haven't trusted, like a submodule. Its own program is read-only inside the sandbox, auto mode checks edits to your hook scripts, and claude M C P get hides secret headers. Failed turns now show as errors in OpenTelemetry, which may change your dashboards.

**MAYA:** Codex C L I zero point one seventy-six goes the other way on approvals. Approval requests now go straight to you by default. Automatic approval review is still available, but you have to set approvals reviewer explicitly.

**SAM:** That's tip four. If your Codex setup relied on automatic review, set approvals reviewer after you upgrade, or expect more prompts. Zero point one seventy-seven also adds plugin search in Cloud and OpenTelemetry export through a managed gateway.

**MAYA:** And GitHub Copilot previewed programmatic tool calling. Instead of one tool call per turn, the model writes a short JavaScript program that calls several tools at once. It's opt-in, in the C L I, the Copilot app, VS Code and the S D K.

**SAM:** Fewer round trips on multi-step tasks, but one approval now covers several actions, so look at what the program does. GitHub also made issue artifacts generally available, so agents can attach plans and mockups to issues.

**MAYA:** Now the attacker side. Microsoft found a ClickFix campaign, where a fake CAPTCHA tricks Windows users into pasting a PowerShell command. It installs a malicious browser extension and a script that downloads OpenCode, the open-source coding agent, and feeds it attacker prompts.

**SAM:** One of those prompts asks the agent to collect Chrome and Edge cookie databases and upload them. A scheduled task reruns everything hourly. No OpenCode bug is involved. Attackers are simply using a coding agent as a general-purpose tool.

**MAYA:** So watch for agent binaries running from scheduled tasks or folders where they shouldn't be.

**SAM:** And Microsoft saw attackers using the ARTEX agent framework in attacks on an I I S flaw called NemesIIS, hunting for A S P dot net machine keys that would keep their access working after a patch. If a server was exposed, patch and rotate those keys.

**MAYA:** One more safety note. Anthropic updated its risk report. It says it can no longer confidently rate the risk from automated A I research and development as low, and that misalignment risk, while still low, has gone up as its best internal model became much more capable.

**SAM:** Three market notes. Exa, a search A P I built for agents, raised five hundred million dollars at a seven billion dollar valuation. It says more than a million developers use it.

**MAYA:** OpenAI is ending self-serve fine-tuning on December fifteenth. Existing fine-tuned models keep working until their base models retire, but if a pipeline depends on retraining, plan a move.

**SAM:** And Nscale paused construction of a West Virginia data center where about a third of the capacity was meant for Anthropic, while it looks for financing. Compute is still a constraint, so keeping a fallback provider in your agent setup is sensible.

**MAYA:** So, to sum up. Agents read hidden context, so check what platforms tell them. Recheck your sandbox and approval settings after this week's Claude Code and Codex updates. And if you try G P T six point three Astra's long runs, keep them on a short leash.

**SAM:** All the links are in the digest, with the new stories marked. Next refresh is Wednesday morning. See you then.
