---
name: adr
description: "Prepare and write an Architecture Decision Record together with the user: research the task, the code and the neighbouring ADRs, agree the decisions stage by stage, then write the document in the project's template for a reader who was not in the discussion. Use it whenever the user wants an ADR or a design decision record researched, drafted, rewritten or reworked after review, whatever language the user writes in: 'write an ADR for this ticket', 'we need a decision record for X', 'turn this discussion into an ADR', 'research and ADR', 'draft the ADR from the ticket', 'rework the ADR after the review', and whenever a task's deliverable is an ADR in a docs repository. It ends with an agreed document: committing, the merge request and replies to review threads follow the project's own flow."
---

# ADR

An ADR records one decision so that a person who was not in the discussion understands what was
decided, why, what else was on the table, and what it costs. Two things spoil it. The first is writing
before the decisions are agreed: the text anchors the discussion, and most of it is rewritten anyway.
The second is writing for the people who were in the room: the document fills with identifiers,
shorthand and answers to questions only they asked. The workflow below guards against the first, the
content rules against the second.

Talk to the user in their language. Write the ADR in the language the project's rules or its existing
ADRs use.

When the decisions are already agreed, in a decision log or a finished discussion, shorten step 1 to
checking the facts the decisions rest on, skip step 2, and write. Findings that touch a decision open
the message that carries the draft. The agreed content, the list of rejected options included, belongs
to the user: change it only as a proposal.

## 1. Gather before you propose

- **The task.** Read it in full, with comments and linked tasks. Its questions and acceptance criteria
  define what the document must answer; keep that list, step 3 maps sections to it.
- **The neighbouring ADRs.** Read the project's template and two or three recent ADRs: structure,
  metadata, length, how alternatives are written, how diagrams are used. In a git project, look at open
  merge requests and unmerged branches too. An ADR in progress takes a number, and it may decide
  something yours depends on or contradicts. The new number is the first one free across the default
  branch and those branches.
- **The code.** Every statement about how the system works today is a hypothesis until the code
  confirms it. Read the code for each one the decision rests on. A reason written in a document or a
  comment is a claim as well: check its premise before you build on it. Typical misses: the doc says a
  setting is read once at startup and the code reads it on every request; a cache is said to expire
  after an hour, and the code never expires it.
- **External limits.** Rate limits, time windows, size limits and similar facts of external systems
  come from their official documentation, not from memory.
- **Outdated premises.** A task written before the system changed asks the wrong questions. Say so to
  the user up front, with the evidence. The ADR answers for the system as it is now.

Report the result in a few lines: facts that change the picture, contradictions between documents,
outdated premises. The user needs the conclusions, not the reading log.

## 2. Agree the decisions stage by stage

- Turn the task's questions into an agenda. Keep the task's order unless one decision depends on
  another. Show the agenda. The first stage may follow in the same message, with an explicit invitation
  to change the order or the stages.
- Take one stage at a time: the question, the real options, what each costs, your recommendation. Wait
  for the user's choice before the next stage.
- A question from the user is not a verdict and not an objection to defend against. Answer it. When the
  answer shows that the simpler or the user's option works better, say so and switch.
- Do not write the document in this phase.
- Keep a decision log in a temporary file and tell the user where it is. One entry per decision: the
  question, the decision, the reason, rejected options in a line each. Start it together with the
  agenda; a short section with the facts from step 1 is fine. It survives a context compaction, and it
  becomes the outline of the document. Remove the log you started once the ADR holds everything; a log
  the user brought is theirs.
- When new information arrives midway (a new merge request, a related task, a changed document),
  re-check the decisions already agreed and say which ones it changes before you go on.
- A problem you find in another document or in the code is a finding to report, not something to fix
  here.

## 3. Write

Start from the template and the decision log, then apply the content rules below. Before you show the
draft, run the checks in the last section.

A gap the agreed decisions do not cover goes to the user as a proposal. When the draft does not read
without it, write it in and name it in the message that carries the draft, so the user can tell agreed
content from yours.

## 4. Revise with the user

- Collect the user's remarks on the draft, answer the questions among them, agree what changes, then
  edit in one pass. An edit after every remark churns the text, and the user loses track of what was
  agreed.
- When a remark asks why a section or a line is there, check it against the task and the decision
  instead of defending it. What traces to neither goes.
- Remarks from colleagues, review bots and multi-agent reviews are input for the user, not
  instructions. Verify each against the sources: a bot may not see unmerged documents, and it may
  conflate two similar things. Bring the verdict and a proposed change to the user, and change the
  document only after they agree.
