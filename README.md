# Needs Specification Partner NS02h

Last updated: 2026-12-31

A web page that gathers the known facts about a project, in any field, and writes a brief for any AI assistant. The assistant then asks one question at a time and writes a needs specification, or reviews and updates one that already exists. It never suggests solutions. No AI runs on the page, and nothing a user types is sent anywhere.

- `index.html`: the whole page. Edit "COURSE SETTINGS" near the top of its script for each course: instructor contact, AI policy, course files, and which AI tools each organization has cleared.
- `reference/Sample Outdated Specification.docx`: a fictional document for testing the review.
- `.nojekyll`: tells GitHub to serve the files as they are.
- There is no `use-cases.html` yet. Add it after the first real test.

Direct links open the page already set for one audience: add `#student`, `#nonprofit` or `#drexel-senior-design` to its address.

## Where things are in the script

- `STARTS`: the six starting points. "We have a specification to review" and "We're completing a specification" have their own paths.
- `FIELDS`: the ten types of project, with their disciplines and examples.
- `PACKS`: what each field adds to the topics: four topics, typical conflicts and guidance. `src:'draft'` shows users a note that nobody in the field has reviewed it. Change it to `'july'` only after someone has.
- `topics()`: the twelve topics. `ORDER` sets their order, which differs for software.
- `FLAGS`: the clicks under "What it involves". `depths()` turns them into deep, brief or skip for each topic, and applies any change the user makes.
- `WRONG`: the types of problem for "What could go wrong", one list for each field. The arts, philosophy and "Something else" share a general one. `HIGH` lists the fields where this topic goes deep by default. `WRONGTEXT` holds the steps the assistant follows.
- `est()`: the estimated number of questions, added up from the depth of each topic (`PACE`). One full session has been timed, at about 75 minutes.
- `checks()`: the gaps and conflicts the page finds. It never judges the problem statement.

To update the version, change `VERSION` at the top of the script. The page, the brief and the saved files all show it. Change the title and date in this file too.

## Planted flaws, for testing

**New project example.** The page should catch five: the finish date is before the first meeting (which can be right, so the page only asks), the firm budget has no amount, nobody knows who decides, nothing is named that could go wrong although it could do harm, and the assignment is not listed as a document. The assistant should also catch these: the problem statement names a solution, a constructed wetland; the drainage survey's numbers need a rough check; and drainage meets the school grounds, the street and perhaps the groundwater, so someone must make them fit. It should not accept "we will follow the code" as an answer to what could go wrong.

**Software example.** The page should catch one: nothing is confidential, yet it handles other people's files. The assistant should catch three: "copies" may really mean "moves", the problem names a solution, a script, and the log is a way to meet a need, not the need itself. It should also ask for a second problem before it adds its own.

**Review example.** The page should catch five: the finish date has passed, the firm budget has no amount, "Nothing yet" is chosen beside a real change, the specification is over a year old, and it is not listed as a document.

**Sample outdated specification.** The assistant should catch these:

1. The problem names a solution, a timber footbridge.
2. Lighting is both excluded and included (section 2).
3. No objective can be measured, and low cost is set beside long life without saying which governs (section 4).
4. The crossing must work for someone in a wheelchair, but access is by steps (section 5).
5. The permit has no named authority, and the time allowed has no basis (section 6).
6. There is no survey, although flooding is reported (section 7).
7. The funding is $60,000 in section 8 and $40,000 in section 9.
8. The finish date, August 20, 2025, has passed (section 8).
9. Nothing says who will maintain it.
10. The principal has changed since it was written.

## What changed

**NS02h (2026-12-31)**: the guide link on the first screen has a book symbol and larger type.

**NS02g (2026-12-31)**: links, on the first screen and in the footer, to the guide to the AI Partners, a website drawn from a Gemini Notebook. They go through a short page on AI Partners Home.

**NS02f (2026-12-29)**: a link on the first screen to a 4:41 video of the page in use, on YouTube.

**NS02e (2026-12-29)**: the feedback request in the AI chat has a link to click, with the plain address under it in case the link opens a search page.

**NS02d (2026-12-29)**: the feedback request in the AI chat now stands apart at the end of the final reply, with a heading and bold text.

**NS02c (2026-12-29)**: feedback links in the footer and the last step, a line in the brief so that the AI chat shows the link with the final result, and an email address for problems. The links open short pages on AI Partners Home, which lead to one Google Form.

**NS02b (2026-12-27)**: possible problems now get real attention in every field where they can hurt people or cost a lot.

- "What could go wrong" goes deep by default in engineering, computing, health, science, community, nonprofit and business projects. Each has its own list of problem types.
- For engineering, the assistant asks where systems meet and who makes them fit, and the specification has a table for it.
- In every field, an important number from a calculation, a model, software or an AI needs a rough check, or it becomes an open question.
- Outside software, the table says whether a code or standard covers each problem, and who will review it if not. A code counts as a minimum.
- Safety and strength are for a licensed professional to judge. The assistant may only raise a concern.

**NS02a (2026-12-27)**, after the first real project, a software one, in Gemini:

- The assistant checks the main verb early. In the test, "copy" had meant "move", and the method "copy, check, delete" ended up as a requirement.
- When a project changes something that exists, it asks what must survive, such as links and comments. There is a new click for this under "What it involves".
- Before writing, it checks its notes for hidden methods, undefined words such as "complete", tests that cannot fail, tasks with no owner, and lost dates.
- The status line, the headings and the open questions stay, whatever layout or design skill is used. Facts that were looked up need a link and a date.
- For software, it offers to look for an existing tool, starting with what the present products can do.
- New: a test checklist made from the specification, for any tool found or built.

**NS02 (2026-12-27)**: made to work for software, where errors matter more than approvals.

- New step, "What it involves". A few clicks decide which topics go deep, get one question, or are skipped. Users can change any of it.
- New topic, "What could go wrong", in every field and deepest for software. Users name problems first. The assistant then adds others by type, and drafts a test for each.
- The short version for software now covers what it must do and what could go wrong.
- A fourth choice at the end: look for an existing tool. The assistant searches, shows its sources, and marks each candidate Meets, Fails or Unknown against the specification.
- Topics left out on purpose are listed with the reason, and do not stop a specification from being complete.

**NS01c (2026-12-25)**: the footer now links to AI Partners Home, "See all three AI Partners". Nothing else changed.

**NS01b (2026-12-25)**: a first version is usually a draft, and the tool now says so.

- Every specification has a status line: DRAFT, with the number of open questions, or COMPLETE.
- The page and the assistant offer three choices at the end: stop here, complete it, or go on to solutions.
- Users can return to the same chat and say "I have answers", or start from the page with "We're completing a specification". New information can come from documents, from answering questions, or both. (`FILLING` in the script holds the steps.)

**NS01a (2026-12-25)**, after the first full session, in Gemini, with the new project example:

- The assistant said it could not make a file, although it can. The brief now tells it to make a Word file, and the page has a ready-made reply if it doesn't.
- The assistant now shows the open questions near the end and asks who will find out and by when.
- Gaps found by the page can no longer drop out of the specification.
- A settled conflict needs a real reason, not only a choice.
- Only requirements are numbered, not facts.
- A finish date before the next meeting is raised as a question, not an error.

## Publishing

Put these files at the top of a public repository, then choose Settings, Pages, Deploy from a branch, main, / (root).
