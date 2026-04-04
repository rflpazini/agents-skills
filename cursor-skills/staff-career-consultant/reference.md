# Staff Engineer Reference Guide

Detailed frameworks, anti-patterns, and actionable playbooks for the Senior → Staff transition. Draws from *The Staff Engineer's Path* (Reilly) for organizational leadership and *The Pragmatic Programmer* (Hunt & Thomas) for craft, judgment, and career ownership.

---

## Anti-Patterns: What to STOP Doing

### 1. The Lone Hero
**Behavior**: Taking on the hardest problems solo, writing all the code, being the only one who understands the system.
**Why it hurts**: You're capping impact at 1x. Staff is about multiplying. If you're the bottleneck, you're failing at staff-level thinking.
**Pragmatic lens**: DRY applies to knowledge, not just code. If only you hold it, the system is fragile. Orthogonality demands independent, self-contained components — including people.
**Fix**: Delegate, document, pair. If you get hit by a bus, does the project survive?

### 2. The Snacker
**Behavior**: Filling your time with small, easy wins — quick bug fixes, minor refactors, small PRs that feel productive.
**Why it hurts**: You're optimizing for activity, not impact. No one gets promoted to staff for volume of small PRs.
**Pragmatic lens**: "Think! About Your Work." Turn off autopilot. Constantly critique what you're spending time on.
**Fix**: Audit your last month. What % of your work required only you? What % moved an org-level needle?

### 3. The Preener
**Behavior**: Chasing high-visibility but low-impact work — flashy demos, conference talks about trivial features, showy rewrites.
**Why it hurts**: Decision-makers eventually see through it. Credibility is built on substance.
**Pragmatic lens**: "Do What Works, Not What's Fashionable." Substance over spectacle.
**Fix**: Match visibility to impact. High-visibility AND high-impact is the sweet spot.

### 4. The Glue Trap
**Behavior**: Spending 80%+ of time on coordination, docs, onboarding, roadmaps — all essential but uncredited work.
**Why it hurts**: Performance reviews reward technical artifacts. Glue work keeps teams running but rarely gets promoted.
**Pragmatic lens**: "Sign Your Work" — ensure your contributions are visible and credited. Glue without attribution is invisible labor.
**Fix**: Cap glue work at 30-40% of your time. Make it visible. Pair it with technical leadership artifacts.

### 5. The Gatekeeper
**Behavior**: Inserting yourself into every decision, blocking PRs for style nitpicks, requiring your approval on everything.
**Why it hurts**: You're not leveling up anyone. You're creating dependency and resentment.
**Pragmatic lens**: "Provide Options, Don't Make Lame Excuses." Teach the principles, don't enforce the minutiae.
**Fix**: Write guidelines instead of reviewing everything. Trust your team. Only intervene on architectural decisions.

### 6. The Perfectionist
**Behavior**: Spending months on the "right" solution. Over-engineering. Can't ship until it's perfect.
**Why it hurts**: Staff engineers ship. Iterating beats perfecting.
**Pragmatic lens**: "Good Enough Software" — involve stakeholders in defining quality. "You Can't Write Perfect Software" — accept imperfection and design for it. But also: "Sign Your Work" — take pride, don't ship garbage.
**Fix**: Set time-boxes. Ship V1. Get feedback. Iterate. The balance is pragmatic quality, not perfection or negligence.

### 7. The Invisible Expert
**Behavior**: Deep technical knowledge but no one outside your team knows. You don't write, don't present, don't share.
**Why it hurts**: Staff requires organizational visibility. If VPs don't know your name, you won't get promoted.
**Pragmatic lens**: "It's Both What You Say and the Way You Say It." Great ideas are worthless without effective communication. "English is Just Another Programming Language" — treat your docs and presentations with the same rigor as code.
**Fix**: Write design docs. Present at engineering all-hands. Send status updates to leadership.

### 8. The Scope Avoider
**Behavior**: Staying comfortable in your team's scope. Not reaching across team boundaries. Avoiding ambiguity.
**Why it hurts**: Staff-level work IS cross-team, IS ambiguous. Staying in comfort zone = staying senior.
**Pragmatic lens**: "You Have Agency." It's your career. Don't wait for someone to hand you cross-team work.
**Fix**: Volunteer for cross-team initiatives. Own problems that span boundaries.

