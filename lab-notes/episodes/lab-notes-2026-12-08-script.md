# Lab Notes: December 1 to 7, 2026

Two hosts, Maya and Sam. The best frontier-lab posts of the week, read for agentic developers. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome to Lab Notes, the weekly deep read of the best posts from the AI labs. I'm Maya.

**SAM:** And I'm Sam. This week covers December first through seventh. Two posts cleared our bar, and they ended up being about the same thing from two angles: how do you know an agent is ready for real users?

**MAYA:** One is from Anthropic. It's the playbook their forward deployed engineers use to take an agent from an idea to production inside big companies. The other is from Google, and it's about testing an agent by simulating weeks of a user's life in a few minutes.

**SAM:** Quick roll call. OpenAI posted a lot this week, but it was mostly customer stories, partnerships, and two joint statements on cryptography. There's a Codex customer story from Sierra with some eye-catching numbers, but they're one engineer's self-reported figures in a vendor-published story, so it doesn't pass our sourcing test. Mistral posted research on watermarking and speech, plus a model launch. Cursor, xAI, and Anthropic's developer blog at claude dot dev had nothing new in the window.

**MAYA:** Anthropic also had a Jared Kaplan essay on using pretraining loss to pace the frontier. It's interesting, but it's policy, not something you'd change your workflow over. And we'll close with a short honorable mention from Google about agents that burn tokens.

**SAM:** Let's start with Anthropic. The Claude blog, December seventh, "How Anthropic's engineers turn ideas into AI agents," written by Abby Sticha with contributions from the forward deployed engineering team. It's part of a series they call Notes from the Field.

**MAYA:** The opening claim is one I think everyone building agents will recognize. A team can build a working prototype in days. Getting it into production takes much longer, and most of that time goes to the work around the agent, not the agent itself.

**SAM:** Access to the systems it reads and writes. Time from experts to check whether its outputs are right. And sign-off from the risk and compliance people who own the outcome if something goes wrong.

**MAYA:** So the post is a process. Five phases and thirteen steps. Prioritize, discover and design, build and prove it in production, go live, and sustain. Let's go through the parts that actually change how you'd work.

**SAM:** Phase one is deciding whether something should be an agent at all. And the first move is to ask whether something simpler would do better. An existing product that already covers the task. A machine learning model for prediction. An optimization solver. Plain code for anything fully deterministic. Or a single model call for a one-pass summary or classification.

**MAYA:** And they judge the process step by step, because most real work is a mix. Their example is a claim review: some deterministic steps, a few judgment calls, and a lot of fetching and formatting in between. A common failure they name is building an agent for work that turns out to be fully deterministic once someone writes the rules down.

**SAM:** Then there's a checklist with two halves. The technical half asks: does the work span multiple steps and systems with reasoning in between? Does each case need judgment? Is there a written procedure to steer the agent, or could someone write one in days? Is the output checkable? And can you name the trigger, the inputs, and what done looks like, in one sentence each?

**MAYA:** The business half asks about measurable value, volume high enough to pay back the cost per case, whether the workflow can tolerate the agent's kind of errors, whether there are layered controls so one missed check doesn't reach the final output, and durability. Will this still be worth having in a year, or will the next model make it unnecessary?

**SAM:** I like that last one. It's a question most teams never ask.

**MAYA:** Then a second checkpoint: is it ready to build? Systems and credentials named, a test environment that mirrors production, the written procedures and the edge cases people handle by instinct, read access to live production data, the right people with real time set aside, and a security review already underway.

**SAM:** And here's the line I'd underline. In their experience, most of the schedule risk sits in that readiness list, not in the build. So they say start access requests, environment setup, and security reviews on day one, because they depend on other teams and can take longer than building the agent.

**MAYA:** Phase two is discovery and design. Run deep-dive sessions with the people who do the work, record them so Claude can analyze them, and capture baseline numbers: volume, cycle time, error rate. That becomes the value baseline.

**SAM:** The output is what they call an Agent Requirement Document, like a product requirements doc for an agent. And there's a nice tip: start the document on day one, when most of it is empty. The gaps set the agenda for each expert session, which is a much better use of an expert's hour than an open-ended interview.

**MAYA:** Then they redesign the process with the agent in it, at the same level of detail as the current process, so experts can lay the two side by side and confirm nothing they do today got dropped.

**SAM:** On the platform side, two tips. Design tools around the agent's tasks, not as a mirror of every API endpoint, usually one MCP server per source system. And build one shared agent platform per company or business unit, a shared runtime and MCP gateway, not a new platform for every use case.

**MAYA:** And then the piece I think matters most: acceptance criteria, written down and agreed with the people who'll sign off, before the build starts. Accuracy targets and how they're measured. A short list of critical errors the agent must never make. Where a human checks the work. What the agent can read and write. And the business metrics.

**SAM:** Their advice is to treat the targets as a starting point, adjust them once you've run real experiments, and then lock them before production testing. A bar that keeps moving is, in their words, a common reason go-live gets delayed.

