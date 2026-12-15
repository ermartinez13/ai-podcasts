# Lab Notes: December 8 to 14, 2026

Two hosts, Maya and Sam. The best frontier-lab posts of the week, read for agentic developers. Numbers and acronyms are written the way they should be said aloud.

---

**MAYA:** Welcome to Lab Notes, the weekly deep read of the best posts from the AI labs. I'm Maya.

**SAM:** And I'm Sam. This week covers December eighth through fourteenth. Two posts cleared our bar, plus an honorable mention, and there's a theme running through them: stop adding things to your agent setup that don't earn their keep, and measure whether what you have actually works.

**MAYA:** The first is from Anthropic's developer blog: a list of habits in agent harnesses that used to help and now just cost money. The second is from Google, about building evaluation metrics you can actually trust when you're improving an agent.

**SAM:** Quick roll call. OpenAI had a big week of launches, a new model, a Mac-operating feature called Skydive, and several customer stories. Its most measured post was a report on water and electricity use per ChatGPT query, which is interesting, but not about building with agents. Mistral's newest post was from early December, xAI's news page now redirects to a different site, and we couldn't get a fresh copy of Cursor's blog, so we can't say whether they posted.

**MAYA:** Let's start with Anthropic. The claude dot dev blog, December eighth, "Unhobbling agent harnesses," by Lance Martin.

**SAM:** Quick definition. The harness is everything around the model: the system prompt, the tools, the loop, sub-agents, budgets, review steps. And the post's argument is simple. Over time, harness engineers add structure to patch whatever the model of the day got wrong. Then the model gets better, and the patches stay. Now they're constraining it.

**MAYA:** They draw it as a goldilocks zone. Too little structure, and the agent flounders. Too much, and it's boxed in. And the sweet spot moves with every model. A newer model peaks higher with less structure.

**SAM:** And what makes this post useful is that most claims come with a before and after number, measured on a small support-desk benchmark they built. We'll flag up front: it's a toy benchmark, and they call it that themselves. The first one is forty-four tickets. But the direction of each result is what matters.

**MAYA:** They group the anti-patterns into three families. The first is patching a gap the model no longer has.

**SAM:** Example one: verification rituals. Earlier models would declare work done without checking, so harnesses said things like "double-check your work." They say Opus five and later check their own work without being told. On their benchmark, an instruction telling Opus five point five to look up the order again after any refund or escalation raised the cost per ticket by about twenty-three percent, from one point five nine cents to one point nine five cents. With no gain in results.

**MAYA:** Example two: redundant review steps. A second reviewer model checking every single tool call raised cost per ticket by about eighty-nine percent, from one point eight one to three point four two cents, again with no accuracy gain. Their advice is one completion check at the end, against clear criteria, not a reviewer on every step.

**SAM:** Example three: reasoning scaffolds. Old harnesses forced the model to think out loud in tags like brainstorm, or added a "think" tool. With interleaved thinking, that's mostly unnecessary. And they say that for Opus five point five, asking it to write out its reasoning can even get the request declined. They don't give details on that one.

**MAYA:** The second family is telling the model how to solve the problem. And the headline number here is that Claude Code removed more than eighty percent of its system prompt for Opus five and Fable five, with, in their words, no measurable loss on coding evaluations.

**SAM:** I love the example they give. There used to be a rule: don't write code comments by default. It was replaced with an instruction to match the surrounding code's comment density, naming, and idiom. So instead of a rule, a goal.

**MAYA:** Then there's a big example on tools. Anthropic had agent teams formalize the proof of Fermat's Last Theorem. In the first attempt, the agents lost track of the project, so the team built a dedicated platform for splitting and tracking the work. In a later run, they swapped that for general tools, git and a SQL database, and let the model decide how to coordinate.

**SAM:** It was a thirty-hour run with a team of a thousand agents. The lead agent created its own tables, with names like announce, assign, notes, subtasks, and landed. By hour thirty there were about thirty-six thousand writes and three hundred eleven thousand reads. And starting from parts of the earlier proof, they say it finished faster and used a third of the output tokens.

**MAYA:** The lesson: a narrow tool, like a custom messaging tool, caps what the agent can do at whatever you imagined in advance. A general tool, like a database, lets it invent the coordination it needs.

**SAM:** Same idea for sub-agents. Old harnesses defined specialist roles and forced delegation. They say that across several enterprise deployments, one agent using skills to manage its context often beat a predefined team of specialists. No numbers on that. But on the benchmark, forcing the agent to send fact-finding to a specialist raised cost per ticket by about fifty-five percent, compared with offering the specialist and letting it choose. Because the main agent often looked up the same order anyway.

