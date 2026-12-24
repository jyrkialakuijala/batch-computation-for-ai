# Batch: design

Status: design only, no code yet. Licence: Apache 2.0. Language: Rust. Platform: Linux with cgroup v2 and systemd;
helpers may also be Macs.
`batch` is a working name (see "Open questions").

## 1. Purpose

Run many batch computations, submitted mostly by AI agents, on one main computer with the help of a few others, so
that:

1. **The computer stays alive and usable.** No job can take down the desktop, an agent session or another job.
2. **Experiments stay easy to write.** An ordinary program that handles one item is a good job.
3. **The most precious project gets most of the machine**, and small jobs of other projects fill the rest.
4. **The newest question is answered first.** Old experiments lose relevance as new ones arrive.
5. **Humans can see the plan and intervene.**

### Words

| Word | Meaning |
|---|---|
| Item | One input, handled by one process |
| Batch | A program and its list of items, submitted together with `batch map` |
| Job | What the service starts and limits: one item of a batch, or one `batch run` command |
| Experiment | A named series of batches that ask the same question |
| Generation | One round of an experiment. The newest matters most |
| Pool | The resources of a computer that jobs may use |
| Reserve | The rest, kept free for people, agents and the operating system |
| Cap | A limit that the kernel enforces |
| Grant | What the service asks a job to stay within, a little below the cap |

### The failure this answers

Uncontrolled background jobs drove the load average above 700 and filled memory and disk. The windowing session
crashed and took all agent sessions with it. Two mechanisms matter:

- **Multiplied parallelism.** Every program assumes that it owns all hardware threads: 22 programs with 32 threads each
  give a load of about 700.
- **Shared fate.** A terminal tab, its agent and the agent's jobs share one control group. `systemd-oomd` kills whole
  groups, so a greedy job takes its agent with it.

### Not goals

| Not | Meaning | Instead |
|---|---|---|
| A cluster manager | One main computer and a few helpers (section 9). No shared file system, no containers, Linux only, except on some helpers (section 9.4) | A cluster scheduler |
| A workflow engine | No dependencies between jobs and no workflow language | A script or agent calls `wait`, then submits the next step |
| A security boundary | Limits stop accidents, not hostile programs. All clients have the same rights | Separate accounts or virtual machines |
| An experiment designer | It stores results and counts comparisons. It does not choose experiments, judge them or call AI models | The agent or the human |
| A service manager | Only work that ends. No servers, no timed tasks | systemd |

Hosting agent sessions would be an exception to the last row (see section 14).

## 2. Writing an experiment

### 2.1 The normal way: one program, one item

```
batch map --items items.txt -- ./generate --seed {}
```

Each line of `items.txt` is one item and replaces `{}`. Each item runs as its own process. The program handles its item
and exits. The item is passed as it is, without a shell, so spaces and quotes in it are safe. The service provides
everything else, with no code in the experiment:

| Property | How the service provides it |
|---|---|
| Parallel width | Runs more or fewer processes as resources change |
| Checkpoints | Skips finished items after an interruption |
| Progress | Counts finished items |
| Fair partial results | Shuffles the items |
| Comparison between versions | Matches the same items across versions |
| Memory limits | Learns the need per item, and retries with a larger cap |

To report results, the program prints a line on stderr with any keys it likes:

```
@batch score=0.913 bytes=48211
```

### 2.2 Promises to the experiment's author

1. **The program also runs without the service.** `@batch` lines are then just text, and every `BATCH_` variable is
   optional.
2. **Nothing has to be declared.** The project defaults to the enclosing repository, the experiment to the program's
   name, threads to 1, and memory to a learned value.
3. **Every item has its own output directory**, `$BATCH_OUTPUT`. It appears under its final name only when the item
   succeeds, so half-written results are never mistaken for finished ones.
4. **The adaptive interface (section 4) is for special cases only.**

### 2.3 A single command

`batch run -- ./train --config a.toml` behaves like the command itself: same output, same exit code. While it waits in
the queue it says so on stderr. An interrupt from the keyboard stops the job, but a terminal that disappears does not.

