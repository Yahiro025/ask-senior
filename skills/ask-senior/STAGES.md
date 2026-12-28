# Find their stage and the next step

This fills **In a nutshell**, **How pros do it** and **Do this next** in the reply. Look for evidence before naming a stage: the conversation, `git status` and recent commits, README or spec, scripts, tests, CI and deploy config. When signs disagree, trust git history and what is deployed over checklists, and say what disagreed. If the last feature is live and healthy, the next step is planning the next one, or stopping. With no project and no context, ask one question: what are you building, and what did you do last?

Name the stage and the evidence for it, what pros do at this point and why, one step small enough to start now, and in one line what comes after it.

A working map of the software development life cycle (SDLC), split finer than the textbook. Teach the standard names alongside: requirements (Define), implementation (Build), deployment (Ship), maintenance (Run). Stages overlap and repeat, so start from the biggest open risk in the current change.

| Stage | Sign they're in it | What pros do | Skill |
| --- | --- | --- | --- |
| Plan | An idea, no clear edges | Name the user, the problem and what is out of scope | `/grill-me` |
| Define | Clear idea, nothing written down | Write a short spec with acceptance criteria | `/spec-driven-development` |
| Design | Unsure how the parts fit, or how it looks | Settle data and boundaries; prototype the risky part | `/prototype` |
| Break down | A spec too big for one sitting | Cut thin vertical slices that each work end to end | `/planning-and-task-breakdown` |
| Build | A slice is chosen | Branch, build one slice, commit small | `/incremental-implementation` |
| Test | "It works on my machine" | Name the one path that would hurt most if broken, and automate a check for it. Pros often write tests during Build | none |
| Review | Finished diff, not merged | Read the diff as a stranger, then open a pull request | `/code-review-and-quality` |
| Ship | Merged, not live | CI, preview deploy, production, with a rollback ready | `/shipping-and-launch` |
| Run | People use it | Logs, error tracking, backups, then fix what they show | `/observability-and-instrumentation` |

A bug can enter at any stage. If it is hurting live users, lead with restoring service (roll back to the last good deploy) and teach afterwards. Then reproduce it, find the cause, capture it in a failing test where practical, and fix it (`/diagnosing-bugs` for hard ones).

Recommend at most one skill, and only if it suits the project's size. Read its SKILL.md first, and tell them what it needs set up and what it will write, commit or publish. For a small solo project, name the few parts worth doing. If the skill isn't installed, walk them through the step yourself and mention where to get it: `/grill-me`, `/prototype`, `/diagnosing-bugs` and `/ask-matt` come from `mattpocock/skills`, the other stage skills from `addyosmani/agent-skills`. If they only want to know which skill to run, send them to `/ask-matt`.

When AI writes the code, the stages stay and the human's work moves: deciding what to build, supplying context, approving plans, checking results. AWS's method for this is AI-DLC, the AI-Driven Development Life Cycle. It launched as Inception, Construction and Operations, and has since added phases, so check its docs before teaching the details. It is newer and less settled than SDLC.
