# AI Fortnight, the podcast: what's new, December 20 to 23, 2026

Two hosts, Maya and Sam. Covers the stories added in the December 23 refresh of the AI Fortnight digest. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome back to AI Fortnight, the show for developers who build with coding agents. I'm Maya.

**SAM:** And I'm Sam. It's the holiday week, so a shorter episode. Six new stories, and the big one is a new pair of Claude models.

**MAYA:** Anthropic released Claude Opus five point six and Sonnet five point six on Monday. Prices didn't move. Opus is four dollars in and twenty out per million tokens, Sonnet two in and ten out.

**SAM:** Anthropic says both beat G P T six point three Astra and Gemini Helium at agentic coding. Artificial Analysis put Opus five point six at sixty five on its intelligence index, ten points above Opus five point five.

**MAYA:** The number I liked most was from Anthropic's behavior audit. In a coding test where the answer leaked, the new models quietly used the leaked answer three point three percent of the time. Opus five point five did it seventeen point three percent of the time. That's the kind of shortcut we worry about when an agent is grinding on tests.

**SAM:** There's a catch for some of you. Certain biology, cryptography, cybersecurity and pretraining research requests now fall back to the five point five models. Anthropic says that affected under half a percent of sessions in testing. But if you do security or crypto work, you may be on the older model without noticing.

**MAYA:** Claude Code moved fast. Version two point one point three five four made Opus and Sonnet five point six the defaults, with a one million token context. A few things to check. Effort now starts at medium on the new models, and your saved five point five effort setting does not carry over.

**SAM:** If you run on Bedrock, Vertex or Foundry and don't have quota for the new models yet, pin your models with the default Opus and default Sonnet environment variables. Otherwise requests can fail or hang.

**MAYA:** And a subtle hook change. Hooks that call an M C P tool used to block when their server restarted. Now they retry, which means they may run twice. If that hook is guarding something, set on failure to block.

**SAM:** The release before that, three five three, made skills from M C P servers generally available, and showed auto mode the deny rules from your settings, so it trips them less often. It also added a sandbox setting that makes certain paths ask before a sandboxed command can open them.

**MAYA:** GitHub added both new Claude models to Copilot the same day. It also put OpenAI's G P T Ada into a private preview.

**SAM:** Which is our second model story. G P T Ada is only available through OpenAI's invite only Voyager program. OpenAI says it wrote a three hundred seventy five thousand line JavaScript engine from one prompt that passed nearly all of its tests.

**MAYA:** You can't use it, but it tells you where long running agents are headed.

**SAM:** Two security stories. PyMilvus, the Python client for the Milvus vector database, shipped a credential stealer in version three point oh point six. The attacker made a commit under the project's C I bot account and used the project's own trusted publishing workflow to release it.

**MAYA:** The stealer ran on import and went after cloud keys, source control tokens, and logins for Claude Code, Gemini C L I and OpenCode. It was live for about thirty minutes, and a bug crashed it before it sent anything. Lucky.

**SAM:** The lesson: trusted publishing tells you where a release was built, not that the commit behind it was legitimate. Check your lockfiles and caches for three point oh point six, pin three point oh point five, and rotate credentials on any machine that installed it.

**MAYA:** The second one is from earlier this month, but it fits a pattern we keep seeing. Noma Labs showed that Kong's M C P server could leak gateway secrets. Attackers put instructions in the user agent header of requests to a Kong gateway. When a developer asked their assistant about recent traffic, those instructions reached the model.

**SAM:** And the model put a real credential into a markdown image link, which sent it to the attacker the moment it rendered. Kong fixed it and archived that server. Last week it was Okta's logs, this week Kong's. Logs are attacker controlled text.

**MAYA:** So, the try list. One: after moving to the five point six models, check your effort setting. Two: if a hook guards actions through an M C P server, set on failure to block. Three: look for PyMilvus three point oh point six and rotate credentials if you find it. Four: treat log and analytics tools as untrusted input, and don't let agent output render remote images.

**SAM:** That's it for this one. Happy holidays, and see you Sunday.

**MAYA:** Bye for now.
