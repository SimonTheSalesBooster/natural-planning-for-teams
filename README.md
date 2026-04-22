# Natural Planning for Teams

**Turn any fuzzy project into a recording-ready plan in under 12 minutes.** An AI skill for Claude Code, Cursor, and any agent runtime that implements David Allen and Ed Lamont's Natural Planning Model with timing discipline built in.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/works_with-Claude_Code-orange)](https://claude.com/claude-code)
[![Strategy Sprints](https://img.shields.io/badge/built_by-Strategy_Sprints-red)](https://strategysprints.com)

---

## What this is

A drop-in skill that applies the **Natural Planning Model** to any project, decision, offer, initiative, or team meeting. Six timed stages. Eleven minutes total. Produces a structured plan you can execute from.

The model:

| Stage | Time | What happens |
|-------|------|--------------|
| **Purpose** | 45 seconds | Why this matters. The real reason, not the PR one. |
| **Principles** | 45 seconds | Standards and filters. What will we not compromise? |
| **Vision** | 2.5 minutes | What "wildly successful" looks, sounds, and feels like. |
| **Brainstorm** | 3 minutes | Every option, no filter. Count pools, not names. |
| **Organize** | 4 minutes | Cluster, sequence, allocate. Where teams lose integrity. |
| **Next Actions** | 1 minute | First physical move, owned, dated. |

The clock is the discipline. The timings keep each stage from cannibalizing the next.

---

## Why Natural Planning beats every "planning meeting" you have ever sat in

Most team planning is a generic brainstorm wearing a suit. Someone talks about vision, someone else rabbit-holes on tactics, someone lists tasks, the meeting ends without a single owned next action. Nothing ships.

Natural Planning works because:

- **The clock is the model.** Three minutes for Brainstorm is not arbitrary. It is the specific amount of time that forces you to count pools instead of listing every individual idea.
- **Next Actions has one minute on purpose.** If it takes longer than that, Organize was weak. The timing is a diagnostic.
- **Purpose and Principles come first, always.** Skipping them is why teams argue about *how* when they never agreed on *why*.
- **Vision is sensory.** A number is not a vision. "Fifteen contracts signed on a Monday morning call, cameras on, everyone naming the first client they will run through the sprint" — that is a vision.

---

## Who this is for

- **Founders** running multiple initiatives who need a fast planning pass that does not eat the whole afternoon.
- **Sales and GTM teams** who need a repeatable way to plan a quarter, a campaign, a pipeline reset.
- **Team leads** who want their weekly team meeting to end with shipped next actions, not a slack thread.
- **Consultants and coaches** who want to install a planning system in client organizations.
- **Agent operators** building AI workflows that need a disciplined planning step before execution.

If you work in sales acceleration, B2B growth, revenue operations, product planning, or any environment where good thinking has to compress into small windows, this skill is for you.

---

## Install

### Claude Code

1. Clone this repo into your Claude Code commands directory:

    ```bash
    cd ~/.claude/commands
    ln -s ~/code/natural-planning-for-teams/SKILL.md natural-planning.md
    ```

    Or copy directly:

    ```bash
    cp ~/code/natural-planning-for-teams/SKILL.md ~/.claude/commands/natural-planning.md
    ```

2. Invoke in any Claude Code session:

    ```
    /natural-planning Fill 15 certification seats by June 30
    ```

### Cursor, Windsurf, and other agent runtimes

Copy `SKILL.md` into the runtime's prompt-library or custom-skills directory. The file is plain markdown and agent-agnostic.

### Weekly cadence (optional)

Schedule it to run on Mondays against your top active projects. See [`schedule/` examples](./schedule) for a sample launchd plist and a cron entry.

---

## How to run it

### On a single project

```
/natural-planning Rebuild the pricing page for the flagship offer
```

The skill walks the six stages in order, honoring the timings, and produces a structured plan you can execute from.

### On your weekly backlog

```
/natural-planning --scan
```

The skill reads your top 3-5 active projects from whatever backlog you configure (Notion, Obsidian, a plain markdown file) and runs the model against each one.

### On a decision

```
/natural-planning Should we launch a certification track in Q3?
```

Even a yes/no decision benefits from the six stages. Purpose and Principles surface the constraints; Vision forces you to imagine the win; Organize and Next Actions make the decision executable.

---

## Example output

See [`examples/`](./examples) for a full applied exercise: fifteen certification seats closed in nine weeks, each stage honored, every timing respected.

A typical output looks like:

```markdown
## PURPOSE (0:45)
Certification is the only way the methodology outlives the founder.
Revenue is not the point. Sovereignty is.

## PRINCIPLES (0:45)
- Only pros who already teach
- Zero cold sells. Raised hands only.
- Price is a filter, not a negotiation.

## VISION (2:30)
June 30: 15 contracts signed. Each new cert posts "I just got certified"
within 48h. First cohort meets on Zoom, cameras on, 15 people each
naming one client they will sprint in 30 days. The feeling is quiet.
Like the cohort filled itself.

## BRAINSTORM (3:00)
12 pools: community members, workshop alumni, past 1:1 clients,
podcast guest network, inbound newsletter signups, ...

## ORGANIZE (4:00)
Table: Pool | Plausible yield | Window | Owner
- Community members: 5-8 | Weeks 1-4 | Sales lead
- Workshop alumni: 3-5 | Weeks 1-4 | Sales lead
- ...
Double-count rule: need 15 closes → pipeline = 30 conversations.

## NEXT ACTIONS (1:00)
1. Today — Sales lead drafts 8 invites to community members
2. Thursday — Sales lead scans workshop attendee list
3. Friday — 13 invites in inbox for Simon's review
4. Weekly Monday — Pipeline report in team channel
```

---

## FAQ

**Is this an official David Allen Company skill?**
No. This is an independent operational wrapper around the Natural Planning Model. Full credit to David Allen and Ed Lamont. Buy their book [*Team: Getting Things Done with Others*](https://www.amazon.com/Team-Getting-Things-Done-Others/) — it is the source material.

**Why AI?**
Because the discipline is hard to hold alone. An AI agent running the timings keeps you honest. Purpose does not get 20 minutes when the clock says 45 seconds.

**Does this replace a human facilitator?**
No. It replaces the reason most teams do not plan at all: the meeting takes too long, no one remembers the output, nothing ships. With this skill the planning pass is 11 minutes and produces a written artifact by default.

**Can I modify it for my team's context?**
Yes. The skill file is MIT-licensed. Fork, adapt, add your own section templates. If you build something useful, open a PR.

---

## Related search terms

Natural Planning Model · GTD for teams · Natural Planning for Teams · David Allen team planning · Ed Lamont · Getting Things Done team workflow · AI team planning · Claude Code skills · Claude agent skills · team planning framework · project planning AI · sprint planning agent · agile planning alternative · weekly team planning · strategic planning framework · how to plan a project · project kickoff framework · founder planning system · B2B sales planning · revenue operations planning · Strategy Sprints methodology

---

## Who built this

[Strategy Sprints](https://strategysprints.com) — a sales acceleration consultancy working with B2B founders in 70 countries. We install sales systems that generate predictable revenue without adding headcount.

**Other things we do:**

- [The Sales Show](https://www.youtube.com/@strategysprints) — weekly podcast and YouTube show on B2B sales acceleration, AI-native GTM, and the future of sales.
- [Sprint Club](https://strategysprints.com/sprintclub) — a paid community for founders running B2B companies. $49/month. Weekly office hours, 47 AI skills, peer network.
- [Jetpack Series 2026](https://strategysprints.com/jetpack) — nine-month curriculum on installing AI agents into your revenue engine. Monthly cohort workshops.
- [Strategy Sprints Certification](https://strategysprints.com/certification) — for consultants and coaches who want to license and teach the methodology.
- [Book a discovery call](https://calendly.com/strategysprint/discovery-call) — 90-day sales sprint, executive-direct, for founders doing $1M-$50M.

Founder: [Simon Severino](https://linkedin.com/in/simonseverino). Author of *Strategy Sprints* (Kogan Page) and *Time Freedom* (with Jay Abraham).

---

## License

MIT. See [LICENSE](LICENSE). Natural Planning Model is David Allen's original work — the framework itself is attributed to him and Ed Lamont. This skill is an operational wrapper that applies the model with timing discipline built in.

---

## Contributing

PRs welcome. Specifically looking for:

- Example applications (industry-specific, role-specific)
- Translations of the skill file (German, Spanish, French)
- Integrations with task managers (Notion templates, ClickUp workflows, Linear hooks)
- Cadence templates (weekly, monthly, quarterly)

Open an issue or ping [@SimonTheSalesBooster](https://github.com/SimonTheSalesBooster) on GitHub.
