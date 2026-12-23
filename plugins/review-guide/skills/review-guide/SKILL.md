---
name: review-guide
description: "Explain a merge request, pull request or branch diff to a human who has to review it and may not know that part of the system. Writes a navigable Markdown explanation: what the functionality is, how it worked before, what the change does to it and why, then what deserves the reviewer's attention, what the tests really pin, and how the code compares with the repository's conventions. Use it whenever the user wants to understand someone else's change before judging it, especially a large or agent-written one, whatever language the user writes in: 'help me review this MR', 'walk me through PR 123', 'what changed here and how was it before', 'explain this diff', 'explain what changed on this branch and why', 'I don't know this code and have to review it'. Works with GitLab (glab), GitHub (gh) and plain git. It explains; it gives no verdict and posts nothing. When the user asks for automated findings or a bug hunt, use a code-review skill instead."
---

# Review guide

Someone has to review a change in a part of the system they may never have opened. They cannot judge what they do not understand, and a diff does not explain itself: it shows lines, not what the feature is, how it worked, or why it had to change. Explain the change to them the way a colleague who knows the area would at a whiteboard. After your explanation they read the code knowing what they are looking at, and the verdict stays theirs.

## What makes the explanation good

- **It assumes the reader does not know this area.** They are a competent engineer and know the stack, but not this module, its history or its vocabulary. A name from the code is something to explain, not an explanation: say what a "lease", an "outbox" or a "tombstone" is here the first time it appears. The test: could a person who never opened this code retell, after reading you, what the functionality does, how it worked, what changed and why?
- **It explains ideas, not lines, and not locations.** Work at the level of a design conversation: who takes part, what data moves, in what order, what must always hold. A walk through the statements of the diff repeats what the reviewer will read anyway. A list of files to open tells them nothing about what is inside. The length follows the number of ideas in the change, not the number of lines: a 10,000-line request built on four ideas is four ideas to explain.
- **It builds each step on the one before.** The reader follows a chain, so every paragraph starts from where the previous one left them: the next step of the path, or the question they now have. A new mechanism enters with the problem it solves at that point. After a paragraph about how a worker claims orders, "renewal, release and completion all go through one filter" arrives from nowhere; "after the claim the worker writes to the order three more times: it renews the lease, releases an order it did not start, and records the result; each of these must work only for the current owner, so all three go through one filter" is the same fact with its reason for being there.
- **The idea comes before the names.** A part opens with what this step does, in plain words, and a short map of its pieces and how they work together. The classes and functions come after, as pointers to where each piece lives. A part that opens with `pollLoop()` and `pollOnce()` makes the reader learn names before they know what the names are for. The test: a sentence still makes sense with the identifier struck out.
- **It is true, and it says where each "why" comes from.** Statements about behavior rest on code you read. Reasons are different: they come from the author's description, the linked task, commit messages, design notes in the repository. Keep the three apart in your wording: what the author says, what the code confirms, what you infer. When no reason is stated anywhere, say that; it is a question for the author, not a gap to fill with a guess. What you know from outside the repository and the request, such as notes about other projects in your memory files, is not a source about this code: a name that matches one you know is a coincidence until the code shows otherwise.
- **It is written out, not compressed.** Explain in full, connected sentences, with the "because", "so that" and "which means" left in: those words are the explanation. Clipped bullets of facts ("Registered globally. No polling when idle.") read like notes to yourself; the reader gets the facts and loses how they relate. Keep bullets for lists of like things, not for reasoning, and use them for every such list, even one of three items: a paragraph that strings together tests, files or settings is a wall the reader has to take apart. Stay short by saying fewer things, not by squeezing each one: one paragraph carries one idea, and a paragraph that runs past four or five sentences usually carries two ideas or a list in disguise, so split it or turn the like things in it into a list; drop the names of every flag, enum value and menu button, and spend the words on what the thing is for and how it behaves. Reference material, such as every field of a record, every setting or every metric name, goes into a table or stays in the README the change adds, with a pointer to it. Write plainly, the way a colleague talks, in short direct sentences that keep their connectives. Leave out mannered devices: an aside set off by dashes; "not X but Y" framing, which denies something nobody claimed in order to bring in your point (a plain contrast between two real options is fine, and so is the grammar of a language that builds contrasts this way); a colon followed by a reveal; scare quotes around a label you made up; stock phrases such as "worth noting". A dash that the grammar of the language requires is not an aside.
- **It stands on its own.** The reader should not have to open the task, a design note or a thread to follow you. A reason is the need itself, in words: "so that a job held by a worker that is shutting down goes to another worker at once instead of after a timeout", then where it comes from ("the task asks for this"). "Item 8 of the task" or "see §4 of the design note" is a pointer, not a reason; the same goes for acceptance criteria and review threads cited by number. Say what they say. A phrase quoted from the author is evidence for a reason, not the reason: first say in your own words what the need is and whose it is, then quote if the wording matters.
- **It says each thing once.** Every fact, with its reason and its evidence, has one home: the section where the reader first needs it. Everywhere else it appears as a clause that names it and points home ("the lease from part 2"). Such a reminder does not count as a repeat: when a sentence builds on something told elsewhere, recall it in a few words of what it is, so that the sentence makes sense where it stands ("until now the API called the carrier inside the request"). A number alone, such as "step 5 of the old path", sends the reader back to look up what step 5 was, and the same reference at the top of every part reads as a formula. What the one home rules out is telling the mechanism, its reason or its evidence a second time. A repeat costs more than its length: a reader who meets the same argument a second time starts skimming, and misses what is new in the next paragraph. Keep only the repetition that serves a reader who has not read the rest: "In short" and the map of the parts, which summarise the parts; the chat message; and an item for the author, which states its claim in a sentence so that it can be passed on alone, while the mechanism stays in its part. A fact that bears on several sections, such as "no test runs against a real broker", lives in the one where it matters most, and the others point to it.
- **It accounts for the whole change.** After the ideas, say what the rest of the diff is (tests, generated files, mechanical follow-through, removed code) with counts from git, so the reviewer knows nothing was left out quietly.