**A single command is not run twice by surprise.** It may have effects that must not be repeated, so it is restarted
after a crash or a memory failure only if it was submitted with `--restartable`. Items of `batch map` are always
treated as restartable.

### 2.4 Which form to use

| Case | Form |
|---|---|
| Independent items of about 1 s or more | `batch map`, nothing else |
| Items much shorter than 1 s | Let one item stand for a group of them |
| Slow start, such as loading a model; or a large shared cache | Adaptive job with `batch-worker` |
| One long computation | `batch run --restartable`, with checkpoints in `$BATCH_STATE` |

### 2.5 Results

- Each batch has one results file with a row per item: the item, the reported keys, program version, input hashes,
  computer, exit status, CPU time, elapsed time and peak memory. Small results belong here, not in many small files.
- An item's identity is its text (plus an occurrence number for repeated lines), not its position in the file.
- `$BATCH_SEED` is derived from the item's identity, so that it is the same in every version of the program.
- An item may run twice after a crash. Output is published by rename, so only one result counts. Effects outside
  `$BATCH_OUTPUT` are the program's own responsibility.
- An experiment that compares by `score` declares its direction with `--maximize score` or `--minimize score`. A score
  that is not a number counts as a failure. Without a direction, scores are shown but not called better or worse.

## 3. Parts

| Part | Role |
|---|---|
| `batch-core` | Protocol, scheduling rules, simulation. Pure: no clock, files, threads or system calls. |
| `batchd` | The service: admits, starts, measures, caps and stops jobs. |
| `batch` | Command line client and terminal timeline. |
| `batch-view` | Timeline in the browser (WebAssembly) or a native window. |
| `batch-worker` | Optional crate for adaptive jobs: worker pool, progress lines, checkpoints. |

`batch-core` maps (state, configuration, time, seed) to decisions. The same code schedules in the service, predicts in
the viewer, and runs in tests over thousands of simulated days. Keeping it pure is the one structural decision that is
hard to add later.

## 4. The adaptive interface

One grammar everywhere: `key=value`, with plain numbers in unprefixed SI units (seconds) and bytes. No library is
needed.

### 4.1 Job to system: lines on stderr

| Key | Meaning |
|---|---|
| `done`, `total` | Finished and total work items inside this job |
| `memory_min`, `memory_want` | Least memory that works, and the most that is useful |
| `grant` | "I have adapted to this grant" |
| `checkpoint` | "This checkpoint is safely on disk" |
| anything else | A result, stored in the results file |

A line starts with `@batch` and is written with one `write` of at most 4096 bytes. Long jobs report about once every
60 s. Jobs report facts; the system estimates the remaining time.

### 4.2 System to job: the control file

Its path is in `$BATCH_CONTROL`:

```
grant=7
cores=8
cores_used=7.6
memory=12000000000
memory_used=10400000000
vram=0
disk=20000000000
disk_used=3100000000
checkpoint=5
stop=0
```

- It holds **current state, not messages**. A job that misses updates still reads the right values.
- It is replaced atomically by rename, so a job reopens it by path at each read. Unknown keys are ignored.
- `grant` increases only when a granted limit changes, not when a measured value does.
- `checkpoint=5` means "have at least checkpoint 5 saved". `stop=1` means "save your state and exit".

### 4.3 Environment

| Variable | Meaning |
|---|---|
| `BATCH_OUTPUT` | Output directory of this item |
| `BATCH_SEED` | Seed derived from the item |
| `BATCH_STATE` | Private directory that survives restarts, for checkpoints |
| `BATCH_CONTROL` | Path of the control file |
| `TMPDIR` | Scratch directory on disk. Not `/tmp`, which may be held in memory |
| `OMP_NUM_THREADS`, `RAYON_NUM_THREADS` | Thread grant, for programs that know nothing else |

### 4.4 How an adaptive job behaves

- **Worker pool.** After each item, a worker compares the pool size with `cores`: it exits, starts another worker, or
  takes the next item. Items of 1 s to 10 s give a good reaction time.
