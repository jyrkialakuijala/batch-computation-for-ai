# Batch: design

Status: design only, no code yet. Licence: Apache 2.0. Language: Rust. Platform: Linux with cgroup v2 and systemd;
helpers may also be Macs.
`batch` is a working name (see "Open questions"). Revision 2, 2026-12-24. Where the documents differ, this one decides.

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
| Job | What the service starts and limits: one item, or one `batch run` command |
| Attempt | One try at a job. Attempts are numbered from 1 |
| Experiment | A named question, asked in one or more generations |
| Generation | One program version applied to one list of items. The newest matters most |
| Batch | The work of one generation, as submitted with `batch map`. Added items join the same batch |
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
| A cluster manager | One main computer and a few helpers (section 9). No shared file system, no containers, Linux only, except on some later helpers ([LATER.md](LATER.md)) | A cluster scheduler |
| A workflow engine | No dependencies between jobs and no workflow language | A script or agent calls `wait`, then submits the next step |
| A security boundary | Limits stop accidents, not hostile programs. All clients have the same rights | Separate accounts or virtual machines |
| An experiment designer | It stores results and counts comparisons. It does not choose experiments, judge them or call AI models | The agent or the human |
| A service manager | Only work that ends. No servers, no timed tasks | systemd |

Hosting agent sessions would be an exception to the last row (see section 14).

### What exists already

| Tool | What it already does | What is missing for this purpose |
|---|---|---|
| `systemd-run`, slices | Hard caps for single commands | A queue, shares, results |
| Slurm, HTCondor | Queues, caps, fair shares, many computers | Works from limits that users declare; built for administered clusters, not for a desktop with agents |
| GNU parallel | One process per item, resuming, remote computers over SSH | One caller at a time: nothing is shared between agents |
| Snakemake, Nextflow | Dependencies, skipping finished work | Protection of the desktop, priority between projects |
| HyperQueue, pueue | Light queues, written in Rust | Learned memory caps, generations, containment of unsubmitted work |

New here is the combination: containing work that nobody submitted, learning limits instead of asking for them, and
letting old generations fade.

## 2. Writing an experiment

### 2.1 The normal way: one program, one item

```
batch map --items items.txt -- ./generate --seed {}
```