Write in the language the user writes to you in. Keep identifiers, paths and quoted phrases exact.

## Getting the change

The user names a request (number or URL), a branch, a `base..head` range, or nothing, which means the request of the current branch or, failing that, the current branch against the default branch.

Read the request from the forge when there is one: title, description, author, branches, head SHA, state, pipeline, and the existing discussion.

| Forge | Request | Discussion | Head ref to fetch |
| --- | --- | --- | --- |
| GitLab | `glab mr view <n> -F json` | `glab api "projects/:id/merge_requests/<n>/discussions?per_page=100"`; the plain `--comments` view does not show which threads are resolved | `refs/merge-requests/<n>/head` |
| GitHub | `gh pr view <n> --json title,body,author,baseRefName,headRefOid,baseRefOid,state,url,mergeCommit,statusCheckRollup` | `gh pr view <n> --comments`, and `gh api repos/<owner>/<repo>/pulls/<n>/comments` for inline threads | `pull/<n>/head` |
| Plain git | none; the base is what the user named or the remote's default branch, never an assumed `main` | none | the branch itself |

When your harness has a tool that links a request to the current session or thread, link this one as soon as you know its URL, so that the reviewer sees its status next to the conversation and can find the session from it later. Do it even when the harness's general instructions say to skip requests you only read or review: here the request is what the session is about. Link only the request you explain, not others it mentions, and do not subscribe to its updates unless the user asks. The link lives in the harness and posts nothing to the forge. With no such tool, move on without mentioning it; when the call fails, say so in one line and continue.

Three things here are easy to get wrong:

- **Leave the checkout alone.** The session may sit in the user's main checkout with work in progress, or in a worktree their tool manages. Fetch the head and read it from git objects (`git show <sha>:<path>`, `git grep <pattern> <sha>`); do not switch branches, reset, stash or create a worktree. The one file you add to the checkout is the explanation itself (see "The explanation").
- **Diff against the merge base**, not the tip of the target: `git diff <merge-base> <head>`. Otherwise whatever landed on the target after the branch forked looks like the author's work.
- **A merged request** is already inside the target, so that diff is empty. Use the base the forge recorded (`diff_refs.base_sha` on GitLab, `baseRefOid` on GitHub). After a squash merge the head ref may be gone from the remote; when the head commit is not available locally either, diff the squash or merge commit against its first parent.

For a large diff, write the patch to a file in the session's scratch directory and read it in pieces.

## Working fast

Almost all the time an explanation takes goes to rounds of the model: run a command, read the result, think, run the next one. The commands themselves take seconds. So spend fewer rounds:

