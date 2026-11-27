---
summary: How to research an idea, run a spike, and record the decision.
read_when:
  - You start research on a new or existing idea.
  - You plan, run, or report a spike or experiment.
  - You write a brief for a research agent.
---

# Research and spike procedure

This procedure takes an idea from a first note to a decision: build, hold, or stop. Each stage answers one question as cheaply as it can be answered. Stopping with a clear reason is a good result too.

Status values come from the [lifecycle](../README.md#lifecycle). This document covers the work while a project is in `idea` or `research`. "The owner" is the person who runs this incubator.

## Principles

Write the question down before you collect evidence, and phrase it so that a number or a plain yes or no settles it.

Don't spend money until the free checks pass. Desk research costs nothing and a CPU run costs little. GPU time and paid APIs cost real money, and so does the owner's time.

Set the decision rule before the run, since a rule written after the result isn't a rule. Once more reading stops changing the decision, run the spike: the next thing a project needs is a number, not another document.

Compare every result with its noise, whether that's the seed spread or the sample size. Report a result inside the noise as unresolved.

Stop early. A project that stops with a reason in its decision log is finished, not failed.

Keep the process small. One reviewer looks at each plan or gate, and extra rounds happen only when the owner asks for them. Don't build a harness or a shared tool unless the owner agrees that it solves a named problem.

## Stages

| Stage | Question | Cost | Output |
|---|---|---|---|
| 1. Capture | Is the problem worth a look? | Minutes | `README.md` from `_template/` |
| 2. Desk research | What exists, and who needs it? | No spend | `research.md`, `demand-check.md` |
| 3. Pre-flight | Can anything block us? | No spend | `preflight.md` |
| 4. Spike | Does the cheapest test of the core idea work? | Capped | `spike/`, result in `README.md` |
| 5. Gate | Does the full result beat the comparator? | Approved budget | `gate.md`, result in `README.md` |
| 6. Decision | Build, hold, or stop? | None | Decision log, `status` |

Work through the stages in order. You can skip one when its question already has an answer, but record why in the decision log. Stage 5 only applies when the project will publish a model, or a claim that it beats something.

End each stage with a verdict and a line in the decision log.

## 1. Capture

Copy the template with `cp -R _template <project>` and fill in the first three sections of the README, a few sentences each. Then list the open questions. "Is there demand?" is a weak question. "Do more than 10,000 people a month download the incumbent model?" is a strong one, because a number answers it.

## 2. Desk research

Write `<project>/research.md` with these sections:

1. **Scope:** the date and the exact question.
2. **Prior art:** a table with the work, year, method, data, result, and source.
3. **State of the art:** the best numbers today, each with its source.
4. **What users can use today:** existing tools and products, and where they fall short.
5. **Gaps:** where the current options are weak, with evidence.
6. **Recommendation:** build, hold, or stop, and the next question.

If the project only matters when people use the output, also write `<project>/demand-check.md`. Its first line is the question and its second is the proposed verdict. Below that, list numbered findings that each carry a figure: downloads with their window and date, install counts, issue threads, competitor releases.

Name the route to the user too. That's the library or app through which someone actually gets the result. A gap without a route isn't a gap.

## 3. Pre-flight

Look for blockers before any money is spent.

1. Write the pass bar in the project README before you check anything. Two to four items is enough, each a yes-or-no question, usually about a licence or a data source.
2. Check each item against primary sources.
3. Record the result in `<project>/preflight.md`. It opens with a verdict line (PASS, FAIL, or OPEN), then a table of items with their verdicts and evidence. Corrections to the README and the risks you found come after the table.
4. Ask one independent reviewer, a different model or a colleague, to read the report and check the primary sources.
5. Add the reviewer's verdict and points to `preflight.md`, with their name and the date. Close with your reconciled verdict.

## 4. Spike

A spike is throwaway code that answers one question.

### Plan

Before the first run, add an experiment plan to the project README:

```markdown
## First experiment plan

Hypothesis: <one sentence with a number>.

1. <Step.>
2. <Step.>

Decision rule:

- <Result range>: <next step>.
- <Result range>: make one change, then decide again.
- <Result range>: stop, and record why.

Expected effect: <size>, against a noise of <size>.
Cost cap: <cash> and <time>. Owner steps: <none, or a list>.
```

### Code

All code lives in `<project>/spike/`. When a project has more than one spike question, each question gets its own folder, `spike/<question>/`. Name scripts after what they do, such as `fetch_data.py` or `score_runs.py`.

Add a `README.md` to the spike folder with the question and numbered run steps. Mark every step that costs money or calls a paid API.

Downloaded data stays in `spike/data/` and out of Git. Results go in `spike/results/` as JSON or TSV. Each result file records what produced it: the data revisions or hashes, the code commit, the model and comparator revisions, and the seeds.

To keep a spike repeatable:

- Fix the seeds.
- When an evaluation set must not change, list its items with SHA-256 sums in `<project>/manifests/`.
- Give each script that spends money a `--dry-run` flag that prints the size and the cost estimate.
- List several runs in a table in the spike README, with each run's result files and what changed.

### Result

After the run, add the result to the project README:

```markdown
## First experiment result

Run on <date> on <hardware>. Cash cost: <amount>. Time: <hours>.
Code: [`spike/`](spike/). Result file: [`spike/results/<file>`](spike/results/<file>).

<Table of numbers.>

Reading:

- <The result against the decision rule.>
- <The noise. A result inside the noise is unresolved.>

Setup:

- <Data, model, and settings.>

Changes from the plan:

- <What changed, and why.>
```

Then follow the decision rule as written. Don't change it after you've seen the result.

## 5. Gate

Before any public model or public claim, write a gate in `<project>/gate.md` and keep it to one page. It states:

1. The evaluation set and its licence, with a development split and a test split.
2. A comparator that you run on the same data.
3. One or two pass criteria. Everything else gets reported but doesn't gate.
4. The drop-in check: the result loads in the tool that users already run.
5. Seeds.

Choose checkpoints and settings on development data only, and run the test set once for each release candidate. A gate changes only through a new version, written before any test result exists. If the result misses the gate, there's no release.

## 6. Decision

1. Add a dated line to the decision log with the decision and the reason.
2. Update `status` in the README frontmatter.
3. To stop, set `status: abandoned` and record why.
4. To build, write `plan.md` and set `status: planned`. When the project needs its own repository, use the spin-out procedure in the [README](../README.md#spin-out-a-project).

## Evidence rules

Work from primary sources such as papers and licence files. Summaries and blog posts don't count.

Every number needs a date and a source. Give download counts their window too, such as "30 days to 2026-11-25". If you didn't check a claim against a primary source, mark it "unverified".

Record the licence of everything you use or propose, and flag non-commercial (NC) and no-derivatives (ND) terms. Quote the exact words of any licence or statement that decides an item.

Keep raw evidence and scratch files outside the repository. Commit only what a reader needs to check a claim.

## Briefs for research agents

When an agent will work for hours without the owner, give it a brief. Save the brief word for word as `<project>/brief.md`, and cover these points in it:

1. Its goal, and what failure looks like for the people who use the result.
2. What's already known, with numbers and dates for the agent to check.
3. Its phases and where each one stops. After a research phase that spends nothing, the agent makes a recommendation and waits for the owner's yes.
4. Hard constraints, such as licences and budget.
5. What the agent may do without asking, and what needs the owner's yes.
6. How to report. The agent leads with the result and checks each claim against a tool result before it reports it. It also marks what's unverified and keeps a status file with its current position.

For a large literature review, put the brief and one note per question in `<project>/research_notes/<topic>/`, with the brief's file name starting `00_`. Put the final report in `<project>/reports/<topic>.md`.

## Approvals

Get the owner's yes before you spend more than the cost cap or create a repository. The same goes for making anything public, and for posting anywhere or contacting people outside this repository.