- **Memory** divides into base + workers × memory per worker + cache. The system sets the total and the job chooses the
  split, because only the job knows what a cache miss costs. Before starting a worker, it checks that `memory_used`
  plus one worker's need fits in `memory`.
- **Results do not depend on the pool size.** Items are seeded by identity and combined in a fixed order.
- A job whose results depend on a size, such as a training batch size, declares that size fixed.

## 5. Resources and enforcement

Reports from jobs are advisory. The kernel's measurements decide.

### 5.1 Limits

- Each job runs in its own control group with a **hard memory cap** and no swap. Polling cannot catch a job that
  allocates gigabytes per second, so the cap is always in place.
- **The hard caps of all running jobs, and of the contained group (5.4), fit in the pool together.** Even if every job
  reaches its cap at once, the computer survives.
- The memory grant is about 10 % below the hard cap, so that a small overshoot is not fatal.
- CPU affinity makes `nproc` report the granted number. A process can undo its affinity, so the kernel's cpuset
  controller or a CPU quota backs it. The number of processes in a job is limited too.
- Jobs have a lower disk I/O weight than the desktop and the agents, where the kernel and the drive support it.
- Log files have a size limit, and scratch space, outputs and checkpoints count against a disk budget. No job starts
  when free disk space is below the reserve.
- **GPU:** one job at a time at first. The kernel's device memory controller does not cover every driver, so a VRAM cap
  cannot be assumed. Several GPU jobs at once require learned VRAM needs with a margin.

### 5.2 Changing a grant

- **Grow:** raise the kernel limit, then tell the job.
- **Shrink memory:** tell the job, wait until the release is *measured*, then lower the cap. Lowering it earlier can
  kill an obedient job. Memory goes to another job only after it has been measured as free.
- **Shrink cores:** tell the job. If they are needed at once, narrow the affinity immediately; the pool catches up.
- Grants grow slowly, about once every 60 s per job, and may shrink at once. This prevents oscillation.
- For `batch map`, none of this is needed: the service starts fewer or more items.

### 5.3 When a job does not comply

For most jobs the cap is all there is. An adaptive job whose grant shrinks gets these steps:

1. New grant and a grace period (initially 10 s).
2. Restricted CPU time.
3. `stop=1`.
4. `SIGTERM`, then the whole control group is killed.

Each program has an **obedience score**: a leaky integrator of its overshoot. Obedient programs get narrow margins;
unruly ones get wide margins and are stopped first.

Two measurement traps: reclaimable file pages are not disobedience, and `free()` may not return memory to the
operating system until the job calls something like `malloc_trim`.

### 5.4 Commands that were not submitted

A hook places the shell commands of all agents in **one shared, capped control group** with a fixed budget taken from
the pool. Separate caps per session would add up to more than the machine. When the group runs out of memory, a process
in it dies, never an agent, because agents run outside it. The agent is told how to submit properly. Commands are
contained, not refused, because refusals cost retries and tokens.

Work done by other daemons, such as a container engine or a local model server, escapes all these caps. Such daemons
need a limit of their own, which is subtracted from the pool.

### 5.5 Failures and retries

| Outcome | Response |
|---|---|
| Killed at the memory cap | If restartable, retry with twice the cap, at most three times and within the project's limit. The rest of the batch learns from it |
| Exit code 75 ("stopped early, run me again") | Run again, but only if `done` or `checkpoint` advanced; otherwise a failure |
| Stopped by the system, or lost in a crash | Return to the queue if restartable; otherwise report it as interrupted |
| Needs more than any computer has | Refused at submission, or failed with that reason |
| Any other error | Failure, no retry |
| Killed on request | Never restarted |

## 6. Scheduling

### 6.1 Shares

Set by a human, in one file:

```toml
[projects.precious]
share = 90

[projects.default]        # all other projects together
share = 10
job_memory_max = 8e9      # bytes
job_cores_max = 2
```

- A project is charged for its **largest** share of any resource (dominant resource fairness), measured as a leaky
  average with a time constant of 3600 s. An idle project therefore builds up no lasting credit.
- Unused share is lent out. Cores can be lent freely. Memory is lent only to adaptive or restartable
  jobs, which includes every `batch map`.