- Batch independent calls into one turn: several files to read, several searches, the request, its discussion and the task. Run one after another only what needs the result of the one before.
- When you can start subagents, hand them the research that does not feed the story of the change: the comparison with the repository's conventions, the analysis of the tests, and checking the discussion and the task against the code. Start them together, in one turn, as soon as you know the head, the merge base and the list of changed files. Start them in the background, the way your harness allows, and keep learning the area while they run: a blocking call holds you until the slowest of them finishes, and then nothing has run in parallel with you. A smaller, faster model is enough for this work. Give each one the SHAs, the file list, its question, the section of this skill it serves quoted word for word, and the shape of the answer: a list of findings, each with the file and lines and, for conventions, the counterparts and their count, not a retelling. The one that checks the task gets the task's sources instead of your summary of them: its ID, the saved text, the downloaded attachments and the links to its pages, so that it reads them itself. Ask each question without your guess at the answer: a brief that asks "the task does not mention X, so is X beyond it?" gets X back as beyond the task. Ask each to also write its answer to a file in the scratch directory, so that you can pick it up when you reach the section that needs it, even if its report has not reached you yet. What comes back is a lead: check each item you use against the code.
- Write the parts yourself. They build on each other, and parts written by different agents do not.

## Understanding it before you explain it

**First the area, then the change.** Before the diff, learn how this functionality works at the merge base, as someone joining the team would: what it is for, where a request or an event enters it, the main path through it, what it stores, who calls it and who depends on it. Its README, design notes and tests are usually the fastest way in. When the change adds something new, find out what the system did about that need until now: a neighbouring mechanism, a manual step, nothing. That is the "before".

**Then why.** Gather every stated reason: the description, the linked task, commit messages, design notes and documentation changed in the same request, the discussion. Check each reason against the code where the code can confirm it, and a reason that cites a document ("the spec now asks for this") against that document.

The task is more than its text. Its images, such as a diagram of the data model, a sequence of calls or a mockup of a screen, often show what the text leaves out. The pages it links as its requirements, such as a spec, a design document or a parent issue, are part of it too, and a comment that says "follow the spec here" hands the requirements over to that page. Read all of them with whatever reaches them: the tracker's tool, a tool for the wiki, or a download of the attachment link into the scratch directory, opened as an image. When a source stays closed to you, because no tool reaches it or access is denied, note which one and what stays unchecked without it; the header of the explanation and the chat message say so.

**Then the structure it builds.** For each component the change adds or reshapes, find out what it is responsible for; who creates it and how (a DI provider, `new` inside another component, a factory); how many instances exist (one per application, per configured item, per process); which state it owns and which it shares with others; and what it depends on (imports, injection, calls, events), on a concrete class or on a narrow contract. Wiring done in code rather than by the container is easy to miss and is often the first thing a reviewer asks about. For anything that runs in the background, such as a loop, a timer or a scheduled task, find what wakes each step and how often: with work, without work, and after an error.

**Then the code around it.** For every kind of file the change adds or touches, open two or three files of the same kind elsewhere in the repository. They are what the change is measured against in "Code and conventions" below.

**Then what a diff does not show:**

- who consumes a changed contract: a route, a schema, an event payload, an exported type, a config key, the shape of a stored record, including data written by the old version that the new one will read. Look for consumers in the repository. A consumer outside it, such as another service, a fork or a client, belongs in the explanation only when the repository, the request or the task names it;
- what happened to anything removed: moved, replaced, or gone, and what still points at it. Before you report a behavior as lost, confirm it was reachable at the base;
- whether a small edit to a formatter, linter, build or CI config explains a sweep elsewhere in the diff;
- what arrived through a merge of another branch, which is one item with its origin, not something to explain piece by piece;
- the repository's own rules for the areas touched (agent instructions, contributor and testing docs). The reviewer judges against them, so say where the change departs from one, in "Code and conventions" or, for testing rules, in "Tests";
- open threads in the discussion, including findings from review bots. Check each against the head before you repeat it: a thread is often stale or already fixed, and a bot's summary note may still list a thread the bot itself has since withdrawn. A finding that lives only in a bot's summary note, with no thread of its own, is a remark from the discussion too.