### 9. The Title Chaser
**Behavior**: Optimizing for promotion signals instead of genuine impact. Gaming metrics instead of solving real problems.
**Why it hurts**: Experienced leaders can tell. Even if you get the title, you'll struggle to perform at the level.
**Pragmatic lens**: "Don't Program by Coincidence" — don't game your career by coincidence either. Be deliberate about impact, and the recognition follows.
**Fix**: Focus on doing staff-level work first. The title follows the impact.

### 10. The Hype Follower
**Behavior**: Proposing rewrites to the latest framework, pushing new tech because it's trending, evaluating tools by blog post popularity.
**Why it hurts**: Staff engineers make tech choices grounded in evidence and org fit. Hype-driven decisions erode trust.
**Pragmatic lens**: "Forgo Following Fads" — choose architectures based on fundamentals, not fashion. "Critically Analyze What You Read and Hear."
**Fix**: Evaluate every tech decision against: Does it solve our problem? Is it maintainable by our team? What's the migration cost? What evidence exists beyond marketing?

---

## Playbooks: What TO Do

### Playbook 1: Building Technical Vision (Big-Picture Thinking)

**Timeline**: 4-8 weeks for a solid vision doc

1. **Understand the business** — Talk to PMs, read quarterly reports, understand revenue drivers
2. **Map current architecture** — Draw how systems actually work, not how they're supposed to work (gemba). "Don't Program by Coincidence" — understand what you have before proposing what's next
3. **Identify pain points** — Where does the architecture constrain the business? What breaks at 10x scale?
4. **Design for change** — Apply ETC: favor reversible decisions, orthogonal components, explicit boundaries. "There Are No Final Decisions" — build optionality into the vision
5. **Draft the vision** — 2-3 year direction tied to business outcomes. "Good Enough Software" — vision with pragmatic milestones, not a utopian end state
6. **Nemawashi** — Share drafts 1:1 with stakeholders before the big meeting
7. **Publish and iterate** — Vision docs are living documents, not stone tablets

