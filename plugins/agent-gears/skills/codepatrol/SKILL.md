---
name: codepatrol
description: >-
  Run a security investigation of a repository, area by area. Based on a target list
  and a checklist of security perspectives, pick an uninvestigated area, investigate
  it, and write a report to `.dev/codepatrol/`. Designed for long-running work across
  multiple sessions: it checks the current state and continues where the last session
  left off. Use when the user says "run codepatrol", "continue the security
  investigation", or "security-audit this area".
argument-hint: "[update the target list]"
---

# Security investigation procedure

Investigate the repository's source code area by area from a security perspective and
write a report per area. The work is expected to span multiple sessions: on every run,
check the current state and continue from there.

## File layout

```
{directory containing this SKILL.md}/
  SKILL.md               ← this procedure
  CHECKLIST.md           ← generic checklist of perspectives (master copy)
  REPORT-TEMPLATE.md     ← report template
  checklist-vs-report.md ← responsibility boundary between checklist and report
                           (what to write where; referenced by steps 2/4/5)

.dev/codepatrol/
  checklist.md         ← working copy of the checklist (generated from CHECKLIST.md,
                         customized to the repository)
  targets.md           ← investigation target list (auto-generated, hand-editable)
  {area}.md            ← per-area investigation report
```

## Steps

### Step 1: Check the state

Check the existence of:

1. the `.dev/codepatrol/` directory
2. `.dev/codepatrol/targets.md` (investigation target list)
3. `.dev/codepatrol/checklist.md` (working copy of the checklist)

### Step 2: Initial setup

If the user asked to investigate specific areas and targets.md or checklist.md is
missing, do not generate the missing file for that request alone: both cover the whole
repository, and a named area does not need them. Investigate from the paths the user
named, apply [CHECKLIST.md](CHECKLIST.md) directly where the working copy is missing,
and name the report as in "Report names and progress" below. Generate the missing files
as below when the user asks for them or for an investigation not limited to named areas.

#### If targets.md is missing, or the user said "update the target list"

Scan the server-side entry points and auto-generate the target list. Auto-detection is
limited to the server side; if client/config/infra areas are needed, the user adds them
to targets.md by hand.

Run with the Bash tool to get metadata:

```
git rev-parse --short HEAD
```

Then survey the repository layout to detect investigation areas:

1. Grasp the framework and the location of server-side code from package.json,
   Gemfile, go.mod, etc.
2. Enumerate the server-side entry points, i.e. the places that accept external input.
   Only what actually exists in the repository:
   - HTTP routing and the controllers/handlers it references
   - handlers for realtime communication such as WebSocket
   - cross-cutting middleware/filters: authentication, authorization, CSRF, rate
     limiting, etc.
   - other external-input entrances not covered above: webhook receivers, batch/jobs,
     etc.

Write the detected areas to `.dev/codepatrol/targets.md`. Format:

```markdown
# Codepatrol Investigation Targets

Generated at: {YYYY-MM-DD HH:mm:ss}
Source commit: {short hash}

Each H2 heading is an investigation area name. The name becomes the report name as-is.
To add/split/merge areas, edit this file by hand.

## {area}

{path of the target directory/files}
{list of the main files}
```

**Area grouping guidelines:**

- A directory holding controllers/handlers is in principle 1 directory = 1 area.
- Single-file controllers may be grouped with related ones.
- Cross-cutting middleware/filters (auth etc.) form 1 area.
- Realtime communication such as WebSocket forms 1 area.
- Area names become part of file names, so keep them to alphanumerics, hyphens, and
  underscores — no path separators or spaces. Do not use `targets` or `checklist`.

**Report names and progress:**
Step 3 judges progress by report names, so a report named after an area means the whole
area was investigated. Name a report after a targets.md area only when it covers exactly
that area; give a report of any other scope a name that no H2 heading or other report
uses. When adding H2 headings to targets.md, reuse an existing report's name only for
the area that report covers exactly.

**When updating targets.md:**
If targets.md already exists, read it with the Read tool and compare with the new scan.

- Keep existing H2 headings (area names). Do not destroy the user's manual
  splits/merges.
- The prose under an existing H2 heading may be refreshed from the scan.
- Append newly detected areas as H2 headings at the end.
- Do not delete areas that no longer match the scan (deleted directories etc.); leave
  them for the user to remove.