**Generated and mechanical changes** can be most of a diff and carry almost none of its meaning. Which files are generated differs by repository and is often not written down, so look for the signs: a header saying so, `.gitattributes`, a generator config or script that names the output, a file the formatter and linter skip, a history in which it only ever changes together with its source. Do not explain such files; say what produced them. Two mismatches are worth the reviewer's attention: generated output that changed with no source change behind it, and a source change whose output did not follow. For a mechanical sweep, check a handful of places before you call it one; a real change travelling inside a sweep is what reviewers miss.

## The explanation

The explanation is a Markdown file. It runs to several screens, the reviewer moves around in it while reading code, and comes back to it later, so it needs a table of contents and a place to live; a chat message offers neither. Put it in the root of the working tree the session runs in (`git rev-parse --show-toplevel`), named after the request, for example `review-123.md`, or after the branch when there is no request, with `/` turned into `-`. There the reviewer's tool lists it among the changes of the working tree, and the reviewer comments on its lines in the diff view instead of copying text into the chat.

Leave out a section that has nothing to say, and rename one when another name fits better.

```markdown
# <request title> (<link to the request>)
<author> · <source> → <target> · head <short sha> · <N> files, +<A> −<D> · <pipeline>

Sources besides the code: <the task with its comments, images and linked pages, design notes, …>. Not read: <each source you could not open, and what stays unchecked without it>; leave this line out when you read them all.

## Contents
Links to every section and to every part of "What changed and why".

## In short
One short paragraph in plain words: what this functionality is, what the request changes in it, and why. Someone who reads only this paragraph knows what the request is about.

## What this is
The functionality itself, for a reader new to it: what it does for the product or the system, who or what uses it, where it sits among the services and modules, and the few terms the rest of the text relies on. When several parties take part, a diagram of them.

## How it worked before
The mechanism at the merge base, step by step, with a diagram of the path when there is one. For something new: what the system did about this need until now and what was missing. This is the one place where the old path is told in full.

## What changed and why
First a map of the change: one sentence that says the change is explained in N parts and in what order, the parts as a numbered list with one line each on what that part changes, and one sentence on where a mistake would cost the most and why. Then one subsection per part, titled in plain words. Under its heading comes the navigation line, then the list of files the part covers. Inside: first what this step does and how its pieces work together, in plain words; then how it is now, as behavior, set against how it was: the old behavior recalled in a clause of plain words ("before, a failed call to the carrier was retried inside the request"), neither retold nor cited by a step number, and an old detail that "How it worked before" left out told here in full; the classes and functions that do the work, named as pointers; for anything that runs in the background, what wakes it and how often; why, as the need it answers, followed by who states that need; what follows from it for callers, stored data, rollout; and a link to the centre of the part.

## Open remarks and questions for the author
What the reviewer has to decide or raise, in three subsections; leave out an empty one.

### Open remarks from the discussion
Threads that are still open and findings listed only in a bot's summary note, each checked against the head: who raised it, what it says in your own words, and whether the code still shows it. A remark that no longer applies gets one line saying so.

### Where the change departs from the task
What the task or the description asks for or claims and the code does differently, does not do, or does beyond it. What matches the task stays out: the parts already say what the code does, and a list of confirmations here would only retell them. The task includes the pages it links as its requirements, so a change that its text does not mention but its spec asks for is not beyond it. A departure that rests on a document you could not read goes under "Questions for the author".

### Questions for the author
What you noticed while reading and could not settle from the code, the task or the discussion, put as a question.

Each item is the claim, its evidence in a sentence or two, and a link to the exact lines. The full mechanism is already in the parts; refer to the part instead of retelling it. No severities.

## Tests
What would catch a regression and what would not, as short lists, one per test file or level:
- **<file or level>**: unit with fakes / integration on a real database / …
  - pins:
    - <one behavior>
    - <another behavior>
  - mocked: <what is replaced, and so not covered>
  - would not catch: <a revert or a case it misses>

Each behavior is an item of its own: behaviors chained with semicolons are a paragraph again. Write the labels (pins, mocked, would not catch) in the language of the file.

Then two lists: what no test pins, and what was removed or weakened ("none" when empty). The first list is the home of every behavior of the change that no test pins, because what is left unprotected is the main finding of this section and reads best in one place. Under a file, "would not catch" names only a case that file misses and another test catches, or points to that list.

## Components and dependencies
The components the change adds or reshapes, as a table: what each one is responsible for, who creates it and how, how many instances exist, which state it owns. The name of each component is a link to where it is defined. Then how they depend on each other (see "Structure, not verdicts").

## Code and conventions
How the change is written, against how the repository already writes the same things. List only the differences, one item each: what the change does, what the repository does, with links and the number of places found. Written rules come first and are cited. Sizes go next to their counterparts.

## The rest of the diff
What the parts above did not cover, with counts: generated files and what produced them, mechanical follow-through, removed code, docs. With the parts, it adds up to the whole change.
```