### 6.2 Interactive reserve

At least 10 % of every resource of the main computer is kept out of the plan for interactive work. A helper that nobody
works at needs only a small reserve for its operating system.

- **Cores** are reserved as whole physical cores, since two hardware threads of one core compete: 2 of 16 cores, for
  example. They are lent while the user is away and taken back at the first sign of activity.
- **Memory** is the larger of 10 % and measured interactive use plus a margin. It is never lent.

### 6.3 Order within a project

1. **Newest generation first.** Each newer generation halves the weight of the older ones. Relevance decays by
   generations, not by hours.
2. **Between batches: the smallest size × expected time first**, so that small work starts early and fills gaps.
3. **Within a batch: shuffled order**, the same in every generation. Smallest-first is not used here, because it would
   make partial results unrepresentative.
4. **Large jobs do not starve.** A waiting large job gets a reserved start time, and smaller jobs may pass it only if
   they are expected to finish before then (backfilling). A job that overruns into the reservation is stopped.

**What makes a new generation:** submitting the experiment again with a changed program, or `update --rerun` (7.1).
Adding items extends the current generation and runs only the new items.

Jobs of old generations are the first to be stopped unless nearly done; interrupted ones are dropped; very old queued
ones expire, visibly, with their command lines kept. `--keep` exempts baselines and important runs from all of this.

### 6.4 How many jobs at once

There is no fixed number. A job starts when all its resources fit. The system learns each program's speed at different
widths and memory sizes, and gives free resources where they add the most progress within the shares. It stops adding
jobs when total progress no longer rises, for example because memory bandwidth is saturated.

Illustration for 16 physical cores with 32 hardware threads, with a pool of 28 threads and 100e9 bytes:

| Project | Jobs | Each | Total |
|---|---|---|---|
| precious | 5 | 5 threads, 17e9 bytes | 25 threads, 85e9 bytes |
| others | 3 | 1 thread, 3e9 bytes | 3 threads, 9e9 bytes |

The remaining 6e9 bytes are the budget of the contained group (5.4).

### 6.5 Timing measurements

Shares bound cycles, not interference: memory bandwidth, shared cache and heat are still shared. A job marked
`--exclusive` runs alone while other jobs are frozen, up to a stated time limit. Frozen jobs keep their memory, so the
exclusive job must fit beside them.

It is pinned to the same cores every time. Some processors have several level 3 caches, possibly of different sizes, so
placement alone can change a timing. CPU time is recorded for every job.

### 6.6 Useful answers from unfinished batches

- Generations are compared on the items both have finished.
- The digest shows counts ("newer is better on 41 of 50 shared items"). The service never stops a batch because of its
  scores. That decision belongs to an agent or a human.
- Slow items finish last, so early results favour fast ones. Reports count items still running, failed or timed out.

### 6.7 Peeking and stopping early

An agent can look at an unfinished experiment and stop it when the rest would add nothing.

```
batch peek generate
batch wait generate --done 50
batch stop generate --reason "worse than version 7 on almost every item"
```

`peek` returns a short digest at once and never disturbs the running work:

```
question=Is the new filter better than version 7?
done=60
total=200
running=8
failed=1
shared=58
better=6
worse=52
final_better_low=8
final_better_high=41
looks=3
time_left=5400
rows=/data/batch/4812/results
```

- **It answers "can the rest change the conclusion?"** `final_better_low` and `final_better_high` are a predicted range
  for the final count of better items. Shuffled order makes this prediction possible. Here even the high end is far
  below half of 200, so the remaining items cannot be expected to change the answer.
- **The range is cautious.** Finished items are not quite a fair sample, because slow ones are missing. Items that have
  started but not finished therefore count as unknown, in both directions.
- **It shows what is missing:** items still running, failed or timed out, since slow items may differ from quick ones.
- **One long computation** has no items. It prints `score` repeatedly, and `peek` returns a thinned curve over time.
- **No polling.** `wait --done 50` returns when 50 items are finished, or earlier if the batch fails or ends.
- **The question is optional.** `--question` stores one sentence at submission. It reminds an agent that has lost its
  context what the experiment was for, and tells a human the same.