**Vision doc structure**:
- Current state and limitations (be honest — credibility starts here)
- Business context and constraints
- Proposed future state with diagrams
- Milestones with incremental business value (each milestone delivers something)
- Risks, trade-offs, and alternatives considered
- Explicit assumptions and contracts (what we're betting on, what invalidates the plan)

### Playbook 2: Leading a Big Cross-Team Project (Execution)

**What makes these hard**: Not technology. Ambiguity, unclear direction, complicated humans, legacy systems.

1. **Clarify the problem** — Write a 1-pager that non-engineers can understand. "Programmers Help People Understand What They Want"
2. **Map stakeholders** — Who cares, who blocks, who decides, who does the work
3. **Fire a tracer bullet** — Before building everything, build one thin vertical slice end-to-end across teams. Validate assumptions with real code, not slides. "Tracer Bullets let you home in on your target"
4. **Build alignment** — Nemawashi each stakeholder group. "Provide Options, Don't Make Lame Excuses" — bring 2-3 approaches with trade-offs
5. **Create the RFC** — Specific design. "Wrong is better than vague." Every verb has a subject. "Design with Contracts" — explicit pre/post conditions
6. **Define milestones** — Incremental deliverables. "Take Small Steps — Always." Each step delivers and teaches
7. **Communicate relentlessly** — Weekly updates, clear status, no surprises. "It's Both What You Say and the Way You Say It"
8. **Navigate obstacles** — Political, technical, organizational. This is where you earn staff credibility
9. **Ship and retro** — Deliver. Then capture lessons. "Refactor Early, Refactor Often" — apply to process too

### Playbook 3: Leveling Up Your Orbit (Leveling Up)

1. **Fix broken windows** — "Don't Live with Broken Windows." When you see quality decay, fix it or raise it. The standard you walk past is the standard you accept
2. **Mentor** — Teach the *why* behind practices. DRY, ETC, orthogonality aren't rules to memorize — they're thinking tools
3. **Sponsor** — Actively advocate for people in rooms they're not in. Give opportunities, not just advice
4. **Raise the bar** — Improve code review culture, testing practices, design doc quality. "Testing Is Not About Finding Bugs" — tests are design feedback. Teach this
5. **Build documentation in** — "Documentation created separately from code is less likely to be correct and up to date." Make docs part of definition-of-done
6. **Create leverage** — Write guides, build tools, establish patterns that help everyone move faster. "Make It Easy to Reuse"
7. **Model behavior** — "Care About Your Craft." How you act sets the standard. "Sign Your Work" — take visible pride in quality

### Playbook 4: Building Social Capital

Social capital works like a bank account:

| Deposits | Withdrawals |
|----------|-------------|
| Quick, thorough code reviews | Asking teams to change their roadmap for your project |
| Helping debug production issues | Pushing back on technical decisions |
| Sharing useful documentation | Requesting resources or approvals |
| Mentoring someone to a promotion | Proposing org-wide changes |
| Delivering on commitments | Saying "no" to requests |

**Rule**: Always maintain a positive balance. Never make a big withdrawal without prior deposits.

### Playbook 5: Writing Effective RFCs

**RFC structure (from Tanya Reilly)**:
- **Status**: Draft / In Review / Accepted / Rejected
- **Author & date**
- **Goals**: The problem to solve (no implementation details)
- **Background**: Context needed to evaluate (optional)
- **Design**: How you'll achieve the goal — APIs, diagrams, data models, dependencies
- **Contracts & assumptions**: Explicit pre/post conditions, what we're assuming won't change, failure modes
- **Security/privacy/compliance**: Data handling and protection
- **Alternatives considered**: Why this approach over others
- **Open questions**: What you don't know yet

**Craft principles for RFCs**:
- Be specific about every verb and who performs actions. Avoid passive voice
- Apply ETC: will this design be easy to change when requirements shift?
- Apply orthogonality: are components independent? Can teams work on them in parallel?
- Apply reversibility: which decisions can be reversed later? Which are one-way doors?
- "Build Documentation In" — the RFC IS the documentation. Keep it alive

### Playbook 6: Investing in Your Knowledge Portfolio

Your knowledge is an expiring asset. Treat it like a financial portfolio:

1. **Invest regularly** — Schedule learning weekly. "If you don't schedule it, it's not going to happen"
2. **Diversify** — Learn across domains: new language, management concepts, adjacent tech, business fundamentals
3. **Balance risk** — Mix stable fundamentals (algorithms, systems design, communication) with cutting-edge exploration
4. **Review and rebalance** — Quarterly: what new did I learn? What's becoming obsolete? What gaps remain?
5. **Critically analyze** — "Don't be swayed by vendors, media hype, or dogma." Evaluate everything against your org's context

---

## Pragmatic Staff Bridge

How Pragmatic Programmer principles map to Staff Engineer behaviors:

| PP Principle | Staff Pillar | Staff Behavior |
|-------------|-------------|----------------|
| Care about your craft | Leveling Up | Sets and models engineering standards in reviews, design, and ops |
| Think! About your work | Execution | Reflective prioritization; avoids snacking/preening on autopilot |
| You have agency | Execution | Drives cross-boundary problems without waiting for perfect mandate |
| Provide options, not excuses | Execution | RFCs list alternatives; updates lead with choices, not blockers |
| Don't live with broken windows | Leveling Up | Stops normalization of quality decay across teams |
| Be a catalyst for change | Big-Picture + Leveling Up | Prototypes direction; pulls others in (nemawashi + stone soup) |
| Remember the big picture | Big-Picture | Ties local work to 2-3 year direction; avoids local optimization |
| Good enough software | Big-Picture + Execution | Ships with explicit trade-offs; aligns with business risk appetite |
| Invest in knowledge portfolio | Leveling Up (Skills gauge) | Sustainable learning habit; evaluates tech critically |
| English is a programming language | All three | RFCs, ADRs, runbooks treated with code-level rigor and precision |
| ETC (Easier to Change) | Big-Picture | Architectures favor evolvability; boundaries reduce coupling |
| DRY | Leveling Up | Shared patterns and knowledge; eliminates hero dependency |
| Orthogonality | Big-Picture + Execution | Clear system/team boundaries; changes stay local |
| Reversibility | Big-Picture | Decisions reversible until last responsible moment; optionality |
| Forgo following fads | Big-Picture | Tech strategy grounded in fundamentals and org fit |
| Tracer bullets | Execution | First milestone is a thin end-to-end slice across teams |
| You can't write perfect software | Execution | Designs for failure; error budgets; observability; honest risk docs |
| Design with contracts | Execution | Explicit APIs, SLOs, preconditions in designs |
| Don't program by coincidence | Execution | Deliberate experiments; root-cause culture |
| Refactor early, refactor often | Execution | Keeps cross-team change cheap; models continuous improvement |
| Testing is not about finding bugs | Leveling Up | Tests shape APIs and design; teaches this to others |
| Delight users | Big-Picture | Outcomes framed in user/customer impact, not only internal metrics |
| Sign your work | Leveling Up | Accountability and pride; brag doc; visible ownership |
| First, do no harm | Gauges (QoL + Ethics) | Pushes back on harmful shortcuts; sustainable career |
| It's your life / have fun | Gauges (QoL) | Work fuels life; celebrates wins; builds joyful culture |

---

## Frameworks Quick Reference

### Deciding What to Work On

Ask yourself:
1. Does this require someone at my level? (If a mid-level can do it, let them grow by doing it)
2. Does it move an org-level metric? (If it only helps your team, it's senior-level scope)
3. Will leadership notice? (Not for vanity — for impact visibility)
4. Does it build or drain my Five Gauges?
5. Am I the best person for this? (Not "can I do it" but "should I do it")
6. Am I following fads or fundamentals? (Would I recommend this tech in 3 years?)

### The Staff Engineer Weekly Check

Every week, assess:
- [ ] Did I work on something that spans beyond my team?
- [ ] Did I write or review a document that shapes technical direction?
- [ ] Did I help someone else grow or succeed?
- [ ] Did I say "no" to at least one thing that wasn't the best use of my time?
- [ ] Do decision-makers know what I'm working on and why it matters?
- [ ] Did I invest in learning something new this week?
- [ ] Did I fix a broken window or let one pass?

### Influence Without Authority Toolkit

| Technique | When to Use |
|-----------|-------------|
| **Nemawashi** | Before any group decision or proposal |
| **Design docs/RFCs** | When aligning multiple teams on direction |
| **Tracer bullets** | When reducing ambiguity on cross-team projects |
| **Office hours** | When teams need ad-hoc access to expertise |
| **Tech talks** | When broadcasting knowledge or building credibility |
| **1:1 relationships** | Always (especially with peer staff/principals and key managers) |
| **Code review** | When teaching and raising standards organically |
| **Writing** | When scaling influence beyond meeting rooms |
| **Stone soup** | When catalyzing change through small, visible wins |

### Promotion Readiness Signals

You're likely ready for Staff when:
- VPs can describe your impact without prompting
- Teams outside yours seek your input on technical decisions
- You've driven at least one cross-team initiative from inception to completion
- You've written a technical vision or strategy doc that changed org direction
- Engineers you've mentored/sponsored have grown visibly
- You can navigate org politics to unblock projects without escalating
- You have a network of relationships across the engineering org
- Peers trust your technical judgment on trade-offs and design

You're NOT ready when:
- Your impact story requires explaining your team's context
- You haven't worked on anything that touched multiple teams
- Leadership doesn't know your name
- You've never written a design doc read by people outside your team
- You can't articulate your org's technical direction for the next 2 years
- You follow tech trends instead of evaluating them critically

---

## Recommended Reading

### The Staff Engineer's Path — Chapter Order
1. Ch 1: "What Would You Say You Do Here?" — Understand the role
2. Ch 2: "Three Maps" — Orient yourself in the org
3. Ch 4: "Finite Time" — Choose work wisely
4. Ch 3: "Creating the Big Picture" — Build technical vision
5. Ch 5: "Leading Big Projects" — Execute at scale
6. Ch 8: "Good Influence at Scale" — Level up your orbit
7. Ch 9: "What's Next?" — Plan long-term trajectory

### The Pragmatic Programmer — Key Themes to Revisit
- Ch 1: Pragmatic Philosophy — Agency, broken windows, catalyst, big picture, good enough
- Ch 2: Pragmatic Approach — ETC, DRY, orthogonality, reversibility, tracer bullets
- Ch 4: Pragmatic Paranoia — Contracts, crash early, can't write perfect software
- Ch 7: While You Are Coding — Don't program by coincidence, refactoring, testing as design
- Ch 8: Before the Project — Requirements through feedback, find the box
- Ch 9: Pragmatic Projects — Teams, automation, delight users, sign your work

### Complementary
- Will Larson's staffeng.com — Archetypes and stories
- Tanya Reilly's "Being Glue" talk — Understanding invisible work
- Your company's actual career ladder — Map these frameworks to your org's language