**Navigation.** Keep the file plain Markdown, with no HTML in it: viewers that do not render HTML, and there are editors among them, show a tag as raw text. The contents list links to headings by their anchor, the heading text in lower case with spaces turned into hyphens and punctuation dropped (`## Part 2. Capture and lease` becomes `#part-2-capture-and-lease`). Not every viewer follows such links, so the document must be navigable without them: headings short, unique and telling, so that the viewer's outline or a search for the heading text takes the reader there, and the contents list readable as a plain list. Refer to another part by its number and title ("the lease from part 2"), as a link when you can.

The reader often lands in the middle of the file, from the outline or a search, and needs a way back to the map. Under the heading of every top-level section and every part, put one line of plain links, in the language of the file: back to the contents, and for a part also to the previous and the next part.

```markdown
### Part 3. Shipping
[↑ Contents](#contents) · [← Part 2](#part-2-capture-and-lease) · [Part 4 →](#part-4-configuration-and-metrics)
```

**The chat message** that goes with the file is short: the "In short" paragraph, the list of parts, the one or two things most worth checking, the sources you could not read and what stays unchecked without them, and a link to the file. It ends with one line offering what the reviewer may want next: a question about any place in the code or the text, or the order in which to read the code. Do not paste the explanation into the chat as well.

**Cutting the change into parts.** The reader will ask why these parts and why in this order, so the cut needs a principle they can see. The most useful one is the path of one unit of work: a request, a message, a record, a user action. Follow it through the code from where it enters to where it ends and make each step a part; what stands around the path (configuration, metrics, wiring, an example) comes after. For a change to existing behavior, walk the same path and say at each step what is different now.

The reader meets the parts at the top of the section and knows nothing of how you cut them, so open the section with a map of the change, not a note on method. Name the order in a clause and spend the rest on what each part does to the system. Words such as "core", "support" or "weight" mean nothing to someone who has not seen the cut; say instead which part decides whether the feature works, and why. Order and importance are different things: the first step of a path comes first because things start there, not because it matters most.

```markdown
The change is explained in four parts, in the order an order passes through the system:

1. Capture: the API writes the order and its outbox record in one transaction.
2. Lease: a worker takes a batch of orders and holds it for a limited time.
3. Shipping: the worker calls the carrier and records the result.
4. Configuration and metrics for the new worker.

A mistake costs the most in part 2: if the lease is wrong, two workers ship the same order.
```

**Laying the text over the diff.** The reviewer has thousands of changed lines on one side and your text on the other, and must be able to tell which lines each paragraph is about. An explanation in words alone, however clear, leaves them unable to do that. So:

- Open each part with a list of the files it covers, tests included: one item per file with the size of its change, the spec on the same item as its source, and the files of one directory nested under an item for that directory. Written as a sentence, a list of more than three files runs into one block that the reader cannot scan.

  ```markdown
  - [packages/orders/src/queue/](...)
    - [order-queue.repository.ts](...) (+120 −40) and [its spec](...) (+210)
    - [order-queue.worker.ts](...) (new, 96 lines)
  - [docs/orders.md](...) (+12 −3)
  ```

  Every hand-written file of the change appears under a part; a file that fits none means a part is missing. Then the reviewer can open any file of the diff and find the paragraph that explains it. A large file that carries several ideas may be shared between parts, each naming the functions it takes from it. A test that exercises several parts goes with the one it tells most about, and a README goes with the part it documents.
- Inside the part, once the idea is clear, name what does the work as it is called in the code: "the reservation is `reserve()`; the loop that calls it is `pollOnce()` in `order-queue.worker.ts`". After a part, the reviewer should know what each of its files is responsible for and where in it to look.

On length: it is set by how many ideas the change has and by what a newcomer needs in order to follow them, not by a word count. When it grows too long, choose: leave out details the reviewer can see in the code once they know what to look for, and move secondary ideas into a sentence each. Do not shorten by thinning the sentences, and do not cut the context: a reader who does not know what the thing is cannot use the rest.

