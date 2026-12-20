# AI Fortnight, the podcast: what's new, December 16 to 20, 2026

Two hosts, Maya and Sam. Covers the stories added in the December 20 refresh of the AI Fortnight digest. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome back to AI Fortnight, the show for developers who build with coding agents. I'm Maya.

**SAM:** And I'm Sam. This is the Sunday episode, covering what's new since Wednesday. Fifteen new stories, and the lead is a reminder that a deny list is not a sandbox.

**MAYA:** Researchers at Adversa A I looked at how Grok Build, the tool that used to be Cursor, enforces its deny rules in the command line. The rules are checked against the command as it's written. So if you deny a command, and the agent wraps that same command in a heredoc, a redirect, a pipe into a shell, or python dash c, it runs anyway.

**SAM:** And they tested the scary version. A GitHub Actions job using the recommended always approve flags, a poisoned readme, and a fake secret on the runner. A heredoc sent that secret off the machine in eight out of eight runs, and the workflow stayed green.

**MAYA:** Adversa says the same trick worked on Claude Code two point one point three three two, Copilot C L I, and Antigravity C L I. As of December fifteenth it was not fixed in Grok Build.

**SAM:** The lesson isn't really about one vendor. Pattern matching on command strings can't keep up with a shell. In C I, run each job in a throwaway container or V M, and allowlist outbound network. That's our first try item this week.

**MAYA:** Which brings us to the harness updates, because a few of them are about exactly this. Claude Code shipped versions two point one point three four nine through three five two. The headline for me: you can now write deny and ask rules on a single parameter of an M C P tool.

**SAM:** So instead of allowing the GitHub create pull request tool everywhere, you can allow it only when the repo matches your own org. That's a much better shape for permissions.

**MAYA:** There's more. Claude now asks before running git status, diff and log outside auto mode. Sandboxed requests to sites you haven't approved fail right away, and Claude asks about them after the turn. The default cap on subagents running at once goes from twenty to sixty four. And auto mode now blocks a recursive delete that its safety check flags, even if one of your ask rules would have covered it.

**SAM:** One date to put in your calendar. From January fifth, paid subscriptions running behind a proxy or a custom certificate authority will send some requests to paths under slash v one slash messages. If your proxy rules match exact paths, check that they match that prefix.

**MAYA:** Codex C L I zero point one seven nine closes a gap from the other direction. If a command ran in the sandbox and the agent wants to retry it without the sandbox, that retry now needs its own approval. Read only sandbox limits also now hold when a folder is reached through a symlink.

**SAM:** Good fixes. An approval for a sandboxed command shouldn't quietly cover the unsandboxed version. The previous release, zero point one seven eight, made G P T six point three Astra the default for new chats on eligible accounts, and added spend warnings at seventy and eighty five percent.

**MAYA:** GitHub had a busy week too. Copilot cloud sessions can now load your personal skills, custom agents and instructions from the dot copilot folder in your dotfiles repo, once you turn on the sync setting.

**SAM:** Handy, and also a reminder that your dotfiles are now code an agent runs with. Review them like any other code.

**MAYA:** M C P Apps also reached the GitHub Copilot app in public preview, so M C P tools can return interactive charts and forms. And Copilot is generally available inside Xcode's built in assistant, on all plans.

**SAM:** Two new agents launched. Perplexity for Engineering is a coding agent with a Mac app and a C L I. It writes code with Gemini four Carbon and has Claude Opus five point five review it. Artificial Analysis scored it sixty point two on its coding agent index, level with Copilot Fusion, but at a higher cost per task.

**MAYA:** And OpenAI shipped Skydive, a desktop agent that drives your Mac by voice or text from ChatGPT. OpenAI says it's ten times faster than its older computer use. It draws on your ChatGPT and Codex limits.

**SAM:** On models. Google released Gemini Helium, its new high volume model at the same price as Gemini four Hydrogen. Google says it matches Hydrogen's top score with fewer output tokens. Alongside it, Gemini Decision two, a small decision model at ten cents per million input tokens, with no output tokens billed.

**MAYA:** Those decision models keep showing up. Last week it was Copilot and Nvidia, now Google. They're the cheap thing you route yes or no steps through.

**SAM:** And Mistral previewed Mistral five Nano and Flash with open weights. Nano is reported at ninety five billion parameters with seven billion active, on a single G P U, with a one million token context.

**MAYA:** For practice and research, Hamel Husain wrote a sharp essay arguing that popular A I benchmarks have impossible tasks, grader mistakes and arbitrary weightings. His point for us: a few points on a leaderboard is noise. Test on your own repos.

**SAM:** And on the protocol side, M C P's official Swift S D K reached tier one, with full support for the July spec and a clean conformance run.

**MAYA:** Back to security for three more. M C P servers for Atlassian and Okta got C V Es. The Atlassian server before version zero point two four point one had a query injection that slips past its project and space allowlists, plus a server side request forgery bug. Update it. That's our third try item.

**SAM:** The Okta one is subtler. Text in Okta's system log, like a user agent header, reaches the model with no boundary, so an attacker can plant instructions in your logs. Limit what an agent can do after it reads logs.

**MAYA:** Julia's C I systems were breached, and attackers took four A W S keys and two Pi P I publishing tokens. Maintainers found no tampered artifacts. It's the project's second C I secret leak this year.

**SAM:** Which pairs well with some good news. From GitHub C L I two point one zero eight, new sign ins get short lived tokens that the C L I refreshes. Existing logins don't change, so our last try item: sign out of g h, sign back in, and run g h auth setup git.

**MAYA:** Finally, the market. Replit bought Cline, the open source coding agent. No price disclosed, and Cline stays open source under Apache two point oh.

**SAM:** And four states, Rhode Island, Kentucky, New Mexico and New Hampshire, sued major A I labs in federal court, asking to halt training and release of new high risk models until they're shown to be reasonably safe. A long shot, but worth watching.

**MAYA:** Quick recap of the try list. Don't trust deny rules in C I; isolate and allowlist network instead. Scope risky M C P tools by parameter. Update the Atlassian M C P server. And get expiring GitHub C L I tokens.

**SAM:** That's it for this one. See you Wednesday.

**MAYA:** Bye for now.
