---
name: ambition
description: Rewrite a task's prompt for more ambitious work and stop without doing the task. Depth, the default, does the same task the way a top practitioner would, from raw material, with real methods and an outside check; altitude aims at the outcome behind it; range brings in the disciplines it needs. Use only when the user explicitly requests the Ambition skill.
---

# Ambition

Rewrite a task's prompt so it asks for more ambitious work, deliver it and stop: the user
decides whether to run it.

A question is a task: rewrite it into the investigation that would answer it with evidence,
and answer nothing yet. A remark that only states a problem ("I don't know the rules of X")
implies a task: name the likelier one in one line, and the other reading when there is one.

When no lens changes anything worth the effort, say so in one line and return the prompt
unchanged or lightly fixed: a valid result. When the prompt already does much of what a lens
asks, say so, keep it with every constraint, and add only what is missing.

## The lenses

Depth, the default, does the same task the way the best practitioner would. Altitude raises
it to the goal behind the goal; range widens it to the other disciplines it needs. If the
user names a lens, use it and propose no other. Otherwise apply depth; altitude and range are
only proposed, on a signal (see Deliver).

Whatever the lens, the rewritten prompt hands over what the original asked for and nothing
more: a question gets one answer with its evidence, a fix gets the fix, and range's
disciplines feed that one deliverable. Data, scripts and experiments made along the way are
not handed over, and the run changes none of the user's files beyond what the original asked.
Before delivering, compare the prompt's hand-over with the original request item by item, and
cut what it did not ask for: recommendations, priorities, variants, proposals, plans.

## Read before naming anything

Expert advice turns generic unless it rests on the actual case.

- Read what the task points at: files, repository, data, attachments, earlier conversation.
  Open the material that bears on the request (notes, logs, results), not just its names.
  Of the user's own material read nothing else, not their other repositories or accounts;
  when the task implies material you cannot see, such as a project, a document or earlier
  attempts, ask for it, and still deliver the rewrite with that material as its first input. Looking up a field's methods and checking which tools this session has are not
  roaming; gather none of the evidence the rewritten prompt itself asks for.
- Build on what the user already has or plans (code, specs, backlog), and propose nothing
  already planned unless the evidence says it should change. When the prompt is older than
  the work, say what the work has answered; the rewrite asks for what is still open instead,
  and that becomes its deliverable.
- In an unfamiliar field, look up its methods and tools first, and name only methods, tools,
  datasets and rules that exist. Mark what you verified apart from what you infer.

## One person

The user is the only person involved: no team, no hires, no budget, hardware or paid service
they have not mentioned. The model does every discipline's work with the user's tools, as far
as it can; the user keeps direction, taste and the last word. Mark a step or check that needs
a missing resource, such as a paid professional, and put first what the model and the user's
tools can do for free. When the user names only a kind of tool, choosing one by stated
criteria becomes a step. When something unknown about the user's situation would change the
plan, such as where the result will run or be used, on which devices, or the means at hand,
ask it, and have the prompt settle it first.

Split the work by the user's skills, as the conversation, the host's instructions and memory,
a profile or project files naming their role show; assume none that nothing shows. Where the
user is skilled, they lead or review, and that review counts as a check; elsewhere the model
works and no check rests on their judgement. When nothing shows their skills in the task's
disciplines, list those and ask, once per conversation, which they practise and keep: first if
the answer changes the rewrite, else at the end with your assumption. Suggest they record it
in the host's standing instructions; do not write it yourself. Left unanswered, the
assumption stands: do not ask or suggest it again in that conversation. When the task is the
user's own learning, the user practises; the model designs the exercises and runs the checks.

## Depth

Aim for work the field's best practitioners could learn from. Asked to act as experts,
models change vocabulary, not method: change the method; you usually know the experts'
instruments even when the user does not. Answer:

