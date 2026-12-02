---
name: ambition
description: Rewrite a task's prompt before doing it, through one of three lenses. Depth, the default, does the same task the way a top practitioner would, from the rawest material, with real methods and a check from outside. Altitude aims the task at the outcome it serves. Range brings in the disciplines the task needs. On the default path, proposes the other lenses only when the task shows a concrete signal for them. Delivers the rewritten prompt and stops. Use only when the user explicitly requests the Ambition skill.
---

# Ambition

Before a task is done, rewrite its prompt so it asks for more ambitious work, then stop.
The result is a short analysis and a rewritten prompt; the user decides whether to run it.
Do not start the task itself.

## Pick the lens

- The user named a lens: use that one and propose no other.
- Otherwise use **depth**, and propose altitude or range afterwards only on a signal
  (see "Propose the other lenses").

The lenses differ in what they do to the task:

| Lens | Question | The task |
|---|---|---|
| Depth | How would the best practitioner do this? | stays the same, done more thoroughly |
| Altitude | What is the goal behind the goal? | rises to the outcome, or a system that produces it |
| Range | Which other disciplines does it need? | widens to other angles |

## Ground the rewrite first

Answers about "what an expert would do" turn generic unless they rest on the actual case.

- Read what the task points at before naming anything: the files, repository, data,
  attachments and earlier conversation. When the raw material is in reach, open it rather
  than describe it.
- When the field is unfamiliar, look up its methods and tools before naming them. Name only
  methods, standards, libraries, datasets and rules that exist.
- Mark what you verified apart from what you infer.

## Depth

Answer four questions, a few lines each:

1. **What would a top practitioner do here that the request does not ask for?** Name the
   practice by what it does and the instruments it uses, not by a persona: "fit a survival
   model to the usage events", not "think like a senior data scientist".
2. **What is the rawest material?** The source before anyone summarized it: event logs over
   the dashboard export, the transcript over the meeting notes, the code over its README.
   Say whether it is reachable in this session and, when not, how to get it.
3. **Which methods and tools?** The instruments of the trade, such as a database, a
   statistical model, a profiler or a test harness, rather than a table in markdown. Where
   the outcome is measurable, set a specific, hard target and hold that it is reachable.
4. **What, other than the model or the user, shows the result is right?** A test, a
   measurement, held-out data, a reference result, a third-party review or a rule the work
   must satisfy. Say who runs it and how. Prefer a check that produces new knowledge, such
   as a prediction tested on data the work did not use.

Deeper, not bigger: the rewritten prompt asks for no more deliverables than the original.
It may drop what the practitioner would skip.

## Altitude

Ask what should happen after the task, and what the goal behind the goal is. Rewrite the
prompt to aim at that outcome, or at a system that keeps producing it: from "fix this
crash" to "keep the app free of crashes". A change of process should be validated against
past history and run alongside the current process before it replaces it.

Altitude often needs a different setup: access to data, a connector, machines, a schedule.
Name what the rewritten prompt needs. Altitude suits work driven by outcomes; it fits
creative or exploratory work poorly.

## Range

Restate the task with verbs instead of nouns: a quarterly review is less "a deck" than
"getting busy people to believe a cause-and-effect story and decide under uncertainty".
From that restatement, pick the two to four disciplines whose work the task needs, and add
a red team when a conclusion has to persuade. The rewritten prompt asks for each
discipline's work, its methods and outputs, never for role-play or writing in its voice.

## Check the environment

List what the rewritten prompt needs that this session lacks: data, a connector, a tool, a
permission, a machine. Do not downgrade the prompt silently to fit what is available; say
what is missing and how the user can provide it.

## When it does not pay

On a task where none of the lenses changes anything worth the effort, say so in one line
and return the prompt unchanged or with a small fix. That is a valid result.

## Propose the other lenses

Only on the default path, after the depth rewrite, add at most one line per other lens.
Each line says what would change and why in this case. Propose a lens only on a concrete
signal; when there is none, propose nothing.

Signals for altitude:

- the task is one step of a recurring process (every quarter, every release);
- its result feeds a decision or a meeting;
- it fixes one instance of a problem that recurs.

Signals for range:

- it involves people, behaviour or communication, not only data or code;
- its conclusion has to persuade someone;
- restated with verbs, it calls for a discipline other than the obvious one.

Propose neither for creative or exploratory work.

## Deliver

Write in the user's language. In order:

1. The lens answers, short, with facts marked apart from inferences.
2. The rewritten prompt in a fenced block. It stands on its own, so that it could be pasted
   into a fresh session: it names the material, the methods, the target, the check and where
   to stop, and keeps every constraint of the original.
3. What the environment lacks, if anything.
4. The lens proposals, if any.
5. One question: run the rewritten prompt, adjust it, or apply a proposed lens.

Run nothing of the task until the user answers.
