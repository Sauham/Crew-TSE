# Part 2: Customer tickets

All times UTC. I worked only from the excerpts in the brief. Where I needed something I didn't have, I say what it is and who I'd ask.

Labels used below:
- **Confirmed**: a log line, timestamp or check shows it.
- **Suspected**: my best reading of the evidence. Not proven.

---

# Ticket A: Production runs hang (Northwind Logistics, AMP deployment 482117)

## Assumptions

- I'm replying at **12:00 UTC**. The deployment page already shows the 11:29 run as Completed, so I'm writing after that.
- The email arrived at **09:58**, but the three stuck runs started at **10:32, 10:34 and 10:35**, after it was sent. So the runs Priya is describing are probably earlier ones I can't see, or the problem was already happening before 10:32. I treat the 10:32 run as a sample of the problem, not as the runs she reported.
- I don't know when "yesterday's manual deploy" happened, or what changed in it.

## Root cause

**Short version:** the worker processes running these crews are being killed from outside with SIGKILL. A killed worker can't write an error or update the run, so the run stays in Pending Run forever. What sends the SIGKILL is not confirmed. The most likely cause is the container running out of memory while the run loads a GLiNER model. The 503 doesn't come from the crew's own code. It probably comes from the platform's routing while health checks are failing.

### Confirmed

1. **The 10:32 run stopped silently during startup, before any LLM call.** Its trace has five rows and ends at the GLiNER model load:
   ```
   10:32:56.953Z Loading the following GLiNER type: <class 'gliner.model.UniEncoderSpanGLiNER'>...
   10:32:57.943Z WARN UserWarning: The sentencepiece tokenizer ... uses the byte fallback option ...
   (no further rows for this execution ID)
   ```
   No error, no traceback, no "finished" row. The last row is a warning, not an error.

2. **Worker processes on this deployment are being killed with SIGKILL, over and over.** The search found 44 rows between 10:32 and 11:28. The 6 I have:
   ```
   11:16:59.046Z Task handler raised error: WorkerLostError('Worker exited prematurely: signal 9 (SIGKILL) Job: 21.')
   11:17:00.504Z Process 'ForkPoolWorker-22' pid:1077 exited with 'signal 9 (SIGKILL)'
   11:19:50.744Z Process 'ForkPoolWorker-23' pid:1232 exited with 'signal 9 (SIGKILL)'
   11:27:01.512Z Process 'ForkPoolWorker-28' pid:1464 exited with 'signal 9 (SIGKILL)'
   ```
   The worker numbers climb (22, 23, 28), so the pool keeps replacing killed workers.

3. **Only the worker child process is killed, not the whole pod.** The parent process is still alive to log `WorkerLostError` about its child. A pod restart or eviction would take the parent down too.

4. **A SIGKILL explains why the trace just stops.** A process can't catch signal 9 or log anything when it gets one. That fits the 10:32 trace ending with no error.

5. **The deployment's health checks are failing a lot.** Kubernetes warnings, last 24h: `Unhealthy (probe failed) 254 · BackOff 2 · WakeFailed 1`.

6. **The crew's own logs contain no 503.** The search for "503" in 482117 logs, last 24h, returned 0 rows.

7. **The deployment can still finish runs.** The 11:19 and 11:29 runs are Completed, even though workers were killed at 11:19:50 and 11:27:01. So this is intermittent, not a full outage.

8. **`max_worker_memory` is not a setting in open-source CrewAI 1.15.47.** I searched the installed `crewai`, `crewai-cli`, `crewai-core` and `crewai-tools` packages and found no `max_worker_memory` or `worker_memory`. I couldn't check AMP's own config, so it could still be a platform setting. If it isn't, it has no effect, and the 8 GB she set is not the limit the worker actually has.

### Suspected (not confirmed)

1. **Out of memory while loading GLiNER.** The most common source of a SIGKILL on a single process in a container is the kernel's out-of-memory killer. When the container hits its memory limit, the kernel kills the biggest process, usually a forked worker in the middle of a job. Loading an ML model (GLiNER plus a sentencepiece tokenizer) in each worker is a typical memory spike. And the 10:32 trace dies right at that load. If the whole container isn't killed, Kubernetes may **not** show `OOMKilled`, so the absence of that status wouldn't rule this out.
2. **Yesterday's deploy introduced it.** The customer links the start of the problem to the manual deploy. If that deploy added GLiNER (or the code that loads it), or raised concurrency, that would explain the timing. I don't know if GLiNER is in the customer's code or comes from the platform (it loads right after `policy evaluation hooks registered`).
3. **The 503 comes from platform routing, not the crew.** When health checks fail, Kubernetes marks the pod not ready. Traffic then has nowhere to go, and the gateway in front answers 503. That would explain a 503 the customer sees but that never shows up in the deployment's logs (point 6).
4. **Runs stay Pending because nothing marks them failed.** After `WorkerLostError`, the run's status doesn't seem to be updated. Whether that's expected or a gap is for engineering to say.