**MAYA:** Phase three is the build, and this is where the eval advice lives. They measure against a golden dataset of real cases. And they push hard on how close it should be to production. The best start is a snapshot of every production system the agent reads, for all cases in a period, not a set of past cases that experts pick by hand.

**SAM:** And they serve those snapshots through mock MCP servers that match the production ones. So when the agent moves to production, there are far fewer surprises.

**MAYA:** On synthetic data, they're blunt. Fine for a first prototype, but hard to reach good eval quality with. Sanitized, masked real data is better, because it keeps the mess the agent will actually face.

**SAM:** Then six rules for the eval set. Freeze inputs exactly as the agent sees them, no pre-cleaning. Match production proportions of common and hard cases. Keep the reasoning behind each label, not just pass or fail. Version and lock the set, and add new cases to the next version. Keep a held-out set you never tune against. And settle how sensitive data is handled before any of it moves.

**MAYA:** Graders are either code checks where an answer can be matched, or a model scoring against a rubric the experts drafted, with experts reviewing a sample. And they weight graders by what an error costs. In regulated work, a missed error matters far more than a false alarm.

**SAM:** Then the improvement loop, which they call hillclimbing. Run the full set, ideally several trials per case. Have experts read the full traces, not just the outputs. Use Claude Code to cluster the failures across many runs. Fix the most common failure first, not the most recent one. Then rerun everything to check nothing regressed.

**MAYA:** That "cluster before you patch" rule is really good. If you fix whatever case someone complained about last, you end up tuning the agent to individual cases instead of the workflow.

**SAM:** And a detail I liked: sometimes the label is wrong, not the agent. Their example is a claims reviewer who labeled a case approve, while the agent correctly denied it, because the policy changed last quarter.

**MAYA:** They also suggest setting a budget and a stop rule for hillclimbing up front, since every round runs every case plus the graders, and long agent runs add up.

**SAM:** Then production shadow mode. The agent runs on live cases next to the current process, and nobody acts on its output. Experts grade both the agent and the current process on the same rubric. And their tip is to get to shadow mode as early as you can, because you can keep improving there.

**MAYA:** Which, by the way, is the same idea as last week's episode. Anthropic's Rust migration used production shadowing to verify the new API. Here it's the go-live gate for a business agent.

**SAM:** Phase four, go live. If you did the earlier work, the decision should be close to mechanical. The approvers are confirming a bar they set, with evidence they asked for. The two failures they still see are no single decision owner, and operations not being ready: no named owner, no rollback trigger, no trained team.

**MAYA:** And phase five never ends. Roll out starting with the case types the agent did best on in shadow mode. Bring human review down gradually, with an agreement on what evidence lets you sample less. Define a rollback trigger specific enough that whoever's on call can act without a meeting. And name an owner who keeps the evals, prompts, and runbooks current.

**SAM:** One more good point there. When a procedure changes, update the agent's instructions at the same time. And the other way around, every decision the experts make during the build goes back into the written procedure. So the company ends up with sharper procedures for its people too.

**MAYA:** Now the caveats. There are no hard numbers in this post. No time-to-production figures, no before-and-after, and the charts are labeled illustrative. It's experience, not measurement. It's also written for large regulated enterprises, and it naturally points to Anthropic's own products in places.

**SAM:** But the method is vendor-neutral, and most of it applies to a two-person team too.

**MAYA:** Takeaway: before you build your next agent, write down three things. What done looks like, in one sentence. The short list of errors it must never make. And the acceptance bar, agreed with whoever signs off. Then build your evals from real, messy data, and cluster failures before you fix them.

**SAM:** Post two is from Google. The Google Developers Blog, December seventh, "Longitudinal simulations for evaluating AI health agents," by a team of twelve, with Akekawit Jitprasert listed first.

**MAYA:** It's about Google Health Coach, so the domain is fitness, not code. But the evaluation pattern transfers really well to any agent that works with a user over days or weeks, which is a lot of what listeners are building.

**SAM:** They open with a story. Zoey starts a three-month marathon plan. Work gets busy, she sleeps about five hours, skips a run, and stops opening the app. What should the coach do next? And their point is that grading one reply can't tell you whether that call was right. You only find out over weeks.

**MAYA:** Most evals send one message and grade one reply. Real user studies are rare and slow. So they simulate weeks of a user's life and judge the whole stretch.

**SAM:** The key design rule is that the simulation has to exercise the real agent. The production prompts, memory, and tools all stay intact. Only two things change. The system clock is replaced by a virtual clock, and all reads and writes go to an isolated test database.

**MAYA:** The virtual clock jumps straight to the next event, like a watch sync, a coach message, or a user reply, and fills in watch data for the skipped hours. So a full week of interactions plays out in a few minutes.

**SAM:** And they save a snapshot after every step. So if a bad reply shows up forty days in, you reload the snapshot just before it and test your fix there, instead of rerunning forty days.

**MAYA:** That one's directly stealable for coding agents. If your agent runs long sessions, checkpoint the state so you can replay from the moment it went wrong.