Before you hand the file over, read it once for repeats. Repeats pile up unnoticed, because each section is written to stand on its own: the question for the author retells the part, the closing list of the tests restates a file's gap, the departures from the task restate what the parts confirmed. For each fact that appears in more than one place, keep the full version in its home and cut the others to a reminder of a few words. In the same pass look for the opposite slip: a bare number ("step 5", "see part 2") where the reader needs a few words of what it was, and the same opening phrase at the top of every part.

**Diagrams.** A diagram earns its place when it shows a mechanism the reader would otherwise have to assemble from prose: a flow, a lifecycle, a set of parties. If a sentence says it faster, write the sentence. Draw the mechanism, not the names: the path a request takes, the boundary it crosses, the hop the change adds or removes; leave out the parts the argument does not turn on. Label every arrow with what happens along it (`creates`, `polls every minute`, `cancels`), because an unlabeled arrow says only "related somehow". For a change, draw the difference: before and now in the same shape, so that the reader can point at the edge or the state that appeared or disappeared. In a flowchart, a dotted arrow (`-.->`) labeled "removed" or "new" marks it on the edge itself; in a state or sequence diagram, say it in the label of the transition or the message, or in a note beside a step that is gone. Two pictures that share nothing are only a restated list. Spend the drawings where the stakes are: the part where a mistake costs the most is the first candidate, even when its mechanism sits in code the diff does not touch. One figure makes one claim: say it in the sentence that introduces the diagram, and let the text around it say what happens at each step.

Draw them in Mermaid, in a `mermaid` code block: Markdown viewers and forges render it, and a viewer that does not still shows readable text. A `flowchart` suits parties and paths, a `sequenceDiagram` suits an exchange between them over time, a `stateDiagram-v2` suits the life of a record. A flowchart of more than four or five steps goes top-down (`TD`), not left-to-right: the explanation is read on a phone too, and a wide diagram shrinks there until its labels cannot be read. Keep the syntax plain, because a diagram with a syntax error renders as an error: short labels, labels with brackets or punctuation in double quotes, no styling. A dotted arrow is plain syntax; colors and classes are styling. There is no need to install a tool to validate it.

**Structure, not verdicts.** The reviewer may judge the design by principles of their own: the direction of dependencies, one responsibility per class, testability. Give them the structure such judgements rest on and leave the judgement with them; name no principle and call nothing a violation. In "Components and dependencies", show:

- who depends on whom and in which direction: imports, injection, calls, events; and whether the dependency is on a concrete class or on a narrow contract;
- who creates whom and how: a DI provider, `new` in code, a factory; and how many instances;
- what each component is responsible for, in one line, and which state it owns or shares with others;
- a pointer to size and concentration in numbers (lines, methods, fields of state), which live in "Code and conventions", next to comparable components in the repository.

Draw the dependencies as a flowchart whose arrows say `depends on`, `creates`, `calls`, `emits`. Wiring that the code does by hand shows up there as a `creates` edge from one component to another.

**Code and conventions.** This section compares how the change is written with how the repository already writes the same things. Use the counterparts found while reading, two or three files of the same kind for every kind of file the change adds or touches, and compare along these axes:

- placement: which directory and module the file lives in;
- file set: which files a unit of this kind usually has, and what each of them holds;
- naming of files, classes and members;
- recurring constructs: anything the new code does that the surrounding code also does; compare how each one does it.

The axes are general on purpose. A list of particular things to look for would make you find only those; the question is always how this code does what its neighbours also do. Written rules (agent instructions, contributor docs) come first and are cited with a link. A practice seen in one place is a precedent, not a convention, so count the places and say how many you found. When the codebase does a thing several ways, there is no convention; say so instead of picking one. Report differences only, as facts with links on both sides, and no verdict.

A change that is already merged gets the same full explanation, whatever the user wants it for. Say under the header that it is merged, when and how, and whether the target still holds the same code for the files of the change. Keep every section: the remarks and questions are still what the user may raise after the fact.

A pipeline status such as "manual" or "failed" tells little on its own. Keep the header to a phrase: whether build, lint and tests passed. Mention a failed job only when it is not allowed to fail or fails because of this change (`glab api "projects/:id/pipelines/<id>/jobs?per_page=100"` lists jobs with `allow_failure`; the default page holds only twenty).