### Ruled out, or made less likely

| Possibility | Why | Confidence |
|---|---|---|
| A Python error in the crew's code | The 10:32 trace has no error or traceback. The process was killed, it didn't fail by itself. | High, for the 10:32 run |
| The LLM provider (errors, rate limits, slow responses) | The trace stops before any LLM call, during model loading. | High, for the 10:32 run |
| The crew code returning 503 | 0 rows for "503" in the deployment logs. Does **not** rule out a 503 from the gateway or ingress, which may log somewhere else. | Medium |
| The whole pod being restarted or evicted | The parent worker process survives and logs the death of its child. | Medium. BackOff ×2 shows some container did restart at some point. |
| A full platform or deployment outage | Runs at 11:19 and 11:29 completed. | High |
| Runs that are just slow | No rows at all after 10:32:57 for over an hour, while later runs finished. | High |

### Other possible cause, still open

- **Celery's hard time limit** also kills a worker with SIGKILL. If that were the cause, I'd expect a `Hard time limit (...s) exceeded` line just before each `WorkerLostError`. It isn't in the 6 rows I have. The other 38 rows would settle it.

### What I'd need, and who from

| Need | From |
|---|---|
| All 44 SIGKILL rows, plus `Job:` → execution ID mapping, especially for the 10:32, 10:34 and 10:35 runs | Engineering (log tooling) |
| The pod's real memory limit, memory use 10:00–11:30, and the cgroup OOM-kill count (`memory.events`) or node kernel log | Engineering / platform team |
| Whether `max_worker_memory` is an AMP setting, and what it controls | Engineering (or AMP docs owner) |
| What `WakeFailed` means on AMP, and when it happened | Engineering |
| What changed in yesterday's deploy: time, commit, added packages or models (GLiNER?), concurrency settings | Customer |
| The 503: exact time, URL, and response body/headers, plus the execution IDs of the runs they mean | Customer |
| The CrewAI version this deployment was built with | Deployment build log (support may see it; if not, engineering) |

---

## Customer reply: Ticket A

> **Subject:** Re: Production runs hanging on deployment 482117
>
> Hi Priya,
>
> Thanks for the detail. We're looking at this now as a production issue.
>
> **What we know**
> - The worker processes that run your crews on 482117 are being stopped from outside with a forced kill. We see this in our logs repeatedly since 10:32 UTC today.
> - A run that loses its worker this way can't report an error. That's why some runs stay in "Pending Run". The three from 10:32, 10:34 and 10:35 UTC are examples.
> - The run at 10:32 stopped while it was loading a model (GLiNER), before any LLM call.
> - Some runs still complete. Your runs at 11:19 and 11:29 UTC finished normally.
> - Your deployment's own logs have no 503 in them, so the 503 is probably coming from our platform's routing, not from your crew.
>
> **What we don't know yet**
> - What is killing the workers. Memory is a likely suspect, but we have not confirmed it.
> - Whether `max_worker_memory` changes anything on AMP. We couldn't find that setting in CrewAI itself, so we're checking with our engineers. Please don't rely on it for now.
>
> **What would help us**
> 1. What changed in yesterday's deploy, and roughly when it went out. In particular: did it add GLiNER or another model, or change concurrency?
> 2. One example of the 503: time (UTC), the URL you called, and the response body.
> 3. The IDs of the runs that hung before 10:32, if there were any.
>
> **Next steps**
> I've escalated this to our engineering team with the logs. If you need relief before we have an answer, you can redeploy the last version that worked for you. Please let us know before you do, so we keep the current logs.
>
> I'll update you by **16:00 UTC** today, sooner if we learn something.
>
> Best,
> [Name]
> CrewAI Support

---

## Engineering escalation: Ticket A

