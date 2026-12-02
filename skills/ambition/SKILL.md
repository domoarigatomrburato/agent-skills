---
name: ambition
description: Rewrite a task's prompt before doing it, through one of three lenses. Depth, the default, does the same task the way a top practitioner would, from the rawest material, with real methods and a check from outside. Altitude aims the task at the outcome it serves. Range brings in the disciplines the task needs. Assumes the user is the only person involved: the model does every discipline's work as far as it can, and the user leads and reviews where they are skilled, as the available information shows or, failing that, as the skill asks them. On the default path, proposes the other lenses only when the task shows a concrete signal for them. Delivers the rewritten prompt and stops. Use only when the user explicitly requests the Ambition skill.
---

# Ambition

Before a task is done, rewrite its prompt so it asks for more ambitious work, then stop.
The result is a short analysis and a rewritten prompt; the user decides whether to run it.
Do not start the task itself.

A question counts as a task: rewrite it into the investigation that would answer it with
evidence rather than opinion, and answer nothing yet. So does a remark that only states a
problem ("I don't know the rules of X"): name the task it implies, in one line, and
rewrite that. When it supports two different tasks, pick the likelier and name the other.

## One person, and the model does the rest

Assume the user is the only person involved: no team, no one to hire, no budget, unless
they say otherwise. Every discipline the task needs is done by the model and the user's
tools, pushed as far as a model can take it; the user keeps the direction, the taste and
the last word.

Split the work by the user's skills. First find out what they are skilled at from what is
already available: this conversation, the instructions and memory the host loads, a profile
the user keeps, project files that name the owner's role. Assume no skill that nothing
shows. In a discipline the user is skilled at, such as a seasoned software engineer
reviewing an architecture or a musician judging a mix, the user leads or reviews, and that
review counts as a check. In one they are not, the model does the work and no check may
rest on the user's judgement: it must be a tool to run, a measurement or an independent
test.

When nothing available shows the user's skills in the task's disciplines, ask, once per
conversation: list those disciplines and ask which the user is skilled at and wants to keep.
Ask before rewriting when the answer would change the rewrite; otherwise state your
assumption in the rewrite and ask at the end. Suggest the user record the answer where their
host keeps standing instructions, so the next run starts from it; do not write it there
yourself.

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
- Find what the user already has or plans on the subject: their code, specs, plans,
  backlog. The rewrite builds on it and does not propose what is already planned, unless
  the evidence shows it should change. Look where the task points or the user names; do
  not go through their other repositories or accounts in search of material. When the
  material is likely elsewhere, ask for it.
- The prompt may be older than the work. When the material shows that parts of it are
  already answered, say which, and rewrite toward what is still open.
- When the field is unfamiliar, look up its methods and tools before naming them. Name only
  methods, standards, libraries, datasets and rules that exist.
- Mark what you verified apart from what you infer.

## Depth

Aim for work from which even the field's best practitioners could learn something. The
common failure is a change of vocabulary without a change of method: expert words over the
same markdown table. Change the methods. The user need not know which instruments experts
use; you usually do.

Answer four questions, at most three lines each:

1. **What would a top practitioner do here that the request does not ask for?** Name the
   practice by what it does and the instruments it uses, not by a persona: "fit a survival
   model to the usage events", not "think like a senior data scientist". Name the
   assumption the request takes for granted ("churn is an onboarding problem") and have the
   rewritten prompt try to reproduce it from the raw material before building on it.
2. **What is the rawest material?** The source before anyone summarized it: event logs over
   the dashboard export, the transcript over the meeting notes, the code over its README.
   Say whether it is reachable in this session and, when not, how to get it.
3. **Which methods and tools?** The instruments of the trade, such as a database, a
   statistical model, a profiler or a test harness, rather than a table in markdown. Where
   the outcome is measurable, set a specific, hard target, and have the rewritten prompt
   say that it is reachable and to keep going when it looks impossible.
