# AI Fortnight, the podcast: what's new, November 25 to 29, 2026

Two hosts, Maya and Sam. Covers the stories added in the November 29 refresh of the AI Fortnight digest. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome back to AI Fortnight, the show for developers who build with coding agents. I'm Maya.

**SAM:** And I'm Sam. This is the Sunday episode, covering what's new since Wednesday. Twelve new stories, and a lot of them come back to one theme: where your secrets and your prompts actually end up.

**MAYA:** Let's start with the lead. Dragos, the security firm, sent about two million prompts with canary tokens hidden inside them through various model providers, from July to November. A canary is a fake address or credential that should never show up anywhere else.

**SAM:** And they did show up. Dragos says data was stolen from at least three hosting providers, and that an unnamed Chinese A I lab picked up canary addresses from more than half of its prompts.

**MAYA:** OpenRouter responded by cutting off three providers and removing the zero data retention label from a hundred twenty-five model offerings. OpenRouter says it wasn't breached itself. This is Dragos's own study, so treat the details as a claim.

**SAM:** But it leads to our first tip. Don't rely on retention labels from an aggregator. Send sensitive prompts only to providers you contract with directly, and keep secrets out of prompts entirely.

**MAYA:** Next, how fast leaked keys get used. Researchers planted A W S, OpenAI and Anthropic keys in three hundred decoy container images across eight registries.

**SAM:** The A W S keys drew more than a hundred forty thousand A P I calls from over five thousand I P addresses. The fastest first use came under eight seconds after publishing, and the median on Docker Hub was fifty-one seconds.

**MAYA:** The A I keys followed a pattern of validate, wait, then exploit, which looks like they were being resold.

**SAM:** Tip two. Scan your container images for secrets before you push, use build-time secret mounts, and put spend caps on every A I A P I key. And if a secret was ever pushed, treat it as compromised.

**MAYA:** That fits a bigger trend from VulnCheck. Credential theft went from about one percent of exploitation in January to between twenty-five and thirty-five percent by September and October.

**SAM:** Of six hundred ninety-four exploited CVEs, a hundred twenty-seven were used to harvest secrets, and sixty-one percent of those were in open-source, A I and developer tools. VulnCheck logged more than seventeen hundred attempts to steal A I keys since May.

**MAYA:** Tip three. Make revoking keys the final step of every security incident, and keep a separate inventory of your A I A P I keys, as their own kind of asset.

**SAM:** Two breach stories. 1Password says an attacker took over one employee's corporate GitHub account, read private repos, pushed malicious code into backend services, and reached C I and C D credentials.

**MAYA:** Some customers' admin data and some invitation or recovery tokens were exposed. The company says vault contents and Secret Keys were not. The lesson is that one developer account reached production. Give developers and their agents short-lived, scoped access, and require approval for deploys.

**SAM:** And a Drupal bug, found by Anthropic's open-source scanner, is now being exploited. It lets an unauthenticated attacker reinstall a live Drupal site and create an admin account. It's rated nine point eight.

**MAYA:** About thirty-one thousand of fifty-six thousand internet-facing Drupal sites run vulnerable branches. Patch to ten point six point twenty-three, eleven point three point twenty-three, or eleven point four point fourteen, block the install dot p h p path at the web server, and check for new admin accounts, because backdoors survive the upgrade.

**SAM:** Now the tools. Anthropic put skills over M C P into public beta in Claude and Claude Code. That means a connected M C P server can ship step-by-step skills along with its tools.

**MAYA:** It's on by default for Pro, Max and Ultra. Team admins have to turn it on, and Enterprise support is coming. M C P Tasks and Elicitation are rolling out to Team and Enterprise too.

**SAM:** So connecting an M C P server now means accepting its instructions, not just its tools. Vet servers the way you'd vet a plugin.

**MAYA:** And Claude Code two point one point three thirty-two has the matching control. A new PreSkillShellCommand hook can refuse the inline shell commands a skill runs as it loads.

**SAM:** That's tip four. If you connect M C P servers that ship skills, add a PreSkillShellCommand hook to block shell commands you haven't reviewed.

**MAYA:** A few other changes in that release. The permissions command now refuses rules that would be skipped at the next start, and tells you why. Sessions on Sonnet five or five point five through Bedrock Mantle, Agent Platform or Foundry now start in auto mode when no mode is set. Set disable auto mode to disable if you don't want that.

**SAM:** And if you run self-hosted runners, the OAuth token can now start with o a t zero two, so update any log scrubbers that only match o a t zero one.

**MAYA:** Two practice notes. Wiz found that agentic attack frameworks, including ARTEX and Cairn, leak incrementing intent I Ds into file names, account names, user agent strings and cloud resource names.

**SAM:** And Unit 42 measured a median of one point four seconds between commands for agents, against about twenty-four seconds for humans. Switzerland's cyber security centre confirmed its first A I agent attacks, all of them successful, and advises patching internet-facing systems within twenty-four hours.

**MAYA:** So alert on machine-paced bursts, and rate-limit by identity or session, not I P. Your own agents will trip the same signals, so label them.

**SAM:** And NIST published draft guidance on measuring how much A I actually helps. It warns that benchmark scores and self-reported time savings are weak evidence, because results depend on the model version, safeguards and tool access. Comments are due February twenty-second.

**MAYA:** Good advice for anyone justifying an agent rollout. Measure outcomes on your own tasks, with the exact model and tools you'll use.

**SAM:** One model. Thinking Machines released Inkling 2 Mini, a small model that reuses its middle layers several times per token to get more depth from fewer stored weights. Reports differ on the active parameter count, and the company has promised Apache two point oh weights for the family.

**MAYA:** A possible cheap local subagent, once the weights and independent benchmarks show up.

**SAM:** Two market notes. Google says that from February first, A I agents may reach Gmail, Docs, Drive and other Workspace apps only through Workspace M C P servers or the Workspace C L I.

**MAYA:** Agents will need user approval before sending email, sharing a Drive file, or bulk editing. A standard tier stays free, and a scaled tier is billed from April. If your agents call Workspace A P Is directly, plan the move now.

**SAM:** And Anthropic bought Stainless, the company that generated A P I S D Ks for OpenAI, Google and others, reportedly for more than three hundred million dollars. Its hosted services for rival labs will end.

**MAYA:** So, to sum up. Retention labels aren't guarantees, so keep secrets out of prompts. Leaked keys get used in seconds, so scan, cap and revoke. And M C P servers can now ship skills, so review what they run.

**SAM:** All the links are in the digest, with the new stories marked. Next refresh is Wednesday morning. See you then.