```
Title: 482117 (AMP): ForkPoolWorkers SIGKILLed during runs → runs stuck in Pending Run, kickoff status 503

Account · Priority · Type:  Northwind Logistics · P2 (degraded: some runs still complete; raise to P1 if none do) · AMP

Versions:           crewai: unknown (not in my excerpts; it's in the build log of yesterday's manual deploy)
                    platform: AMP, current
                    other: run loads gliner.model.UniEncoderSpanGLiNER + sentencepiece tokenizer

IDs and time window: deployment 482117
                    stuck runs (Pending Run): started 10:32:55, 10:34, 10:35 UTC (exec IDs: on deployment page)
                    completed runs, same window: started 11:19, 11:29 UTC
                    SIGKILL window: 10:32 to 11:28 UTC (44 rows). Still open.

Ask:                What is sending SIGKILL to the ForkPoolWorkers on 482117 (cgroup OOM killer or something else)?
                    Please share the pod memory limit, memory use 10:00–11:30 and the oom_kill count.

Symptom:            "multiple crew runs are hanging indefinitely and the kickoff status endpoint is returning
                    503 Service Unavailable." Started after "our manual deploy yesterday".
                    Customer set max_worker_memory=8GB and believes memory is ruled out.

Impact:             3 runs stuck in Pending Run since 10:32–10:35. Runs keep failing intermittently;
                    2 of the 5 runs since 10:32 completed. Production deployment, customer calls it critical.

Evidence (verified, in order):
  10:32:55.752Z  crew.run correlation_id=[redacted]                        (10:32 run starts)
  10:32:56.953Z  Loading the following GLiNER type: UniEncoderSpanGLiNER
  10:32:57.943Z  WARN sentencepiece tokenizer ... byte fallback
                 → no further rows for this execution. No error, no traceback.
  10:32–11:28    44 rows of worker errors on 482117. Sample:
  11:16:59.046Z  WorkerLostError('Worker exited prematurely: signal 9 (SIGKILL) Job: 21.')
  11:17:00.504Z  Process 'ForkPoolWorker-22' pid:1077 exited with 'signal 9 (SIGKILL)'
  11:19:50.744Z  Process 'ForkPoolWorker-23' pid:1232 exited with 'signal 9 (SIGKILL)'   (Job 24)
  11:27:01.512Z  Process 'ForkPoolWorker-28' pid:1464 exited with 'signal 9 (SIGKILL)'   (Job 27)
  last 24h       K8s warnings: Unhealthy (probe failed) 254 · BackOff 2 · WakeFailed 1
  last 24h       "503" in 482117 logs: 0 rows

Suspected cause (UNCONFIRMED):
  - Child workers OOM-killed by the kernel while loading GLiNER, while the parent survives.
    That's why there's no OOMKilled on the pod, and why the trace stops dead at the model load.
  - The run status is never moved off Pending after WorkerLostError, so runs look hung forever.
  - The 503 is from ingress/gateway while the pod fails readiness (254 probe failures), not from the app.
  - `max_worker_memory` is not in OSS crewai 1.15.47 (grepped crewai, crewai-cli, crewai-core,
    crewai-tools). If AMP doesn't read it either, the customer's 8 GB setting does nothing.

Checked, nothing found:
  - Errors or tracebacks in the 10:32 run's trace: none (all 5 rows shown above)
  - LLM calls in the 10:32 trace: none (dies before the first one)
  - "503" in 482117 logs, 24h: 0 rows
  - max_worker_memory / worker_memory in OSS crewai 1.15.47 source: no matches

Not visible to support:
  - The other 38 SIGKILL rows, and Job → execution ID mapping
  - "Hard time limit exceeded" lines, if any (would point at Celery time_limit instead of OOM)
  - Pod memory limit, memory metrics, memory.events / dmesg on the node
  - Ingress/gateway logs for the 503s
  - What WakeFailed means and when it fired
  - Whether AMP reads max_worker_memory
  - The diff of yesterday's manual deploy (asked the customer, pending)

Second question, lower priority: is it expected that a run stays "Pending Run" forever after WorkerLostError?
Customer update promised by 16:00 UTC.
```

---

## Knowledge article stub: Ticket A

- **Symptom:** AMP runs stuck in "Pending Run" with no error. The trace just stops, often right after a model load. The customer may also report 503s from the kickoff status endpoint.
- **Cause (seen on 482117, pending engineering confirmation):** Celery fork workers killed with SIGKILL (`WorkerLostError ... signal 9`), most likely out of memory. The run's status never updates. The 503s don't show up in the deployment's logs, because they come from routing while health checks fail.
- **Check:** search the deployment's logs for `SIGKILL` / `WorkerLostError` around the run's start time, and K8s events for `Unhealthy`. Ask what the last deploy changed (new models, concurrency).
- **Fix:** [to fill in once engineering confirms]. Don't treat `max_worker_memory` as a memory limit: it's not an OSS CrewAI setting.

---

# Ticket B: Studio deploy fails with a "Python 3.13" dependency error (Elena, AMP)

## Root cause

**Short version:** a platform release, not Elena's project. At 18:05 the platform started building projects with `crewai[tools]==1.15.29`, but a matching `crewai-tools==1.15.29` couldn't be installed until about 19:21. Every build pinned to 1.15.29 failed in that window, including her two at 18:22 and 18:38. Python 3.13 was not the problem. Studio's error analysis was wrong. Builds have worked since 19:22, so a redeploy now should go through.

### Confirmed