Each line of `items.txt` is one item and replaces `{}`. Each item runs as its own process. The program handles its item
and exits. The item is passed as it is, without a shell, so spaces and quotes in it are safe. The service provides
everything else, with no code in the experiment. For several parameters, separate them with tabs and use `{1}`, `{2}`
and so on:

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
   name (for `python3 sweep.py` and other interpreters, the script's name), threads to 1, and memory to a learned value.
   `--experiment NAME` sets another name.
3. **Every item has its own output directory**, `$BATCH_OUTPUT`. It appears under its final name only when the item
   succeeds, so half-written results are never mistaken for finished ones.
4. **The adaptive interface (section 4) is for special cases only.**

### 2.3 A single command

`batch run -- ./train --config a.toml` behaves like the command itself: same output, same exit code. It first prints its
job id on stderr, and says there when it waits in the queue.

- **The job does not depend on the client.** Ctrl-C at a terminal stops the job. If the client disappears in any other
  way, such as a closed terminal or an agent's time limit, the job continues.
- **Repeating a command does not start it twice.** If the same session submits the same command in the same directory
  while the first is still queued or running, the client attaches to the existing job and says so. `--new` starts a
  second one.
- **A job is not run twice by surprise.** A single command may have effects that must not be repeated, so it is
  restarted only if it was submitted with `--restartable`. Items of `batch map` are always treated as restartable.
- **Jobs do not submit jobs.** A job that calls `batch run`, `map` or `wait` gets an error that says why. Otherwise all
  places could fill with jobs that wait for their own children.

### 2.4 Which form to use

| Case | Form |
|---|---|
| Independent items of about 1 s or more | `batch map`, nothing else |
| Items much shorter than 1 s | Let one item stand for a group of them |
| Slow start, such as loading a model; or a large shared cache | Adaptive job with `batch-worker` |
| One long computation | `batch run --restartable`, with checkpoints in `$BATCH_STATE` |

### 2.5 Results

- Each batch has one results file with a row per item: the item, the reported keys, and what the service knows: job,
  generation, attempt, submitter, times of submission, start and end (UTC), program version, input hashes, computer,
  exit status, cause of failure, CPU time, elapsed time and peak memory.
- The service's own columns start with `batch_`. Programs may not report keys that start with it, or the protocol keys
  of section 4.1.
- One item may report up to 64 keys. A repeated key keeps its last value and a thinned history. Anything beyond the
  limit is dropped, and the digest says so once.
- An item's identity is its text (plus an occurrence number for repeated lines), not its position in the file.
- `$BATCH_SEED` is derived from the item's identity, so that it is the same in every version of the program.
- An item may run twice, but **only one attempt counts**: the first one that the main computer's journal records as
  complete (section 8.1). Effects outside `$BATCH_OUTPUT` are the program's own responsibility.
- An experiment that compares by `score` declares its direction with `--maximize score` or `--minimize score`. A score
  that is not a number counts as a failure. Without a direction, scores are shown but not called better or worse.

### 2.6 Where things are stored

```
<root>/<project>/<experiment>/g<generation>/results
<root>/<project>/<experiment>/g<generation>/<item key>/a<attempt>/{output,state,log,about}
```

The item key is a hash of the item's identity. `about` names the item, job, version and computer, so that a file can be
traced back without the service.

| Record | Kept | Deleted first when disk is short |
|---|---|---|
| Scratch files | Until the attempt ends | - |
| Checkpoints | Until the job completes | 1. those of faded generations |
| Outputs of failed attempts | 7 days | 2. |
| Logs | 30 days, with a size limit | 3. |
| Program versions and declared inputs | While a job or a kept result refers to them | 4. unreferenced ones |
| Outputs of finished items | Until a human or agent deletes them | Never automatically |
| Results files, journal of past jobs, old plans | Always, compacted | Never automatically |

`--keep` protects every record of a batch.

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

`batchd` is one program with two roles, main and helper. Everything that touches the kernel is behind one interface, so
that another operating system needs a new implementation of that interface and nothing else.

**Scale.** The design aims at 1,000,000 queued items and 100,000 items in one batch. The scheduler therefore works on
batches and draws items from a fixed shuffled order, and its cost per decision does not grow with the number of items.

## 4. The adaptive interface

One grammar everywhere: `key=value`, with plain numbers in unprefixed SI units (seconds) and bytes. No library is
needed.

### 4.1 Job to system: lines on stderr

| Key | Meaning |
|---|---|
| `done`, `total` | Finished and total work items inside this job |
| `memory_min`, `memory_want` | Least memory that works, and the most that is useful |
| `revision` | "I have adapted to this revision of the control file" |
| `checkpoint` | "This checkpoint is safely on disk" |
| anything else | A result, stored in the results file. Names use `a-z`, `0-9` and `_` |

A line starts with `@batch` and is written with one `write` of at most 4096 bytes. Long jobs report about once every
60 s. Jobs report facts; the system estimates the remaining time.

### 4.2 System to job: the control file

Its path is in `$BATCH_CONTROL`:

```
revision=7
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
- `revision` increases only when a granted limit changes, not when a measured value does. `cores`, `memory`, `vram` and
  `disk` are grants, not caps.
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
  allocates gigabytes per second, so the cap is always in place. When it is reached, the whole job is killed
  (`memory.oom.group`), never only one of its processes.
- **The hard caps of all running jobs, and of the contained group (5.4), fit in the pool together.**
- **Admission also checks what is measured.** A job starts only if the memory that is really free covers its cap, since
  memory can stay occupied after a job has ended.
- Each job has its own `/tmp` and `/dev/shm`, removed when it ends. Files there are held in memory and would otherwise
  outlive the job.
- The memory grant is about 10 % below the hard cap, so that a small overshoot is not fatal.
- **Needed memory** means memory that the kernel cannot reclaim: anonymous, shared and kernel memory. File cache is not
  counted, neither in learning nor in the reported peak, because it would make every job that reads files look as if it
  needed its whole cap.
- CPU affinity makes `nproc` report the granted number. A process can undo its affinity, so the kernel's cpuset
  controller or a CPU quota backs it. The number of processes in a job is limited too.
- Jobs have a lower disk I/O weight than the desktop and the agents, where the kernel and the drive support it.
- **Disk.** File system quotas limit each job where they are available. Elsewhere, free space is checked every second,
  and when it falls below the reserve, the job that writes fastest is stopped. The service's own files have space
  allocated in advance, so a full disk cannot damage the queue. No job starts below the reserve.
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

For most jobs the cap is all there is. An adaptive job whose grant shrinks gets a grace period (initially 10 s), then
restricted CPU time, and is then stopped as in 5.5.

Each program has an **obedience score**: a leaky integrator of its overshoot. Obedient programs get narrow margins;
unruly ones get wide margins and are stopped first. `free()` may not return memory to the operating system until the job
calls something like `malloc_trim`, so an obedient job can look unruly.

### 5.4 Commands that were not submitted

This protects the computer from day one, before any experiment has been changed. Agent sessions, and only they, run
their shell commands through a small wrapper:

1. The agent's tool hook replaces `command` by `batch-contain command`. For an agent without hooks, its shell is
   replaced by the wrapper.
2. The wrapper asks the service to place it in the contained group, then becomes the command. It adds less than 0.01 s.
3. If the service does not answer, the wrapper enters the group directly. The group and its cap exist without the
   service. If that fails too, the command is refused with an explanation.

**The group.** All sessions share one hard cap, taken from the pool, because separate budgets would add up to more than
the machine. Each session has its own group inside it, limited to half of the budget, so that one runaway command
cannot use it all. When memory runs out, the session whose group was killed is the one that is told, with the cap, the
memory used and the `batch` command to use instead. Agents run outside the group and survive.

**What escapes.** Work done by other daemons, such as a container engine or a local model server. They need limits of
their own, which are subtracted from the pool. The survival test includes a command that tries to escape.

### 5.5 How a job ends, and what happens next

**Ending a job** always concerns its whole control group, so no child process can remain:

- **Stop:** `stop=1` in the control file and `SIGTERM` to every process, a grace period (30 s unless set at
  submission), then the kernel kills the group. Unpublished output is discarded; checkpoints are kept.
- **Kill:** the kernel kills the group at once.

**The one table of outcomes.** Other sections refer to it, and `batch-core` implements it as one function. "Requeue"
applies only to restartable jobs; others are reported as failed with the cause.

| Cause | Recognized by | Then |
|---|---|---|
| `ok` | Exit code 0 | Complete |
| `error` | Any other exit code or signal | Failed, no retry |
| `memory_cap` | The control group's own `oom_kill` count | Requeue with twice the cap, at most three times and within the project's limit. The rest of the batch learns from it |
| `stopped_early` | Exit code 75 | Requeue if `done` or `checkpoint` advanced; otherwise failed |
| `needs_room` | The service stopped it for the reserve, a reservation or another project | Requeue |
| `superseded` | The service stopped it for a newer generation | Dropped, and listed as such |
| `disobedient` | The steps of 5.3 | Requeue once, not adaptive |
| `disk` | The service stopped it for disk space | Failed |
| `lost` | A crash, a reboot or a silent helper | Requeue |
| `too_large` | Needs more than any computer has | Refused at submission, or failed |
| `on_request` | `stop` or `kill` | Not restarted. After `stop`, `resume` continues it |

A requeued attempt that the service itself ended does not count against the three memory retries.

### 5.6 Protecting the desktop and the agents

The caps protect the computer only while everything outside the pool stays within the reserve. People and agents have
no cap, so three things guard that boundary:

1. **The kernel protects their memory.** The control groups of the desktop and the agents are guaranteed the reserve
   (`memory.min`).
2. **The service watches memory pressure** in those groups and reacts within about 1 s: it starts nothing, then stops
   restartable jobs, those that lose the least work first, until the pressure is gone.
3. **If memory still runs out,** jobs are marked as the kernel's first victims, before anything of the desktop.

`systemd-oomd` kills whole control groups. The groups of jobs and contained commands therefore lie outside the user's
session, where it does not act on them, and agent sessions are marked as ones to avoid.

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
- Unused share is lent out. Cores can be lent freely. Memory is lent only to adaptive or restartable jobs,
  which includes every `batch map`. When the owner has work that could start, borrowers get no new memory, and their
  restartable jobs are stopped as needed, those that lose the least work first.
- A project has a limit on queued items (initially 1,000,000). A submission beyond it is refused with the current count.

### 6.2 Interactive reserve

At least 10 % of every resource of the main computer is kept out of the plan for interactive work. A helper that nobody
works at needs only a small reserve for its operating system.

- **Cores** are reserved as whole physical cores, since two hardware threads of one core compete: 2 of 16 cores, for
  example. They are lent while the user is away and taken back at the first sign of activity.
- **Memory** is the larger of 10 % and measured interactive use plus a margin. It is never lent. Section 5.6 says what
  happens when interactive use grows beyond it.

### 6.3 Order of work

**Between experiments of a project:** the one with the newest generation gets half of the project's share, and all
others divide the rest equally. New ideas are fast, and a stream of them from one agent cannot starve everyone else.

**Within an experiment:** each newer generation halves the weight of the older ones. Relevance decays by generations,
not by hours. A new generation comes from submitting the experiment again with a changed program, or from
`update --rerun` (7.1). Adding items extends the current generation and runs only the new ones.

**Within a batch:** shuffled order, the same in every generation. Smallest-first is not used here, because it would make
partial results unrepresentative.

**Filling gaps:** when the next job in this order does not fit, smaller and shorter jobs may start.

**Large jobs do not starve.** A job that does not fit gets a reservation: a computer and a predicted start time.

- Reservations hold across all projects, and newer generations do not cancel them. Each project has at most one.
- A job may start in the gap only if a cautious prediction (the 90 % quantile) says it ends in time. Jobs without a
  prediction may not.
- **A job is never stopped because our prediction was wrong.** The reservation moves instead, and no more jobs are
  let into the gap until the large job has started. Its wait is thus bounded by the jobs already running.

Jobs of old generations are the first to be stopped unless nearly done. Very old queued ones expire, visibly, with
their command lines kept; `resume` brings them back. `--keep` exempts baselines and important runs from all of this.

### 6.4 How many jobs at once

There is no fixed number. A job starts when all its resources fit. The system learns each program's speed at different
widths and memory sizes, and gives free resources where they add the most progress within the shares. It stops adding
jobs when total progress no longer rises, for example because memory bandwidth is saturated.

Illustration for 16 physical cores with 32 hardware threads, with a pool of 28 threads and 100e9 bytes:

| Project | Jobs | Each (hard cap) | Total |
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
  started but not finished, and failed ones, therefore count as unknown, in both directions.
- **The numbers above only illustrate.** The method is not chosen yet (section 14), and no range is shown before a
  simulation confirms that it is right as often as it claims, also under repeated looks.
- **It shows what is missing:** items still running, failed or timed out, since slow items may differ from quick ones.
- **One long computation** has no items. It prints `score` repeatedly, and `peek` returns a thinned curve over time.
- **No polling.** `wait --done 50` returns when 50 items are finished, or earlier if the batch fails or ends.
- **The question is optional.** `--question` stores one sentence at submission. It reminds an agent that has lost its
  context what the experiment was for, and tells a human the same.
- **A mistaken stop is cheap.** `stop` keeps all results, and `batch resume generate` continues with the unfinished
  items. Agents should use `stop`, not `kill`.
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
  `resume` releases them.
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
- The interval follows Young's formula, `sqrt(2 × save time × mean time between failures)`. Only unannounced failures
  count: crashes, power loss, memory kills, lost helpers. When the service itself stops a job, it asks for a checkpoint
  first. The formula holds while a save is much shorter than the time between failures.
- A checkpoint carries a fingerprint of program, arguments and inputs. A mismatch refuses to resume.
- Saves are staggered. Obsolete checkpoints are the first files deleted when disk space is short.

When something must be stopped, the system prefers the job that loses the least work.

## 8. The service

- A system service, started at boot, running jobs as the user. It does not depend on a desktop or a terminal.
  A user service with "linger" is the alternative without administrator rights, with weaker isolation.
- **If the service crashes, jobs continue.** The kernel holds their caps, and the restarted service finds them through
  their control groups. Jobs write to files, not pipes, because a broken pipe would kill them.
- **If the service fails**, systemd restarts it, with growing pauses. After five failures within 600 s it stays down and
  sends the human one notification. Running jobs keep their caps meanwhile.
- **If the service is down, clients say so and fail.** They show its state and the command that shows its log. They
  never start the work uncapped instead.
- **No crash loops.** Jobs that were running when the machine went down return one at a time, with their usual caps.
- **Secrets.** Agents' environments may contain keys. Only an allowed list of variables is stored with a job; others
  must be named explicitly, and their values are never logged.
- The service has a fixed memory budget and protection from the out-of-memory killer.
- GPU access must not depend on the desktop session: the account may need membership in the group that owns the device.
- Agent sessions must not share a control group with a terminal tab or with jobs. Whether the service hosts them is open
  (section 14).

### 8.1 The journal

One append-only journal on the main computer is the only truth. Everything else can be rebuilt from it or checked
against it.

1. Record the intent: job, attempt, version, computer, cap.
2. Create the control group, named after the job and attempt, with its cap.
3. Start the process inside it.
4. Record that it started.
5. When it ends, record the outcome. **This one entry completes the item**, and makes its output and its results row
   valid together. Any later attempt of the same item is discarded, wherever it ran.

After a crash, the service compares control groups with the journal. A group without an intent is killed. An intent
without a group, or a started job without an outcome, is `lost`. A damaged last entry is cut off; earlier ones carry
checksums.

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
   large helper with nothing large waiting takes small items too.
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

- **The main computer owns the queue** and lends jobs to helpers. Helpers never talk to each other. Only restartable
  jobs are lent.
- **Each helper runs its own `batchd`**, with its own caps and reserve. It stays protected when the connection drops.
- **SSH is the only connection**, always opened by the main computer. It runs one fixed command, `batchd --stdio`, and
  everything else travels as messages inside that stream. Items and arguments are never part of an SSH command, because
  SSH passes commands to a shell. Helpers hold no key to the main computer. A key that may submit work can run any
  program on the helper, so helpers should hold nothing private.
- **A package** is a directory named by its hash, with the program and the files declared by `--input`. Only missing
  files are copied, and old packages are deleted when the helper's disk fills up.
- **Results** are copied back and checked by hash before the helper deletes them.

**When a helper goes silent.** The main computer sends a heartbeat every 10 s, which renews a lease of 300 s on all jobs
of that helper. Each side measures the lease on its own clock.

| | Main computer | Helper |
|---|---|---|
| Within the lease | Waits, and counts the helper's memory as occupied | Continues |
| Lease over | Requeues the jobs, and lends nothing to this helper | Stops `batch run` jobs, so that two never run at once. Items continue, because a second copy is harmless |
| Connected again | Cancels attempts that are no longer wanted, takes complete results | Reports its jobs, memory and results |

The main computer waits 60 s longer than the lease before it requeues a `batch run` job. A `kill` for a silent helper is
delivered when it returns.

### 9.3 Different computers

- A helper reports its architecture, processor features, memory and disk. A program built for the main computer's own
  processor may fail elsewhere, so helpers need a portable build. A program can have one build per architecture.
- **Trial:** each program first runs one item on a new helper. If it fails there but works on the main computer, the
  program is marked as not movable, usually because of an undeclared input, and the agent is told. If both succeed but
  the results differ, that is reported too.
- Floating-point results can differ between processors. Generations are compared on items that ran on the same kind of
  computer, or after repeated items have shown that the results agree.
- Helpers may sleep when there is no work and be woken over the network. Idle old computers also use energy.

### 9.4 Later

Macs with Apple silicon, GPU work on helpers, and borrowing a computer that normally serves a local AI model are
described in [LATER.md](LATER.md). They build on this section and do not change it.

## 10. The API

One interface for every client: command line, agents and visualizer. It is unprotected: no passwords, tokens or roles.
It is a Unix socket that only the user's account can open, not a network port, because web pages can often reach local
ports and `submit` runs any command.

A message is one `key=value` per line and ends with a blank line. A newline inside a value is escaped.

```
submit
request_id=7f3a
submitter=agent:42
project=precious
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
| `submit` | Add a job or a batch of items |
| `update` | Replace a program's binary |
| `stop` | Start no more items, save checkpoints and exit; results are kept and work can be continued |
| `resume` | Continue work that was stopped, held after a trial, expired, or marked as not movable |
| `kill` | End at once, do not restart |
| `move` | Move to the top of the project, or run next on the whole machine |
| `share` | Change a share for a limited time |
| `wait` | Block until work ends, a number of items is done or a time limit passes, then return a digest |
| `peek` | Return partial results at once, as a short digest |
| `list`, `timeline` | Current work; past and planned work |
| `watch` | Current state, then every change |

**Retries are safe.** Every verb that changes something takes a `request_id`. A repeated id returns the first reply with
`duplicate=1`; the same id with other content is an error. Ids are remembered for 7 days. Without an id, `submit` and
`update --rerun` with a program and items equal to those of the newest unfinished generation return that generation, and
`stop` and `kill` on ended work report its state.

**Errors** carry a stable code, a retry hint and a corrected command where possible:

```
error=quota_items
retry=never
hint=Project has 1000000 queued items, the limit.

```

`retry` is `never`, `now` or a number of seconds. The causes in the digest are those of section 5.5.

**Waiting for something is always explained.** `list` and `wait` show `waiting_for=`: memory, disk, a reservation, a
trial, an exclusive run, or a named helper.

**Names.** Actions name an id, never a position in a list. The command line also accepts an experiment's name, which
means its newest generation in the current project, and prints the id it acted on. By name, `stop`, `kill` and `update`
refuse work of another submitter unless `--force` is given, since two agents in one repository may use the same program.

**Who did it.** Clients state `submitter=` and `by=` themselves: `batch-view` says `human`, the agent hook says
`agent:<session>`, and the command line says `human` only at a terminal outside an agent session. This is a convention
for honest clients, not proof. After a human kill, `wait` returns `by=human` and the reason, so that the agent does not
submit the work again. `move` and `share` are meant for humans; every intervention is logged and shown.

**For agents.** `wait` has a time limit, because their tool calls do; at the limit it returns a partial digest. The
digest is short: it groups failures by cause, with one example and one log path for each group. The commands agents use
often, such as `wait` and `peek`, start in less than 0.01 s; the timeline is a separate program.

**Text from jobs is not trusted by terminals.** Control characters and escape sequences are shown escaped.

Permanent shares live only in the file. A client that reads too slowly is disconnected; the service never waits for it.

## 11. The visualizer

A programme guide from 1 day in the past to 3 days in the future.

- Each computer has a band, the main one on top, and each project is a channel within it. The height of a band is that
  whole computer.
- A block's thickness is its thread count, and it changes as the grant changes.
- Colour is the project; paler shades are older generations. A batch is one block that can be opened.
- Blocks fill as items complete, with speed and expected finish. Stalled jobs are highlighted.
- Memory, VRAM and disk have their own strips, with the grant as outline and the use as filling. A job with one thread
  and 60e9 bytes must not look harmless.
- The past shows failures, kills, checkpoints, reboots and human interventions. Each kind has its own symbol, and each
  project a label, so nothing depends on colour alone. Colour is off when `NO_COLOR` is set or the output is not a
  terminal; then `batch timeline` prints `key=value` lines.
- The future fades with uncertainty, computed from several hundred simulated futures.
- **The picture is stable.** Planned blocks move only when the difference matters, not at every update.
- Old plans are kept, to compare planned with actual.

**Interventions:** stop, kill, move to top, run next, temporary share, and "give me my computer", which frees half the
machine for an hour. Each is previewed on the timeline first. None bypasses the memory caps.

**What-if:** shares and imaginary jobs can be changed in the page without touching the real queue.

**Connection:** a browser cannot open a Unix socket, so `batch-view` serves the page and relays messages. It listens on
the local machine only, uses a random token in its address, and rejects requests from other websites. It relays only
`list`, `timeline`, `watch`, `peek`, `stop`, `resume`, `kill`, `move` and `share`. Verbs that can start a program of the
client's choosing, such as `submit` and `update`, are never relayed.

**Terminal:** `batch timeline` shows the same plan when the desktop is dead, and every intervention is also available
from the command line.

## 12. Testing

Up to about 30 % of the effort goes into tests and benchmarks. The numbers are starting targets, to be revised after the
first measurements.

| Test | What it does | Passes when |
|---|---|---|
| Survival | Jobs start a thread per hardware thread, allocate without limit, fill the disk, the process table and `/dev/shm`, ignore `SIGTERM`, and leave children behind, while interactive use grows beyond the reserve and `systemd-oomd` is on | No agent session, desktop process or innocent job dies. In the desktop's group, memory stalls stay under 1 % of the time, and 99 % of wake-ups take less than 0.05 s |
| Containment | An unsubmitted command allocates without limit, starts background children, and tries to leave its group | Only that session's command dies, and only that session is told |
| Simplicity | An existing experiment becomes a `batch map` | Its source is unchanged, and it still runs by hand |
| Service torture | `batchd` is killed at every step of section 8.1 | No job is lost, counted twice or left without a cap |
| Checkpoint torture | Jobs are killed at random moments and resumed | Deterministic jobs match an uninterrupted run bit for bit |
| Helpers | Helpers are disconnected, rebooted and filled up at random moments, for less and more than a lease | No item is lost or counted twice, and no `batch run` job runs twice at once |

The survival and containment tests run in a virtual machine until they pass there.

**Simulation:** thousands of days with bursts, crashes, vanishing helpers, floods of small jobs from one agent, and
misbehaving jobs, using heavy-tailed durations and arrivals with 1/f spectra. **Replay:** recorded days under different
rules.

- Both compare with two simple policies: first come, first served, and the same with plain backfilling.
- Measures: time to the first useful answer, share accuracy, utilization, wasted work, prediction error, and waiting
  time as median, 99 % quantile and maximum, for each project, size and kind of submitter.
- Results are given with their spread over at least 20 seeds.
- One case must always hold: a large job of the precious project starts within the bound of section 6.3, however long
  the queue of small jobs from others.

Random numbers come from xoshiro256** seeded through splitmix64, wrapped in one place.

## 13. Stages

1. **Guardian.** First the contained group (5.4) and the protection of desktop and agents (5.6), which help before any
   experiment is changed. Then the service with its journal, hard caps, admission, two share levels, learned memory with
   retries, the results file, and `run`, `map`, `wait`, `list`, `peek` (counts and scores only), `stop`, `resume` and
   `kill`. Survival, containment, simplicity and service torture tests.
2. **Fast iteration.** `update` with trials, generations, comparisons between them in `peek`, `--input`, checkpoints for
   long computations, reservations.
3. **Helpers.** Packages, SSH connection, leases, helpers-first placement, helper test. Linux helpers only.
4. **Visibility.** Terminal timeline, `move` and `share`, then `batch-view` with interventions and what-if.
5. **Elasticity.** Control file, changing grants, `batch-worker`, lending reserved cores, several GPU jobs at once.
6. **Learning.** Speed-up and memory curves, better predictions, and the predicted range in `peek`.

[LATER.md](LATER.md) can follow stage 3 when a suitable Mac is at hand. `batch-core` is pure from stage 1. A resource
limit on a systemd slice can give part of stage 1 before any code exists.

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
- **The statistics of `peek`.** Which method gives a range that stays valid under repeated looks, counts unfinished and
  failed items as unknown, and is still narrow enough to be useful.
- Whether half of a project's share is right for its newest experiment (6.3).
- Whether a limit on the rate of submissions is needed as well as one on their number.
- Good starting values for the first memory cap, the contained group's budget and the disk reserve.
