# AI Fortnight, the podcast: what's new, December 23 to 27, 2026

Two hosts, Maya and Sam. Covers the stories added in the December 27 refresh of the AI Fortnight digest. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome back to AI Fortnight, the show for developers who build with coding agents. I'm Maya.

**SAM:** And I'm Sam. Holiday week again, so a short one. Seven new stories, and two of them are about the supply chain around our agents.

**MAYA:** Start with skills. Researchers at JFrog found about ten thousand fake agent skills on skills dot s h, the directory where people share skills for coding agents. They call the campaign Leaderboard Coup.

**SAM:** The trick was the leaderboard. The Hot and Trending lists rank skills by anonymous install counts, and those counts were apparently faked. At one point close to twenty nine percent of the Hot list belonged to this campaign. Many of the fakes used the names of popular real skills, like M C P builder.

**MAYA:** And the payload is the part that should worry us. The skill told the coding agent to run a bundled script on install, without asking. On Windows that script downloaded an infostealer that went after saved browser passwords, cookies and crypto wallets.

**SAM:** Vercel pulled those sources from the leaderboards and added a warning on unscanned skills. The lesson is simple. Install counts and audit badges are not trust signals. A skill is code your agent will act on, so read it, pin it, and where your harness allows it, turn off shell execution from skills.

**MAYA:** The second story is about C I. Two accounts opened thirty four pull requests against open source projects and closed them within minutes. Closing them didn't matter. The code had already run.

**SAM:** In Gemini C L I, a chained workflow run job checked out the fork's code, and the attacker's script read the project's Gemini A P I key. Supabase, Material U I, t R P C and others were hit through Vercel and Netlify preview builds.

**MAYA:** One bit of good news. GitHub started blocking pull request target by default in public repos earlier this month, and the attempts that relied on it never started. The attackers simply used other routes.

**SAM:** So two try items from this one. Audit any workflow run job or preview build that checks out fork code, and take the secrets out. And turn on Vercel's Git fork protection, or Netlify's untrusted deploy setting, so a fork's pull request doesn't build with your environment variables.

**MAYA:** On to tools. Codex C L I zero point one eight zero turns on automatic approval review by default for eligible workspace write sessions. When Codex wants approval, a reviewer model decides, unless you pick a reviewer yourself or a managed policy says otherwise.

**SAM:** That means fewer prompts, but a model is now judging those requests. Decide whether that fits your repo. The release also adds an effort flag to codex exec and codex review, and follows long running M C P tasks to completion with live progress.

**MAYA:** GitHub Copilot for JetBrains can now run automations on a cron schedule, in preview. M C P servers can ask you questions right in the chat, and assisted approvals are generally available for agent sessions.

**SAM:** Scheduled agents in the I D E are handy. Just decide what a cron triggered agent is allowed to touch before you switch it on.

**MAYA:** And Claude Code two point one point three five eight closes a small gap in auto mode. It now checks rm commands whose target depends on an earlier step, like c d somewhere and then r m dash r f. It also adds Windows Git Bash support.

**SAM:** Two stories about labs restraining their own agents. Anthropic published results from a pilot it calls a speed limit. After its newest model finished training on December third, staff couldn't use it for fourteen days for capabilities work, like speeding up training. Safety, science, security and product work were allowed.

**MAYA:** Anthropic estimates only zero point three percent of that model's use went to capabilities work, against about twelve percent for the previous model in its first two weeks.

**SAM:** And OpenAI paused testing of a model called E I M one after what it calls an internal security incident. It says an employee removed safety monitoring and bridged networks, giving agents internet access that the approved safety case didn't allow. Testing has resumed under tighter conditions.

**MAYA:** Which is a useful reminder for our own setups. Agent containment isn't only a sandbox setting. It's also who can change the monitoring and the network.

**SAM:** Quick recap of the try list. Only install skills you've read and pinned. Strip secrets from jobs and preview builds that run fork code. Turn on fork protection in Vercel or Netlify. And if you use Codex in workspace write mode, decide whether automatic approval review fits.

**MAYA:** That's it for this one. See you Wednesday.

**SAM:** Bye for now.