1. **CrewAI 1.15.29 went out to the platform at 18:05** (internal release notes).
2. **The build failed because a package version was missing, not because of Python.** From the 18:22 build:
   ```
   18:22:16Z  Because there is no version of crewai-tools==1.15.29 and your project depends on
   18:22:16Z  crewai[tools]==1.15.29, we can conclude that your project's requirements are unsatisfiable.
   ```
   "python 3.13" appears only in the line before (`Resolving dependencies for python 3.13...`), which just states the target. The failure reason is the missing `crewai-tools` version.
3. **This hit every customer on 1.15.29, not only Elena, and it's over.** Platform build summary:
   ```
   18:07 to 19:20 UTC   6 failed, same 'No solution found' error
   19:22 UTC onward     41 succeeded, 0 failed
   ```
   Her builds at 18:22 and 18:38 fall in the failure window.
4. **"I haven't changed anything" is true.** The version pin changed on our side (18:05). She redeployed into it.

### Suspected (not confirmed)

1. `crewai-tools` 1.15.29 was published, or became visible to the build's package index, about 75 minutes after `crewai` 1.15.29 went out. To check: the upload time of `crewai-tools` 1.15.29 on PyPI (or our package mirror), and the release pipeline logs. Ask release engineering.
2. Her 18:38 build failed the same way. I only have the 18:22 log, but the summary says all 6 failures that day had the same error.
3. Studio's error analysis read "python 3.13" in the log and blamed it. I'd check with the Studio team how the analysis works.

### Ruled out

| Possibility | Why |
|---|---|
| Python 3.13 doesn't work with crewai 1.15.29 | The error names a missing `crewai-tools` version, not a Python requirement. 41 builds on 1.15.29 succeeded from 19:22. (I don't know which Python those 41 used. Her retry will confirm 3.13 is fine.) |
| Something in her project | She changed nothing. The same error hit other customers. It stopped without any change on her side. |
| An ongoing problem | 0 failures from 19:22 onward. |

### Things I can't answer from the evidence

- **Can she pick Python 3.12 in Studio?** I don't know. I'd check the Studio docs or ask the Studio product team. It isn't needed for this fix either way.
- **Her upgrade emails.** Not a technical issue, but she's waited twice. I'd find the two emails, hand them to billing/accounts with her details, and tell her who has it.

---

## Customer reply: Ticket B

> **Subject:** Re: Studio deployment failing
>
> Hi Elena,
>
> Sorry for the trouble today. This was a problem on our side, not with your project.
>
> **What happened**
> At 18:05 UTC we released a new CrewAI version (1.15.29) to the platform. For about an hour and a quarter after that, a package it depends on wasn't available to our build system. Every deploy that tried to use it failed, including yours at 18:22 and 18:38 UTC.
>
> It wasn't caused by Python 3.13. The error analysis in Studio pointed you the wrong way, and I've passed that on to the team.
>
> **It's working again**
> Deploys have been succeeding since 19:22 UTC. Please redeploy your automation. You don't need to change anything, including the Python version.
>
> If it fails again, reply with the time (UTC) and I'll look right away.
>
> **Your other deployment**
> Your other deployment is still online. We haven't made any changes to it, and we won't.
>
> **Python 3.12**
> I'm checking whether Studio lets you choose the Python version and will let you know. You shouldn't need it for this.
>
> **Your plan upgrade**
> I'm sorry your emails went unanswered. I've sent them to our billing team today and asked them to reply to you directly.
>
> Best,
> [Name]
> CrewAI Support

Before sending, I'd double-check on the deployment page that her other deployment is still online.

### Internal follow-ups (not an escalation, just notes)

- Let the Studio team know their error analysis blamed Python for a missing-package error.
- Check whether the other customers with failed builds between 18:07 and 19:20 have retried. If not, reach out first.
- Ask release engineering whether `crewai` and `crewai-tools` can be released together, so the platform pin never points at a missing version.

---

## Knowledge article stub: Ticket B

- **Symptom:** AMP/Studio deploy fails with `No solution found when resolving dependencies` / `there is no version of crewai-tools==X`. Studio's analysis may blame the Python version. The customer says nothing changed.
- **Cause:** the platform moved to a new `crewai` version before the matching `crewai-tools` version could be installed. Seen with 1.15.29: failures 18:07–19:20 UTC, release at 18:05.
- **Check:** compare the build time with the release time in the release notes, and the platform build summary for that version.
- **Fix:** once `crewai-tools` at that version is available, the customer redeploys without changes. No need to change Python.

---

## Where I stopped and what I'd do next

- All parts are done within the time budget.
- With more time I would test the Ticket A theory locally: run a crew that loads a GLiNER model under a Celery prefork pool, in a container with a low memory limit, and see if I get the same `WorkerLostError ... SIGKILL` with no traceback.