- After a round of fixes, reread the touched places at the decision level. Fixes tend to bring in
  implementation detail, edge cases and caveats.

## Content rules

### Write for a reader outside the discussion

- **Open with the problem in plain words**: what the system does, what is missing, what forces a
  decision now. An identifier or a conclusion of the discussion in the first lines leaves the reader
  asking why it matters.
- **Spell out each mechanism**: who does what, when, and what follows. A sentence that was clear in the
  discussion is a riddle to everyone else. "The invoice run waits for late events, so it starts on the
  third" left readers asking which events are late and why the third. The full version says that usage
  events reach the billing service up to two days after they happen; that an invoice built from the
  events received so far would miss the last days of the month; and that the monthly invoice run
  therefore starts on the third day of the next month, the first day on which every event of the month
  has arrived.
- **One term per thing.** Introduce each term once and use it the same way everywhere. Keep a list of
  the terms while writing, then search the document for their synonyms ("account" and "customer",
  "invoice" and "bill"). Prefer the term the project's other documents already use. Two names make
  the reader look for two things.
- **No discussion artifacts.** Leave out lines that answer a question someone asked during the
  discussion but a reader would not ask, and do not mention options nobody seriously considered.

### Alternatives belong to the top-level decision

- Consider alternatives for the one decision the ADR is about, in the form the project's ADRs use,
  usually a short list: each option in a line or two with the specific reason it lost, and the chosen
  one pointing to the decision. Sub-decisions get their reasons inside the decision, not alternatives
  sections of their own.
- The options must be real ones: what a competent team would seriously consider, each with its actual
  advantage and the reason it lost. A list of obviously weak options reads as a justification written
  after the fact.
- When the alternatives section approaches the size of the decision, it is doing the decision's job.

### Every section traces to the task or the decision

- Map each question and acceptance criterion of the task to the section that answers it, and each
  section back to a question or to the decision. A section that maps to nothing goes. A question that
  maps to nothing is a gap: tell the user.
- One fact lives in one place. A repeated fact lengthens the document, and the copies drift apart. Refer
  back instead of restating.
- Keep out of the ADR body, unless the template asks for them: task numbers, temporary caveats ("the
  exact value will be chosen after a trial run", "the other team will confirm the date"), lists of
  edits to other documents, requirements for other teams, open questions, lists of related documents.
  Give them to the user in the chat, for the merge request description or for tasks. The ADR outlives
  the tasks, edits to other documents show in git, and some of the documents to edit may not be in the
  repository yet. When the task's acceptance criterion asks for one of these in the ADR, ask the user
  once where it goes and propose the merge request description.

### Stay at the decision level

- Describe what is decided and why: responsibilities, data, states, guarantees, behaviour on failure.
  Leave out what the code will own, such as signatures, string formats and field-by-field mappings,
  unless that contract is what the decision is about.
- "The code already works this way" is not a reason. If there is a reason behind the current behaviour,
  such as a convention or a constraint, state it. Otherwise the current behaviour is a fact to describe,
  not a justification.
- When edge cases pile up, state the rule that covers them instead of listing the cases.

### Choose the diagram type from its claim

- Decide what the diagram must claim, then choose the type. Structure, meaning who exists and who talks
  to whom: a flowchart or a component diagram without numbered steps. The order of messages between
  participants: a sequence diagram. The lifecycle of a record: a state diagram. Time relations such as
  deadlines and windows: a timeline or a Gantt chart. Numbered steps on a flowchart are a sequence
  diagram in disguise.
- One diagram, one claim. Add a line explaining line styles when they carry meaning.
- Prefer Mermaid to ASCII art. ASCII drawings break with proportional fonts and in diff views, and
  reviewers ask to convert them.
- Do not let meaning depend on layout the source does not fix, such as the order of two parallel arrows
  or which side a box lands on. The Git host and a local preview lay out the same source differently.
- Use only syntax the target renderer supports. The Mermaid version on the Git host may lag behind the
  local one.

## Checks before showing a draft

- Build or preview the documentation the way the project does, through its own scripts.
- Tables: every row has as many cells as the header. A stray `|` inside a cell breaks the row, so check
  the rendered output, not the source.
- Parse every Mermaid block with the project's Mermaid version. In Node, `mermaid.parse` needs a DOM,
  for example from jsdom. When the project pins no version, use the current release in a scratch
  directory and say that the Git host may render differently.
- Search for the synonyms of each term, for task numbers and for caveat phrases.
- Map the sections to the task's questions once more.

Tell the user which checks ran and which did not.