- **A mistaken stop is cheap.** `stop` keeps all results, and the experiment can be continued later. Agents should use
  `stop`, not `kill`.
- **The record stays honest.** Results are marked as stopped early, with the reason and the number of looks. The
  predicted range must stay valid under repeated looks; until it does, the digest shows only the counts.
- **Protected work.** `stop` refuses work marked `--keep` unless `--force` is given.

The service informs, and the agent decides. "Clearly worse" is not the same as "no new information": a losing experiment
may still show *where* it loses, and only the agent knows whether that matters.

### 6.8 Learning

- Duration, memory, speed-up and overshoot are learned per program with leaky integrators and regularized fits.
- Run times are assumed heavy-tailed. Predictions are intervals, not single numbers.
- Prediction errors are pooled with a 3-norm, between the mean and the maximum.
- Learning beyond simple averages runs as an ordinary low-priority job, never inside the service.

## 7. Programs and checkpoints

### 7.1 Replacing a binary

```
batch update generate target/release/generate
```

- The service keeps its own copy of each version, identified by hash, and binds an item to a version **when it starts**.
  A rebuild alone changes nothing.
- All queued work of that program in that project gets the new version and keeps its ids, arguments and places. Running
  items keep their version. `--previous` goes back.

There are two kinds of change:

| Change | Command | Effect |
|---|---|---|
| A fix that leaves finished results valid | `batch update` | The same generation continues with the unfinished items |
| A new idea to compare with the old one | `batch update --rerun` | A new generation starts from the first item, in the same order, and the old one fades |

Only the second can be compared with the old version, because a comparison needs items that both have finished.

- **Trial:** one item runs first. The rest are released at its first success or after 60 s without failure, so that a
  long item does not block the batch. If it fails, the rest are held and the agent gets one message.
- Every result records its version, and digests state any mix of versions.
- Scripts, configuration and data can still change while work is queued. Files declared with `--input` are copied
  at submission, updated together with the binary, and their hashes are recorded with the results. Undeclared
  ones are a known risk.

### 7.2 Checkpoints

- For `batch map`, finished items are the checkpoint, and nothing else is needed.
- For one long computation submitted with `--restartable`, the system runs **the same command again**.
  The job continues from `$BATCH_STATE`, or starts from the beginning if it is empty. It saves its own state, including
  any random generator state.
- A save goes to a temporary file, then `fsync`, then rename. The previous checkpoint is kept.
- The interval follows Young's formula, `sqrt(2 × save time × mean time between interruptions)`, with learned inputs.
- A checkpoint carries a fingerprint of program, arguments and inputs. A mismatch refuses to resume.
- Saves are staggered. Obsolete checkpoints are the first files deleted when disk space is short.

When something must be stopped, the system prefers the job that loses the least work.

## 8. The service

- A system service, started at boot, running jobs as the user. It does not depend on a desktop or a terminal.
  A user service with "linger" is the alternative without administrator rights, with weaker isolation.
- The queue is on disk and survives a crash or reboot.
- **If the service crashes, jobs continue.** The kernel holds their caps, and the restarted service finds them through
  their control groups. Jobs write to files, not pipes, because a broken pipe would kill them.
- **If the service is down, clients say so and fail.** They never start the work uncapped instead.
- **No crash loops.** Jobs that were running when the machine went down return one at a time with tighter caps.
- **Secrets.** Agents' environments may contain keys. Only an allowed list of variables is stored with a job; others
  must be named explicitly, and their values are never logged.
- The service has a fixed memory budget and protection from the out-of-memory killer.
- GPU access must not depend on the desktop session: the account may need membership in the group that owns the device.
- Agent sessions must not share a control group with a terminal tab or with jobs. Whether the service hosts them is open
  (section 14).

## 9. Helper computers

Other computers nearby can take over much of the work: old Mac minis, or machines with several times the memory of the
main computer. The design assumes up to about 8 helpers. That is a size to test with, not a limit in the code.