#### If checklist.md is missing

[CHECKLIST.md](CHECKLIST.md) in the same directory as this SKILL.md is a generic,
repository-independent checklist. Do not copy it as-is; generate a working copy
customized to the repository:

1. Read [CHECKLIST.md](CHECKLIST.md) with the Read tool.
2. Survey the repository's security mechanisms: the concrete names of authorization
   middleware and the role hierarchy, the tenant boundary unit (project/team/org
   etc.), the authentication/session scheme, the template engine and client-side
   rendering scheme, the DB access layer, file storage, places that send outbound
   requests, the rate-limit implementation, and business logic such as billing.
   - The purpose of this survey is to fill concrete names into the perspectives, not
     to find vulnerabilities (that is step 4). Do not dig deep into individual
     implementations.
   - Use existing area reports (`.dev/codepatrol/{area}.md`) as a source if present.
3. Customize each perspective from the survey and write
   `.dev/codepatrol/checklist.md` with the Write tool:
   - Record `Source commit: {output of git rev-parse --short HEAD}` at the top, so it
     is diagnosable which point in time the survey reflects.
   - Summarize the surveyed mechanisms at the top as a "security mechanisms of this
     repository" section. Write library names without version numbers.
   - Add this repository's concrete names (middleware, functions, directories) to
     each perspective's description.
   - Delete perspectives about mechanisms the repository does not have (e.g. delete
     A5/E2 if WebSocket is unused).
   - Append repository-specific perspectives at the end of the relevant category,
     continuing the numbering.
   - Keep the category structure (symbol + number). Report headings refer to it.

**The checklist's scope**: what to write and not write in the checklist follows
[checklist-vs-report.md](checklist-vs-report.md) (gist: only spec/mechanism facts and
neutral perspectives; no bug assertions, severities, exploit hypotheses, or references
to report findings — those go to the report). Respect this boundary at generation time.

#### If checklist.md already exists (update)

When the user says "update the checklist":

1. Read the existing `.dev/codepatrol/checklist.md` with the Read tool.
2. Re-scan the repository's mechanisms and add/update perspectives (following "If
   checklist.md is missing" above).
3. Against the boundary in [checklist-vs-report.md](checklist-vs-report.md), rewrite
   any nonconforming text (bug assertions, severities, exploit hypotheses, references
   to report findings that crept in) into spec facts or neutral perspectives, or
   delete it. Do this together with the perspective updates.

Using an existing checklist.md in an investigation does not require this re-scan.
Step 4 checks it against the boundary and fixes discrepancies found in the investigated
area.

### Step 3: Check progress and pick a target

If the user named areas and targets.md is missing (see step 2), skip this step.

1. Read `.dev/codepatrol/targets.md` with the Read tool.
2. Parse the H2 headings to get the list of all area names.
3. Search `.dev/codepatrol/*.md` with the Glob tool; areas with an `.md` file other
   than `targets.md` and `checklist.md` are "investigated". Report timestamps are not
   tracked, so only report the investigated/uninvestigated split to the user.

**Judge progress only by report existence. Do not infer the need for re-investigation
from code changes.**

**If the user explicitly named a target area:**
Investigate that area whether or not it is already investigated. Skip the selection
flow below.

**If every area has a report:**
Ask the user which area to re-investigate.