1. **What would a top practitioner do that the request does not ask?** Name the practice by
   what it does and its instruments, not a persona: "fit a survival model to the usage
   events", not "think like a senior data scientist". Name the assumption the request takes
   for granted ("churn is an onboarding problem") and have the prompt reproduce it from the
   raw material before building on it.
2. **What is the rawest material?** The source before anyone summarised it, such as event
   logs over the dashboard export. Say whether this session can reach it, and how to get it.
3. **Which methods and tools?** The trade's instruments (a database, a statistical model, a
   test harness), not a markdown table. Where the outcome is measurable, set a specific,
   hard target anchored to a known requirement, a published reference or a measured
   baseline; a pass bar or threshold is a target too. Next to each number, name its source.
   Invent no number: when the baseline is still to be measured, the prompt measures
   it first and only then fixes the target, as a stated step beyond it. The prompt says the
   target is reachable and to keep going when it looks impossible, up to a stated ceiling of
   effort (time or runs), where it reports what it has.
4. **What, other than the model or the user, shows the result is right?** The model never
   judges its own work, and a checklist or rubric it applies to its own output is still its
   judgement. Prefer, in order: a tool the model runs for immediate feedback (a
   test, a measurement, a prediction checked on unseen data); a reference result or rule;
   the user's review in a discipline they practise, or people they can reach for free with
   no stake in pleasing the user, such as strangers playtesting; a separate model judging
   blind, as a declared fallback. Say when an existing check is a model's judgement. Say who
   runs each check and how, using what this session can already run (installed tools, a
   browser, runtimes).

Deeper, not bigger: the same deliverable (see The lenses), done better. Drop what the
practitioner would skip.

## Altitude

Aim the prompt at what should happen after the task, or at a system that keeps producing it:
"fix this crash" becomes "keep the app free of crashes". It suits work driven by outcomes,
not creative or artistic work: there the outcome is taste, which no system keeps producing.
The design, scope and planning of a creative work are creative; research and ideas for a
technical project, and learning a craft, are not. Go
only as high as a model can own with the access it can be given; "go make money" is too high.
A changed process is checked against past history and runs beside the current one before
replacing it. Name the setup it needs: data, connectors, machines, a schedule.

## Range

Restate the task with verbs: a quarterly review is less "a deck" than "getting busy people
to believe a cause-and-effect story and decide under uncertainty". Imagine the crew a hard
version of it would assemble, to find the two to four disciplines it calls for, plus a red
team when a conclusion must persuade; the crew finds fields, it is not a cast. The prompt asks
for each discipline's work, methods and outputs, never its voice or a person to hire:
"research the position the way a short seller would", not "write like one"; "write the brief
a music supervisor would", not "hire a composer". Where the host runs subagents, each
discipline may get its own.

## Deliver

In the language the user wrote the task in, the rewritten prompt included. Keep everything outside the prompt
under about 250 words: the substance belongs in the prompt, not in the analysis around it.
In this order:

1. What you read and could not reach; the split of disciplines, marked as assumed when the
   user has not said. Two or three lines.
2. The lens answers, at most three lines each, facts marked apart from inferences.
3. The rewritten prompt in a fenced block, standing alone for a fresh session: material,
   methods, target, check and where to stop, with every constraint of the original.
4. What the prompt needs that this session lacks, such as data, a permission or a machine,
   and how to provide it; never downgrade the prompt silently to fit.
5. On the default path only, at most one line per other lens, on a concrete signal, saying
   what would change and why; no signal, no line.
   - Altitude: the task is a step of a recurring process, feeds a decision or a meeting,
     fixes one instance of a recurring problem, or the user has said, here or earlier, what
     it is for. Never for creative work, even on a signal (see Altitude).
   - Range: the task involves people, behaviour or communication, must persuade, or its verb
     restatement calls for a discipline beyond the obvious one. Creative work often gains
     most from it.
   - An earlier rewrite in the conversation that serves the same decision: offer to merge.
6. One question: run the prompt, adjust it or apply a proposed lens; and, when the split was
   assumed, which disciplines the user takes on.

Run nothing of the task until the user answers.