"Main" means the computer where the person sits, where the queue lives and where the main GPU is. It does not mean the
largest one.

### 9.1 Placement: helpers first

Work that fits on a helper goes there by default. The main computer stays free for the person, the agents and its GPU.

1. **Find where the item fits**, after each computer's own reserve. Memory usually decides. It does not add up: every
   item must fit in one computer.
2. **Prefer helpers, and among them the smallest that fits**, so that large helpers stay available for large items. A
   large helper with nothing large waiting takes small items too. Borrowed computers (9.5) are the exception.
3. **Use the main computer** for work that needs its GPU, for `--exclusive` timing runs, for programs that cannot be
   moved, and when helpers would delay the result noticeably. Noticeably means, initially, that the whole batch or job
   would take more than twice as long. A slow helper is fine for one item among many.
4. **Do not wait for stragglers.** When only a few items of a batch remain on slow helpers, they are also started on a
   faster computer, and the first complete result counts.

Copying counts as part of the time. Shares count over all computers together, and the most precious project chooses its
place first.

An item may be larger than the main computer. If the only computer that can hold it is away, the item waits, and `wait`
and `list` say which computer it is waiting for.

### 9.2 How it works

- **The main computer owns the queue** and lends items to helpers. Helpers never talk to each other.
- **Each helper runs its own `batchd`**, with its own caps and reserve. It stays protected when the connection drops.
- **SSH is the only connection**, always opened by the main computer. Helpers hold no key to the main computer. A key
  that may submit work can run any program on the helper, so helpers should hold nothing private.
- **A package** is a directory named by its hash, with the program and the files declared by `--input`. Only missing
  files are copied, and old packages are deleted when the helper's disk fills up.
- **Results** are copied back and checked by hash before the helper deletes them.
- **A silent helper** loses its items after a time that depends on their expected duration. They return to the queue. If
  an item then finishes twice, the first complete result counts.
- **If the main computer goes away**, helpers finish the items they have and keep the results until it returns.
- Only restartable work is lent to helpers.

### 9.3 Different computers

- A helper reports its architecture, processor features, memory and disk. A program built for the main computer's own
  processor may fail elsewhere, so helpers need a portable build. A program can have one build per architecture.
- **Trial:** each program first runs one item on a new helper. If it fails there but works on the main computer, the
  program is marked as not movable, usually because of an undeclared input, and the agent is told. If both succeed but
  the results differ, that is reported too.
- Floating-point results can differ between processors. Generations are compared on items that ran on the same kind of
  computer, or after repeated items have shown that the results agree.
- Helpers may sleep when there is no work and be woken over the network. Idle old computers also use energy.

### 9.4 Macs

macOS has no equivalent of the kernel limits this design relies on. There are three ways to use a Mac:

| Way | Suits | Protection |
|---|---|---|
| Linux installed directly | Intel models | Full |
| Linux in a virtual machine of fixed memory size | Processor work on Apple silicon | Full inside it, and its size is a hard cap |
| `batchd` running natively on macOS | GPU work on Apple silicon | Weaker: memory is measured and offenders are killed, with no hard cap |

- The native way is needed because programs that use Apple's GPU interface (Metal) run on macOS itself. They must be
  written for it: a CUDA program does not run there.
- The weaker protection is acceptable only on a helper that nobody works at. A crash there costs a restart and some
  repeated items, not a desktop full of agents. It runs one GPU job at a time, with a wide margin.
- Processor and GPU share one memory on Apple silicon. `vram` is then part of `memory` and must not be counted twice.
- The virtual machine and native work also share that memory, so the size of the virtual machine is subtracted from what
  native jobs may use.

### 9.5 Borrowing a computer from a local AI model

A large helper may normally serve a local AI model. While the model runs, that computer takes **no jobs at all**. For a
big job that fits nowhere else, Batch may borrow the whole computer:

1. Wait until the model has been idle for `idle_time` without a break, initially 180 s. Check once more, then stop it. A
   model that is answering is never interrupted.
2. Check by measurement that its memory is free. If it is not, give up and start the model again.
3. Run the big job alone. Other big jobs that are waiting follow directly, so that the model is reloaded only once.
4. Start the model again and check that it answers.