## After the explanation

The reviewer reads the file and the code and comes back with questions, often quoting a line of either or as a comment on lines of the file in the diff view, which names the file and the lines. Read those lines in the file before you answer. Answer in the chat, from the code, with a link. When they ask where to start reading, give the order and say what can be skimmed or skipped and why. If a question shows the explanation was wrong or unclear, say so and correct the file, so it stays the one place that is right.

The explanation describes one head SHA. When the user returns after a pause or says the author pushed, check the head again, say what changed since, and rewrite the same file for the new head, with the new head in its header, so that the diff view shows what changed in the explanation. Check the answers you already gave in the chat against the new head too, and say which of them no longer hold.

## Links

Links back the explanation; they do not replace it. The same text is read in different tools, in a main checkout or a worktree, on a desktop or a phone, so a place may need two kinds of link.

- **Local**, into the editor. It is valid only when this worktree holds the same content of that file as the head of the change. Check it for the files you link (`git diff --quiet HEAD <head> -- <path>` and no uncommitted edits). When it does not hold, give no local link, since the same line would show other code, and say once that local links are off for those files. Write local links the way your environment's instructions say files are referenced. When they say nothing, there is no local format you can rely on, so give web links only.
- **Web**, a permalink pinned to a commit, so it survives later pushes and opens anywhere:
  - GitLab: `https://<host>/<project>/-/blob/<sha>/<path>#L10-20`
  - GitHub: `https://<host>/<owner>/<repo>/blob/<sha>/<path>#L10-L20`

  Use the head SHA for the new code and the merge-base SHA for how it was before; removed code exists only there. For Markdown and other rendered files add `?plain=1` before the `#`, or the line anchor does not land.

Cite only line numbers you saw at that SHA (`git show <sha>:<path> | cat -n`), not ones worked out from hunk headers. Number each file in a command of its own: `cat -n` over several files runs the numbering on, and every file after the first gets wrong lines.

Where links go in the file:

- **The list of files that opens a part**: every file in it is a link to that file, and a directory is a link to the directory. This list is how the reviewer gets from your text to the code, and in a rendered file a link costs the reader nothing. Write each one as an explicit Markdown link whose target is the local or the web link described above. A path relative to the repository root opens the copy in the working tree whether or not it matches the head, and some viewers turn a bare path in backticks into a link on their own and guess its location wrong.
- **The components table**: the name of each component links to its definition, the class or the function with its lines, so that the reviewer can go from the table straight to the code of each piece.
- **Inside a part**: a link to its centre, the function or class where its main logic is, the first place you would send a colleague to see this idea in the code. A detail mentioned in passing does not get one.
- **An open remark or a question for the author**: the exact lines, with both kinds of link when both are valid, because the reviewer passes these on to the author, who needs the web one.

Everywhere else one link per place: the local one when it is valid, otherwise the web one.

A link is part of a sentence that says what the reader will see there and why to look: "the feature is switched on only outside production: `app.module.ts`, lines 23-41". A bare path after an arrow leaves them guessing what it is supposed to show.

## Judging the tests

The reviewer's question is not whether tests exist but what would catch a regression. Tests often reach the changed code under another name, so search for the changed symbols, not only for a neighbouring spec file. For the behavior that changed, work out:

- which test fails if the change is reverted. If none would, the behavior is not pinned, however many tests sit near it;
- where the expected value comes from: a requirement or contract, or a value copied from what the code returns. Tests written by the same agent as the code tend to be the second kind and pass by construction;
- what is mocked. When the collaborator that changed is mocked, the interaction that changed is not covered;
- what was removed or loosened: deleted tests, skipped cases, weaker assertions.

Follow the repository's own testing rules when it has them. Do not run tests on your own: that builds and executes the change's code. Run them when the user asks.

## Boundaries

- No verdict, no severity ranking, no approval. Facts and pointers; the call is the reviewer's. This holds for design and style too: show the structure and the differences from the repository's conventions, and leave the grading to the reviewer.
- Read-only towards the repository and the forge: no comments posted, no code changed, and nothing written into the working tree except the explanation file. When the user wants to leave a remark for the author, help word it and give the link to the place.
- Not a defect hunt. A likely bug you notice goes under "Questions for the author" with its evidence; for a systematic pass, suggest a code-review skill.