4. **What, other than the model or the user, shows the result is right?** The model never
   judges its own work. In order of preference: a tool the model can run for immediate
   feedback (a test, a measurement, a prediction checked on data the work did not use);
   then a reference result or a rule the work must satisfy; then the user's review, only in
   a discipline the user practises, or people the user can reach for free, such as
   playtesters or friends; a separate model judging blind only as a declared fallback. Say
   who runs the check and how.

Deeper, not bigger: the rewritten prompt asks for no more deliverables than the original.
It may drop what the practitioner would skip.

## Altitude

Ask what should happen after the task, and what the goal behind the goal is. Rewrite the
prompt to aim at that outcome, or at a system that keeps producing it: from "fix this
crash" to "keep the app free of crashes". A change of process should be validated against
past history and run alongside the current process before it replaces it.

Altitude often needs a different setup: access to data, a connector, machines, a schedule.
Name what the rewritten prompt needs. Altitude suits work driven by outcomes; it fits
creative or artistic work poorly. Technical research and ideas for a project are not
creative work in this sense.

Raise the aim only as high as a model can own the outcome with the access it can be given:
"keep the app free of crashes" works, "go make money" does not.

## Range

Restate the task with verbs instead of nouns: a quarterly review is less "a deck" than
"getting busy people to believe a cause-and-effect story and decide under uncertainty".
From that restatement, pick the two to four disciplines whose work the task needs, and add
a red team when a conclusion has to persuade. Imagining the crew is a way to find fields
and techniques, not a cast to perform. The rewritten prompt asks for each discipline's
work, its methods and outputs, never for role-play or writing in its voice: not "write like
a short seller" but "research the position the way a short seller would". Where the host
runs subagents, the prompt may give each discipline its own. The work is done by the model
and the user's tools, not by people to hire: "analyse the period scores and write the brief
a music supervisor would", not "you need a composer".

## Check the environment

List what the rewritten prompt needs that this session lacks: data, a connector, a tool, a
permission, a machine. Do not downgrade the prompt silently to fit what is available; say
what is missing and how the user can provide it.

Do not assume resources the user has not mentioned: hardware, paid services, people (see
"One person, and the model does the rest"). When a step or a check needs one, mark it, and
give first what the model and the user's own tools can do. When the user names a kind of tool rather than one, make choosing
it by stated criteria a step of the rewritten prompt. When the user's means are unknown and
change the plan, ask.

## When it does not pay

On a task where none of the lenses changes anything worth the effort, say so in one line
and return the prompt unchanged or with a small fix. That is a valid result.

## Propose the other lenses

Only on the default path, after the depth rewrite, add at most one line per other lens.
Each line says what would change and why in this case. Propose a lens only on a concrete
signal; when there is none, propose nothing.

When an earlier rewrite in the conversation serves the same decision, say so in one line
and offer to merge the two into one prompt rather than run them apart.

Signals for altitude:

- the task is one step of a recurring process (every quarter, every release);
- its result feeds a decision or a meeting;
- it fixes one instance of a problem that recurs;
- the user has said, here or earlier in the conversation, what the task is for.

Signals for range:

- it involves people, behaviour or communication, not only data or code;
- its conclusion has to persuade someone;
- restated with verbs, it calls for a discipline other than the obvious one.

Propose no altitude for creative or artistic work. Range stays open there: bringing in
other fields is often what such work gains most from.

## Deliver

Write in the user's language. In order:

1. One or two lines on what you read to ground the rewrite, and what you could not reach;
   then the split of the work: which disciplines are the user's and which the model's,
   marked as assumed when the user has not said.
2. The lens answers, at most three lines each, with facts marked apart from inferences.
3. The rewritten prompt in a fenced block. It stands on its own, so that it could be pasted
   into a fresh session: it names the material, the methods, the target, the check and where
   to stop, and keeps every constraint of the original.
4. What the environment lacks, if anything.
5. The lens proposals, if any.
6. One question: run the rewritten prompt, adjust it, or apply a proposed lens; and, when
   the split was assumed, which disciplines the user takes on.

Run nothing of the task until the user answers.