```toml
[helpers.studio.resident]
stop = "..."              # commands written by the human
start = "..."
ready = "..."             # succeeds when the model answers
idle = "..."              # succeeds when no request is running or waiting
idle_time = 180           # seconds
loan_max = 28800          # seconds
between_loans_min = 14400 # seconds
```

- **One idle moment is not enough.** An agent pauses between requests while it runs tools, so the model must stay idle
  for a while. The idle check runs about once per second, and any request starts the wait again.
- **A busy model wins.** The big job stays in the queue, and `list` and `wait` say that it is waiting for the model to
  become idle. Only a human can force the loan.
- **A small gap remains.** A request that arrives just as the model stops will fail, so clients must be able to retry.
- **Batch does not manage the model.** It only runs these commands, so it remains a manager of work that ends.
- **The model always comes back.** The helper itself records the loan on disk and restores the model after a failure, a
  reboot or a lost connection, without waiting for the main computer.
- **A loan has a limit.** A job expected to need longer than `loan_max` is not started without a human's consent. At the
  limit, a job that can save a checkpoint does so and continues in a later loan; any other is stopped.
- **Agents that use the local model do not submit computations.** Agents that use a cloud model do. The agent that waits
  for a big job therefore never loses its own model to that job. This is a convention: agents on the local model are
  simply not told about `batch`, and heavy commands they start anyway are contained (5.4).
- **Agents on the local model pause during a loan.** Their sessions stay, and they continue when the model is back.
- **Jobs do not call the local model.** If that is ever wanted, they must be able to declare it, so that a loan and such
  a job never overlap.
- The time to stop and reload the model counts as part of the cost of the job.
- An ordinary big program runs in a Linux virtual machine that is started for the loan with most of the memory. A
  program for Apple's GPU needs the native way (9.4).
- Loans are shown on the timeline, planned ones too. A human can refuse one, or end one early.

## 10. The API

One interface for every client: command line, agents and visualizer. It is unprotected: no passwords, tokens or roles.
It is a Unix socket that only the user's account can open, not a network port, because web pages can often reach local
ports and `submit` runs any command.

A message is one `key=value` per line and ends with a blank line. A newline inside a value is escaped.

```
submit
project=main
program=generate
arg=--seed
arg={}
items=/data/items.txt

```

```
batch=4812
state=queued
start_estimate=840

```

| Verb | Effect |
|---|---|
| `submit` | Add a job or a batch of items. A client's request id makes retries safe |
| `update` | Replace a program's binary |
| `stop` | Start no more items, save checkpoints and exit; results are kept and work can be continued |
| `kill` | End at once, do not restart |
| `move` | Move to the top of the project, or run next on the whole machine |
| `share` | Change a share for a limited time |
| `wait` | Block until work ends, a number of items is done or a time limit passes, then return a digest |
| `peek` | Return partial results at once, as a short digest |
| `list`, `timeline` | Current work; past and planned work |
| `watch` | Current state, then every change |

- **`wait` has a time limit**, because agents' tool calls do. At the limit it returns a partial digest.
- **The digest is short.** It groups failures by cause, with one example and one log path for each group.
- Error messages contain the corrected command where possible.
- `move` and `share` are meant for humans. Agents could call them, so every intervention is logged and shown.
- Permanent shares live only in the file.
- Actions name an id, never a position in a list. The command line also accepts an experiment's name, which means its
  newest generation in the current project, and prints the id it acted on.
- `update`, `stop` and `kill` affect only the named project.
- A client that reads too slowly is disconnected; the service never waits for it.
- After a human kill, `wait` returns `by=human` and a reason, so that the agent does not submit the work again.

## 11. The visualizer

A programme guide from 1 day in the past to 3 days in the future.

- Each computer has a band, the main one on top, and each project is a channel within it. The height of a band is that
  whole computer.
