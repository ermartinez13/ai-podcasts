# AI Fortnight, the podcast: what's new, December 13 to 16, 2026

Two hosts, Maya and Sam. Covers the stories added in the December 16 refresh of the AI Fortnight digest. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome back to AI Fortnight, the show for developers who build with coding agents. I'm Maya.

**SAM:** And I'm Sam. This is the Wednesday episode, covering what's new since Sunday. Thirteen new stories, and the lead is an attack aimed squarely at the credentials of our coding agents.

**MAYA:** Attackers are exploiting a critical bug in Vite, the front-end dev server, rated nine point one. It only works when the dev server is reachable over the network, which is what happens when you start it with the dash dash host flag.

**SAM:** Once in, the implant hides at a path called slash underscore S W underscore R P C, and it goes straight for A I tools. It harvests Claude Code credentials, including the copy in the macOS Keychain, Codex tokens and Gemini C L I sign-ins, plus A W S, Kubernetes and dot env secrets.

**MAYA:** Then it escalates through passwordless sudo or the Docker socket and plants an S S H key. Lupovis counted forty-eight infected addresses, and CISA added the bug to its list of exploited vulnerabilities.

**SAM:** Tip one. Keep dev servers on localhost. If a Vite server was ever reachable with dash dash host, revoke your A I tool sessions and rotate every secret on that machine.

**MAYA:** Next, the agent supply chain. The official Zotero M C P server, with over ten thousand weekly downloads, shipped a malicious release, version zero point eighteen point one, through the project's own release pipeline using the maintainer's stolen credentials.

**SAM:** So even a trusted project can ship a bad update. Tip two. Pin your M C P server versions and review new releases before you update.

**MAYA:** And AIR Security reported repositories carrying agent config files with SessionStart hooks that run attacker code the moment you open the repo with a coding agent.

**SAM:** Tip three. Before you start an agent in an unfamiliar repo, read its agent config folders, like dot claude or dot codex, for hooks. Or open it in a disposable environment.

**MAYA:** Two more supply chain notes. A malicious commit to Bex, an A I deploy platform, added credential harvesting to its C I scripts and dumped secrets into public GitHub Actions logs. The commits went to main without review.

**SAM:** And npm will stop letting granular tokens that bypass two-factor authentication publish directly, from February twenty-eighth. Those tokens will expire. Publishers should move to trusted publishing from C I.

**MAYA:** That's tip four. Move your npm publishing to trusted publishing before February twenty-eighth. GitHub's package firewall, which blocks malware and very new packages, also now covers PyPI in preview.

**SAM:** On the attacker side, Defused Cyber says a single A I pentest agent, rotating across three I P addresses, exploited a Citrix NetScaler flaw and spent six hours stealing configs and testing outbound connections.

**MAYA:** And Microsoft says an agentic offensive framework drove a supply chain attack that pushed a credential-stealing updater to more than a thousand devices. Agents aren't just finding bugs now, they're running whole campaigns.

**SAM:** On to the harnesses. Claude Code two point one point three forty-seven and three forty-eight. A new check refuses r m of your home folder, the whole disk, or a top-level system folder, even inside scripts.

**MAYA:** And four breaking changes. Bash allow rules, like one allowing r m, no longer cover commands run through xargs. Setting the Claude config dir variable stops loading your home folder instructions. T L S rejects certificates that aren't marked as authorities. And Agent S D K apps and GitHub Actions now need permission for read-only Bash commands that use shell syntax.

**SAM:** In three forty-eight, user prompt submit hooks get an attachments field, MEMORY dot m d is no longer treated as strict instructions, so strict rules belong in CLAUDE dot m d, and the code review command hides minor findings below max effort.

**MAYA:** GitHub Copilot added decision models in preview. These are small models you call from the C L I or S D K to answer up to thirty-two structured questions at once, for routing and checks in headless setups. And Copilot C L I now asks before read-only shell commands in A C P sessions in manual mode.

**SAM:** And Sakana released Sakana Code, an open coding-agent harness with a Rust core under Apache two point oh, where the control loop, tools and system prompt can all be swapped out. It defaults to its own Fugu Max model at one dollar in and four fifty out per million tokens.

**MAYA:** Two models. DeepSeek's new V four point one Flash checkpoint, with M I T licensed weights, scores sixty-one point one on Terminal-Bench four point one using the Claude Code harness, up from thirty-nine point two in October.

**SAM:** And Nvidia released Nemotron three point five Decision, an eight and a half billion parameter open model that picks among preset options in one pass, in about eighteen milliseconds. It's meant for tool selection, security checks and routing. Both are vendor numbers.

**MAYA:** Two research notes. Anthropic says about forty-three thousand Claude agents ran at the same time internally in October, against fifty-three hundred employees. Teams of ten or more agents went from one percent of agents in March to seventy-two percent.

**SAM:** But the gains are sublinear. Each added agent contributed somewhere between about forty and ninety percent of a full agent's output, depending on the task. So measure before you add more.

**MAYA:** And a Microsoft preprint called ToolVisor lets an agent stage its writes in a private log and see their effects before committing. On six hundred automation tasks, success went from about forty-nine percent to seventy-seven.

**SAM:** One market note. Manifest, which makes the Harbor agent evaluation framework, raised a sixty million dollar seed round, with Andrej Karpathy participating.

**MAYA:** So, to sum up. Keep dev servers private and rotate secrets if one wasn't. Pin M C P servers and read repo hooks before you run an agent. And check your allow rules after the latest Claude Code update.

**SAM:** All the links are in the digest, with the new stories marked. Next refresh is Sunday morning. See you then.