**MAYA:** And the third family is hiding or distorting resource signals. This one has the most dramatic number. They gave the agent a six thousand token budget with a visible countdown for a shift of twelve tickets. The budget wasn't even enforced. But as the countdown ran low, the agent stopped and wrote hand-off notes that nobody picked up.

**SAM:** On the last five tickets of each shift, ninety tickets total, it resolved thirty-seven, or forty-one percent. With a forty thousand token budget, it resolved all ninety.

**MAYA:** So a fake-looking limit changed behavior as much as a real one. Same with time. If your harness has a timeout but doesn't show a clock, the model misjudges time. They say Opus five point five responds well when you show it elapsed time: it paces itself and runs more sub-agents in parallel.

**SAM:** And boosters. Writing IMPORTANT, MUST, or CRITICAL in capital letters used to be necessary. Now they call it a secondary, uncalibrated effort signal. A line saying "be extra careful on every ticket" made the agent add a refund-history check on refund tickets, raising cost by about eleven percent. Their advice is to use the effort setting instead.

**MAYA:** Then a checklist. Verification: check finished work against clear completion criteria, send specific failures back, and limit retries. Process: give the goal, the reasons, and what done looks like, and only prescribe steps when order really matters. Tools: prefer general ones like shell and SQL, and keep narrow ones only when they enforce a boundary. Multi-agent: allow delegation, don't mandate it. Resources: show real time and token limits, and keep hard limits as backstops.

**SAM:** And there's something you can run today. In Claude Code, update, then run slash doctor prompt-audit to check your CLAUDE dot M D and skills. For a custom harness on the Claude Platform, the claude-api skill has a prompt-audit and a harness-audit command. They also suggest adding a tool so unattended agents can report problems, like a missing file or a failing credential.

**MAYA:** One note: the post shows the prompt audit command two slightly different ways in two places, so check the docs if one doesn't work.

**SAM:** They tested the audits by planting eight anti-patterns in a harness. Running the audits cut cost per ticket by about twenty-three percent, and accuracy went from ninety-nine point one to ninety-nine point nine percent. They say plainly that since they planted the patterns themselves, treat it as illustrative.

**MAYA:** Caveats. Every number is from Anthropic's own small toy benchmark. The guidance is specific to recent Claude models, and they say it may not apply to every harness. And the post promotes Anthropic's own audit commands. But the method is the real gift: run your evals, remove a piece of structure, run them again, and compare score and cost.

**SAM:** Takeaway: open your system prompt or CLAUDE dot M D and look for three things. "Double-check your work" lines, capital-letter boosters, and mandatory steps or sub-agents. Remove one at a time and measure. You'll probably save money and lose nothing.

**MAYA:** Which is a great setup for post two, because "measure" only works if your measurement is reliable. Google Developers Blog, December fourteenth, "Tuning evaluation metrics to your agent's domain," by Dima Melnyk and Naveksha Sood.

**SAM:** The problem: Google's evaluation tools come with a built-in automatic grader they call an AutoRater. It works with zero setup and is fine for triage. But it writes a fresh grading rubric on every run, and it doesn't know your domain's rules. So it's noisy, and it misses things. And when you're improving an agent step by step, you need a grader that gives the same answer to the same input.

**MAYA:** Their test case is a sample travel-booking agent built with Google's Agent Development Kit. Twenty-four simulated round-trip bookings from San Diego to Seattle, covering crashes, declined cards, pay-later bookings, and clean runs. They reviewed them by hand first: nineteen had at least one failure, and five were clean.

**SAM:** Then the built-in grader. Over three back-to-back runs, it caught between thirteen and eighteen of the nineteen broken sessions. It caught all eight mid-booking crashes every time, which is the easy stuff. But there was a subtler bug where a round trip was booked as two separate flights. Seven sessions had it. Across twenty-one gradings of those seven sessions, the grader flagged it once.

**MAYA:** And the noise number is the one I'd remember. Same twenty-four sessions, graded three times with nothing changed, and seven of the twenty-four flipped their verdict at least once.

**SAM:** So if you're hill-climbing an agent with that grader, a change in score might just be the judge changing its mind.