**SAM:** There's also an information barrier. The coach only knows what a real coach would know: what's said in chat and what the watch reports. In Zoey's busy week, all it sees is the six A M watch report: a short night, a higher resting heart rate, and lower heart rate variability.

**MAYA:** The simulated users are interesting. A model plays each user from a persona, like a marathoner who questions every heart rate number, or a beginner who just wants today's instruction. But their physical and mental state is tracked in code, based on sports science and psychology research. Each day the model gets a short note on how the person feels.

**SAM:** Why in code? Because most of what changes happens outside the chat. Late nights, skipped runs. If you leave that to the model playing the user, it drifts.

**MAYA:** Then life events. Anyone on the team can describe one in plain English, like a marathon in week three, a two-week trip across time zones, the flu, or a busy stretch at work. It becomes scheduled entries on the user's timeline, and sleep, workouts, and vitals shift to match. The coach never sees the schedule. It has to infer what happened.

**SAM:** My favorite example: a runner comes back from two weeks in Japan with no logged runs, but about eighteen thousand steps a day from walking around cities. Does the coach treat that as time off, or as training? That's a case no hand-written eval would think to include.

**MAYA:** Now grading, which is the hard part. Dozens of runs finish every day. One simulated week produces hundreds of syncs, tool calls, and chat turns, and multi-month runs produce thousands. If you hand a whole run to one prompt and ask for a score, the routine days drown out the one broken turn, the logs overflow the context, and a single one-to-five score doesn't tell you what to fix.

**SAM:** So they grade against plain-English product guidelines. Short Markdown files, one per core job, like adjusting a fitness plan or remembering context. Each lists what the user expects, what data to check first, and common failure modes.

**MAYA:** For adjusting a plan, the pitfalls include rewriting the whole week over one rough night, or changing this week's workouts because of a trip next month.

**SAM:** The judge is packaged as an agent skill. It scans a compact timeline summary, opens the full logs around relevant conversations, and compares related turns across days. And it has three strict rules.

**MAYA:** First, it never reads the product's source code. It grades only what the user would experience and which tools ran. Second, it judges Tuesday's reply using only what was known by Tuesday, so the coach isn't blamed for something revealed on Thursday. Third, every finding has to cite the exact message and tool call.

**SAM:** And that third rule catches real bugs. Their example: the coach tells the user it scaled the plan back to two runs, but never called the tool that changes the plan. The judge flags the mismatch between what the agent said and what it did.

**MAYA:** Which is exactly the failure coding agents have. "I ran the tests and they pass," with no test run in the log.

**SAM:** There's another great example of a bug hiding in a good reply. The user mentions cutting caffeine at one P M and sleeping between nine and eleven. The coach praises that. Five days later, the user asks how to wind down, and the coach gives advice built around an eleven thirty bedtime, ignoring both details. Each reply looks fine on its own. Only linking back to the earlier chat shows the bug.

**MAYA:** And the opposite failure: after a week off with the flu, the coach kept deciding the user didn't want structured workouts, long after they'd recovered. Memory that's too sticky.

**SAM:** Caveats. They're upfront that model-played personas sometimes contradict themselves, and that state tracked in code only approximates messy real routines. Everything is synthetic. And the big gap: no numbers on how good the judge is. No precision, no recall, no comparison to human graders, no count of bugs found. It's Google describing its own internal tooling.

**MAYA:** So it's a strong design, not a measured result.

**SAM:** Takeaway for agent builders: if your agent works with users over time, test it over time. Run the real agent, fake only the clock and the database, snapshot every step, and grade with a judge that has to cite the exact turn and tool call, using only what was known at that moment.

**MAYA:** Before we go, one honorable mention, also from Google. On December third, Kevin Islas published "Catch token misuse with Agent Anomaly Detection."

**SAM:** The problem: agents open to outside users can be pushed into burning tokens without any error. A prompt demanding more than thirty thousand words. Summaries of summaries. Infinite loops. And a flat token cap per session also catches your honest power users.

**MAYA:** Their approach is two stages. A cheap statistical pass over all traffic, and a full model read only on the flagged sessions, running about two minutes behind the agent, so it adds no latency.

**SAM:** In a seven-hour simulated test with six agents, recall on runaway-token abuse went from twenty-nine percent to seventy-six percent, precision went from ninety-four to ninety-eight percent, and there were zero false positives on honest power users. It's simulated traffic, tuned only on document-review agents, and the product is in private preview. But the pattern, a cheap filter first and an expensive judge second, is one you can build yourself.

**MAYA:** Let's wrap up. This week, two labs on the same question: when is an agent ready? Anthropic says agree on the bar before you build, build evals from real data, and prove it in shadow mode. Google says simulate real time, and make your judge cite evidence.

**SAM:** All three posts are linked in the show notes. Lab Notes is back next Tuesday.

**MAYA:** See you then.

## Sources

- [Anthropic: How Anthropic's engineers turn ideas into AI agents (Dec 7)](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents)
- [Google Developers Blog: Longitudinal simulations for evaluating AI health agents (Dec 7)](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)
- [Google Developers Blog: Catch token misuse with Agent Anomaly Detection (Dec 3)](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/)