**If there are uninvestigated areas:**
If the user left the choice to you (for example "pick the next one" or "go through the
remaining areas"), choose an area yourself and tell the user which one and why.
Otherwise, propose candidates and ask the user to choose. Either way, prioritize areas
involving authorization, authentication, and outbound communication.

### Step 4: Run the investigation

1. Read `.dev/codepatrol/checklist.md` with the Read tool, or
   [CHECKLIST.md](CHECKLIST.md) for a named area without a working copy (see step 2).
   If text crossing the boundary in [checklist-vs-report.md](checklist-vs-report.md)
   has crept into the working copy, rewrite it into spec facts or neutral perspectives,
   or delete it, before applying the checklist.
2. Read the code of the selected area:
   - start from the file paths recorded in targets.md or named by the user
   - explore related files with Glob/Grep as needed
   - follow the data flow: entry point → internal logic → data layer
3. Apply each checklist perspective:
   - investigate only the applicable perspectives (not every perspective applies to
     every area)
   - record presence/absence of problems with evidence per perspective
   - when a problem is found, pin the concrete code location (file path:line)
   - if you find a discrepancy between the working checklist (mechanism summary,
     concrete names) and the implementation, fix checklist.md on the spot — but keep
     the fix at the level of mechanism/spec facts; write the discovered bug itself to
     the report, not the checklist (see
     [checklist-vs-report.md](checklist-vs-report.md))

**Depth of investigation:**

- Actually read the code for each perspective. Do not mark "no problem" on guesswork.
- Balance coverage and depth: do not over-invest in one perspective; prefer passing
  over all perspectives once.
- For easy bugs (add escaping, add middleware — fix is obvious), write the concrete
  fix in the report.
- For problems needing a design change, say so in the report and recommend a separate
  discussion.

### Step 5: Optional independent exploration

Step 4 is the whole investigation: the main investigator can complete every part of it
alone, and a completed step 4 is already a full codepatrol area investigation. An
independent exploration is an addition to that investigation, never a condition for it.

Use one only when you judge that a second search path over the same area would reach
something your own pass could not — for example a security boundary you could not get
comfortable with, a blast radius wide enough that a single pass likely explored it
unevenly, or a trust boundary or unusual data flow worth reading from a different
angle. These are examples, not a fixed trigger list; use your own judgment.
If the user asked for independent exploration or consultation outright, that settles
it — run one without weighing it up.
Choosing not to use one is not a gap in the investigation, and does not belong in the
report.

To run one, call `subagent-consultation` via the Skill tool.
Request independent exploration of the selected area within the operations the user has authorized for this investigation.
Pass through any user requirements on rounds or consultant selection; otherwise let `subagent-consultation` select the consultant and decide whether unresolved points need follow-up.

#### What the independent investigator gets

The point is an independent path through the same area, not an investigator working in
the dark. Give it everything it needs to investigate the area on its own:

- the selected area and its target paths/files (from targets.md or the user's request)
- the repository's own instructions
- neutral security-mechanism facts (e.g. from checklist.md's mechanism summary)
- the applicable checklist perspectives for this area

Withhold your side of the investigation:

- your step-4 findings and your draft report
- the lines you suspect are vulnerable
- your severity judgments and your remediation ideas
- your conclusions

Handing those over turns an independent exploration into a critique of your own
findings, not an independent search.

#### Handling what comes back

Everything the independent investigator reports is a candidate, not a finding. Verify
each one yourself: read the code, pin the concrete location, check exploitability/
conditions, and match it against the applicable checklist perspective, before it enters
the report. Drop candidates that do not survive that check.
Its view holds no authority over yours: when the two diverge, record both sides'
reasons in the report rather than deferring.
Do not feed a surviving candidate back into checklist.md. Candidates are findings
material; checklist.md holds only neutral spec/mechanism facts and perspectives (see
[checklist-vs-report.md](checklist-vs-report.md)).

#### When an independent exploration is absent

If the consultation fails, or no consultant is available, the investigation you already
have stands: finish it and write the report. An unavailable consultant is not an
investigation failure, and not a reason to doubt the execution environment.

What to record depends on why it is absent:

1. **You judged it would add nothing.** Record nothing. A main-only investigation is a
   normal, complete investigation, not a degraded one.
2. **You judged it worth running, and it could not be run.** The investigation is still
   complete, but the extra search path you had judged you needed never arrived. Record
   that in the report as a coverage limitation: what you wanted a second path for, that
   you did not get it, and which coverage rests on your own reading alone.
3. **The user asked for independent exploration or consultation, and it could not be
   run.** Present your own results as usual, and state plainly that the requested
   investigation mode could not be met. Do not let it pass as though the request had
   been fulfilled.

### Step 6: Write the report

Run with the Bash tool to get metadata:

```
git rev-parse --short HEAD
```

Read [REPORT-TEMPLATE.md](REPORT-TEMPLATE.md) in the same directory as this SKILL.md
and write the report in its structure to `.dev/codepatrol/{area}.md` with the Write
tool, naming it as in "Report names and progress" in step 2.

After writing, report a summary of the findings to the user.

## Related skills

- **subagent-consultation**: the consultation mechanism for the optional independent
  exploration in step 5.
- **sanity-review**: writes a PR review report. Useful when reviewing the fix PR for a
  problem found by this investigation.
- **conversation-context-export**: exports the conversation context. The report header
  format is modeled on it.