**MAYA:** Their fix rests on four principles. One, start from a written spec of what the agent should do, and evolve it from real sessions. Two, use the simplest grader that works. Three, calibrate against labels from a domain expert. And four, register the tuned metrics as shared, read-only resources so everyone measures the same way.

**SAM:** "Simplest grader that works" is the practical one. They built four checks. Two are plain Python: did the run complete, and were the flights combined correctly. One is a model judge for payment consent, with two yes-or-no rubrics and a majority vote over three samples. And one checks for unsupported requests, with three rubrics.

**MAYA:** So rules that can be checked in code get checked in code. Only real judgment calls go to a model.

**SAM:** And the noise dropped. Across three runs, one session flipped verdict instead of seven.

**MAYA:** Then calibration, and they show the iterations, which I appreciate. Version one agreed with the expert on seventy-five of seventy-six grades, but caught only one of the two payment failures. Version two caught both, but wrongly failed two of seventeen valid sessions. Version three caught both failures and passed all seventeen valid ones. On five held-out sessions, all twenty grades matched the labels.

**SAM:** And notice how they report that. Not "ninety-eight percent agreement." They count failures caught and good sessions kept, separately. Because a judge that agrees ninety-eight percent of the time can still miss half your real bugs.

**MAYA:** Then they used the tuned metrics to improve the agent. Four prompt edits, thirteen user scenarios, three runs each. Sessions passing all four checks went from eight of thirty-eight, about twenty-one percent, to twenty-eight of thirty-nine, about seventy-two percent. One of the earlier runs hit a server error, which is why it's thirty-eight.

**SAM:** Their recommendations: move rules into code wherever you can. Report failures caught and passes kept, not raw agreement. Before you edit a metric, rerun it unchanged to measure how noisy the judge is. Keep the generic grader on live traffic as a wide net. And before you switch the judge to a new model, regrade your labeled examples.

**MAYA:** Caveats, and they list them. One itinerary, thirteen scenarios, three runs each, so per-bug results are directional. A rare payment bug didn't reproduce at all, before or after, so it stays as a regression check. It needs a Google Cloud project, and some of the tooling can't read these registered metrics yet. And it's Google testing its own sample app.

**SAM:** But nothing here is tied to Google. You can do all of it with any eval setup.

**MAYA:** Takeaway: before you trust your eval scores, grade the same runs three times with nothing changed and count how many verdicts flip. If it's more than a handful, move your rules into code checks and calibrate your judge against a few dozen expert labels, counting misses and false alarms separately.

**SAM:** Before we go, an honorable mention, also from claude dot dev on December eighth. We keep to one post per lab, but this one deserves a shout. "Our PRs doubled every forty-five days. Here's how code review kept up," by Mohamed Hegazy.

**MAYA:** Across the Claude Code CLI and the Claude apps, merged changes per week went from about three thousand one hundred in early June to about thirty-nine thousand in early November. Human review of every change stopped scaling. Some teams were rubber-stamping each other's pull requests in Slack, and others built weeks of backlog.

**SAM:** Two ideas worth stealing. First, they labeled their review evals with outcomes, not review comments: twelve months of incidents, reverts, fix-forwards, and failed canary releases. By the end of September, their AI code review caught close to eighty percent of real incidents in that eval.

**MAYA:** Second, deciding which changes need a human. A detailed decision tree had poor precision, flagging too many safe changes. What worked better was describing the product and where the risks are, and asking a model whether a change needs a human. Risky changes keep two humans. Low-risk ones need one, or, where policy allows, none.

**SAM:** By early November, ninety-six percent of changes landed with one human or fewer, and about a third with no human review. And the revert rate fell from four point nine to one point six per thousand merged changes, while monthly merges went up more than seven times.

**MAYA:** All company data, and the review tool was tuned on the same outcome data it was measured on. But it's a rare look at running code review when agents write most of the code.

**SAM:** Let's wrap up. This week: strip out harness structure your model no longer needs, measure every removal, and make sure your grader is stable and calibrated before you trust what it tells you.

**MAYA:** All three posts are linked in the show notes. Lab Notes is back next Tuesday.

**SAM:** See you then.

## Sources

- [Anthropic: Unhobbling agent harnesses (Dec 8)](https://claude.dev/blog/unhobbling-agent-harnesses/)
- [Google Developers Blog: Tuning evaluation metrics to your agent's domain (Dec 14)](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)
- [Anthropic: Our PRs doubled every 45 days. Here's how code review kept up. (Dec 8)](https://claude.dev/blog/our-prs-doubled-every-45-days/)