- A block's thickness is its thread count, and it changes as the grant changes.
- Colour is the project; paler shades are older generations. A batch is one block that can be opened.
- Blocks fill as items complete, with speed and expected finish. Stalled jobs are highlighted.
- Memory, VRAM and disk have their own strips, with the grant as outline and the use as filling. A job with one thread
  and 60e9 bytes must not look harmless.
- The past shows failures, kills, checkpoints, reboots and human interventions.
- The future fades with uncertainty, computed from several hundred simulated futures.
- **The picture is stable.** Planned blocks move only when the difference matters, not at every update.
- Old plans are kept, to compare planned with actual.

**Interventions:** stop, kill, move to top, run next, temporary share, and "give me my computer", which frees half the
machine for an hour. Each is previewed on the timeline first. None bypasses the memory caps.

**What-if:** shares and imaginary jobs can be changed in the page without touching the real queue.

**Connection:** a browser cannot open a Unix socket, so `batch-view` serves the page and relays messages. It listens on
the local machine only, uses a random token in its address, rejects requests from other websites, and never relays
`submit`.

**Terminal:** `batch timeline` shows the same plan when the desktop is dead, and every intervention is also available
from the command line.

## 12. Testing

Up to about 30 % of the effort goes into tests and benchmarks.

- **Survival test:** many jobs that each start a thread per hardware thread, allocate without limit, fill the disk and
  ignore `stop`. The desktop stays responsive, and no agent session or innocent job dies. It runs in a virtual machine
  until it passes there.
- **Simplicity test:** an existing experiment becomes a `batch map` without changing its source, and still runs by hand.
- **Service torture test:** kill `batchd` at random moments. No job is lost, counted twice or left without a cap.
- **Checkpoint torture test:** kill at random moments, resume, compare with an uninterrupted run. Deterministic jobs
  must match bit for bit.
- **Helper test:** disconnect, reboot and fill up helpers at random moments. No item is lost or counted twice.
- **Loan test:** interrupt every step of a loan, including by a power loss. The model always comes back.
- **Simulation:** thousands of days with bursts, crashes and misbehaving jobs, using heavy-tailed durations and arrivals
  with 1/f spectra.
- **Replay:** recorded days under different rules. Measures: time to the first useful answer, share accuracy,
  utilization, wasted work, prediction error.

Random numbers come from xoshiro256** seeded through splitmix64, wrapped in one place.

## 13. Stages

1. **Guardian.** The service, hard caps, admission, two share levels, the contained group for agent commands, learned
   peak memory with retries, the results file, and the commands `run`, `map`, `wait`, `list`, `peek` (counts and
   scores only), `stop` and `kill`. Results record the computer, and absolute paths in arguments cause a warning.
   Survival, simplicity and service torture tests.
2. **Fast iteration.** `update` with trials, generations, comparisons between them in `peek`, `--input`,
   checkpoints for long computations, backfilling.
3. **Helpers.** Packages, SSH connection, helpers-first placement, helper test. Linux helpers and virtual machines, then
   loans.
4. **Visibility.** Terminal timeline, `move` and `share`, then `batch-view` with interventions and what-if.
5. **Elasticity.** Control file, changing grants, `batch-worker`, lending reserved cores, several GPU jobs at once,
   native macOS helpers.
6. **Learning.** Speed-up and memory curves, better predictions, and the predicted range in `peek`, valid under repeated
   looks.

`batch-core` is pure from stage 1. A resource limit on a systemd slice can give part of stage 1 before any code exists.

## 14. Open questions

Assumed here, not yet confirmed:

- Unsubmitted heavy commands are contained, not refused.
- Side projects keep their 10 % while the precious project runs large jobs, rather than waiting for it to finish.
- Installation as a system service, which needs administrator rights once.
- Agent sessions are not hosted by the service. A small separate tool starts each one in its own systemd unit, which
  keeps the scope clean. Until it exists, this can be done by hand.

To find out:

- **Name.** `batch` is already a command on many Linux systems, from the `at` package.
- Which existing experiment is converted first, for the simplicity test.
- Whether big jobs on a large Mac need its GPU. If so, native macOS helpers move before stage 5.
- Good starting values for the first memory cap, the contained group's budget and the disk reserve.
