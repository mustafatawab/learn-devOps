# Jobs and CronJobs

Run a task once until it succeeds (Job), or run it again and again on a schedule (CronJob). From zero to exam level, with the experiments we ran.

---

## Table of Contents

1. [The Idea in 30 Seconds](#the-idea-in-30-seconds)
2. [Job vs Deployment vs CronJob](#job-vs-deployment-vs-cronjob)
3. [Your First Job](#your-first-job)
4. [Job Settings You Must Know](#job-settings-you-must-know)
5. [When a Job Fails](#when-a-job-fails)
6. [Running a Job Many Times or in Parallel](#running-a-job-many-times-or-in-parallel)
7. [Time Limits and Auto-Cleanup](#time-limits-and-auto-cleanup)
8. [CronJob](#cronjob)
9. [Cron Schedule Syntax](#cron-schedule-syntax)
10. [CronJob Settings You Must Know](#cronjob-settings-you-must-know)
11. [concurrencyPolicy in Detail](#concurrencypolicy-in-detail)
12. [Fast Commands (Exam Shortcuts)](#fast-commands-exam-shortcuts)
13. [Practice Exercises](#practice-exercises)
14. [Troubleshooting](#troubleshooting)
15. [Exam Tips (CKAD)](#exam-tips-ckad)
16. [Summary](#summary)

---

## The Idea in 30 Seconds

- A **Deployment** keeps Pods running **forever**. If a Pod exits, it is restarted.
- A **Job** runs a Pod **until the task finishes successfully**, then stops. Use it for one-time work: a migration, a backup, a batch process.
- A **CronJob** creates a Job **on a schedule**, like `cron` on Linux. Use it for repeating work: a nightly backup, a weekly report.

```
CronJob   ← the schedule (you write this)
  └── Job   ← created by the CronJob each time it fires
        └── Pod   ← created by the Job, does the actual work
```

---

## Job vs Deployment vs CronJob

| | Deployment | Job | CronJob |
|---|---|---|---|
| Purpose | Keep an app running | Finish a task once | Finish a task on a schedule |
| Pod exits successfully | Restarted | Done, Job complete | Done, waits for the next schedule |
| `restartPolicy` | `Always` | `Never` or `OnFailure` | `Never` or `OnFailure` |
| Creates | ReplicaSet, then Pods | Pods | Jobs, then Pods |
| Example | Web API | Database migration | Nightly backup |

A CronJob is a Job factory, in the same way a Deployment is a ReplicaSet factory.

---

## Your First Job

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-job
spec:
  backoffLimit: 3
  template:
    spec:
      containers:
        - name: hello
          image: busybox
          command: ['sh', '-c', 'echo "backup done"; sleep 5']
      restartPolicy: Never
```

- `apiVersion: batch/v1`: Jobs and CronJobs live in the `batch` API group, not in `v1` or `apps/v1`.
- `template`: the Pod to run. It has the same shape as a Deployment's template, but **without** `selector` or labels (Kubernetes adds them).
- `restartPolicy`: **required**, and only `Never` or `OnFailure` is allowed.
- `backoffLimit`: how many retries before the Job gives up.

Run it:

```bash
kubectl apply -f hello-job.yaml
kubectl get jobs -w                 # STATUS Complete, COMPLETIONS 1/1
kubectl get pods                    # STATUS Completed
kubectl logs job/hello-job          # backup done
```

**Result we saw:** the Job finished in about 17 seconds with `COMPLETIONS 1/1`, and its Pod stayed in the `Completed` state (it is not deleted, so you can read its logs).

**Why not `restartPolicy: Always`?** With `Always`, Kubernetes would restart the container even after it exits successfully, so the task could never be "done". A Job needs a Pod that is allowed to finish.

---

## Job Settings You Must Know

All of these go under the Job's `spec`.

| Setting | Default | Meaning |
|---|---|---|
| `completions` | 1 | How many Pods must finish **successfully** in total |
| `parallelism` | 1 | How many Pods may run **at the same time** |
| `backoffLimit` | 6 | How many retries before the Job is marked `Failed` |
| `activeDeadlineSeconds` | none | Maximum total run time for the whole Job |
| `ttlSecondsAfterFinished` | none | Delete the Job and its Pods this many seconds after it finishes |
| `suspend` | false | Pause a Job (running Pods are terminated until you resume it) |

`restartPolicy` is **not** under `spec`. It goes inside the Pod template (`spec.template.spec.restartPolicy`).

---

## When a Job Fails

If the Pod exits with an error, the Job retries, up to `backoffLimit` times. The wait between retries grows each time (roughly 10s, 20s, 40s, and so on, up to 6 minutes). When the limit is reached, the Job is marked `Failed` with the reason `BackoffLimitExceeded`.

The two `restartPolicy` values retry in different ways:

| | `Never` | `OnFailure` |
|---|---|---|
| Each retry | A **new Pod** | The **same Pod**, the container is restarted (`RESTARTS` goes up) |
| After the Job fails | Failed Pods **stay**, so you can read their logs | Running Pods are **terminated and removed** |
| Best for | Debugging | Avoiding Pod clutter |

**Tip:** to find out why a Job is failing, use `Never`. The failed Pods stay, and you can run `kubectl logs <pod>` on each one.

### Experiment: a Job that always fails

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: fail-job
spec:
  backoffLimit: 2
  template:
    spec:
      containers:
        - name: fail
          image: busybox
          command: ['sh', '-c', 'echo "trying"; exit 1']
      restartPolicy: Never
```

```bash
kubectl apply -f fail-job.yaml
kubectl get pods -w
kubectl describe job fail-job | tail -10
```

**Result we saw:** **3 Pods** were created, not 2. `backoffLimit: 2` counts **retries**, so 1 first try plus 2 retries gives 3 Pods. The events then showed:

```
Normal   SuccessfulCreate      Created pod: fail-job-6jhkb
Normal   SuccessfulCreate      Created pod: fail-job-trm9c
Normal   SuccessfulCreate      Created pod: fail-job-6pnp2
Warning  BackoffLimitExceeded  Job has reached the specified backoff limit
```

And the Job's `STATUS` went `Running`, `FailureTarget`, then `Failed`.

> `tail -10` shows only the **last 10 lines** of the output. `describe` prints a lot, and the useful `Events:` section is at the bottom.

---

## Running a Job Many Times or in Parallel

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-job
spec:
  completions: 5
  parallelism: 2
  template:
    spec:
      containers:
        - name: worker
          image: busybox
          command: ['sh', '-c', 'echo "working on a task"; sleep 10']
      restartPolicy: Never
```

- `completions: 5`: 5 Pods must succeed.
- `parallelism: 2`: at most 2 Pods run at once.

**Result we saw:**
- 2 Pods ran at a time, in rounds of 2, 2 and 1.
- `COMPLETIONS` went `0/5`, `2/5`, `4/5`, `5/5`.
- **5 Pods** existed at the end, all `Completed` (one Pod per completion).
- It took about 47 seconds, not 30, because each Pod also needs time to be created and to start.
- The Job's status showed `SuccessCriteriaMet` just before `Complete`.

Common patterns:

| Setting | Behavior |
|---|---|
| defaults (`completions: 1`, `parallelism: 1`) | One Pod, run once |
| `completions: 5` | 5 Pods, one after another |
| `completions: 5, parallelism: 2` | 5 Pods, 2 at a time |
| `completions: 6, parallelism: 6` | 6 Pods all at once |

---

## Time Limits and Auto-Cleanup

### `activeDeadlineSeconds`: stop a Job that runs too long

```yaml
spec:
  activeDeadlineSeconds: 60      # the whole Job may run for at most 60 seconds
```

When the time is up, running Pods are terminated and the Job is marked `Failed` with the reason `DeadlineExceeded`. This takes precedence over `backoffLimit`.

### `ttlSecondsAfterFinished`: clean up automatically

Finished Jobs and their Pods are **not** deleted by default. (Our `batch-job` Pods were still there a day later.)

```yaml
spec:
  ttlSecondsAfterFinished: 100   # delete the Job and its Pods 100 seconds after it finishes
```

This applies whether the Job succeeded or failed. `0` means delete immediately after it finishes.

Manual cleanup: `kubectl delete job <name>` also deletes its Pods.

---

## CronJob

A CronJob wraps a Job template inside a schedule. There are three levels of nesting, so take care with the indentation:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: minute-job
spec:
  schedule: "*/1 * * * *"          # when to run
  jobTemplate:                     # the Job to create
    spec:
      template:                    # the Pod to run
        spec:
          containers:
            - name: date
              image: busybox
              command: ['sh', '-c', 'date']
          restartPolicy: OnFailure
```

```bash
kubectl apply -f cron-demo.yaml
kubectl get cronjob
kubectl get jobs
kubectl get pods
```

**Result we saw:** a new Job appeared every minute, named after the CronJob plus a number (the scheduled time), such as `minute-job-29941495` and then `minute-job-29941496`. Each Job created its own Pod (for example `minute-job-29941495-28v8r`).

### CronJob columns in `kubectl get cronjob`

| Column | Meaning |
|---|---|
| `SCHEDULE` | The cron expression |
| `TIMEZONE` | `<none>` means the cluster's default time zone (usually UTC) |
| `SUSPEND` | `False` is normal. `True` means paused |
| `ACTIVE` | How many Jobs are running right now |
| `LAST SCHEDULE` | How long ago it last created a Job |

---

## Cron Schedule Syntax

Five fields, separated by spaces:

```
┌───────── minute (0-59)
│ ┌─────── hour (0-23)
│ │ ┌───── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─ day of week (0-6, Sunday = 0)
│ │ │ │ │
* * * * *
```

| Symbol | Meaning | Example |
|---|---|---|
| `*` | every | `* * * * *` = every minute |
| `*/n` | every n | `*/5 * * * *` = every 5 minutes |
| `a,b` | a list | `0 9,17 * * *` = at 09:00 and 17:00 |
| `a-b` | a range | `0 9 * * 1-5` = 09:00 on weekdays |

Examples to decode:

| Schedule | Meaning |
|---|---|
| `*/1 * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | At the start of every hour |
| `0 2 * * *` | Every day at 02:00 |
| `0 2 * * 1` | **At 02:00 every Monday** (minute 0, hour 2, any day, any month, weekday 1) |
| `30 3 1 * *` | At 03:30 on the 1st of every month |
| `0 0 * * 0` | At midnight every Sunday |

Shortcuts like `@hourly`, `@daily`, `@weekly` and `@monthly` also work. Always put the schedule in **quotes** in YAML.

### Time zone
By default, the schedule uses the cluster's (controller manager's) time zone, usually **UTC**. To use another time zone, set `timeZone`:

```yaml
spec:
  schedule: "0 2 * * 1"
  timeZone: "Asia/Karachi"      # now this means 2 AM Pakistan time
```

---

## CronJob Settings You Must Know

| Setting | Default | Meaning |
|---|---|---|
| `schedule` | required | The cron expression |
| `timeZone` | cluster time zone | A named time zone such as `Asia/Karachi` |
| `concurrencyPolicy` | `Allow` | What to do if the previous run is still going (see below) |
| `suspend` | false | Pause the CronJob without deleting it |
| `successfulJobsHistoryLimit` | 3 | How many finished Jobs to keep |
| `failedJobsHistoryLimit` | 1 | How many failed Jobs to keep |
| `startingDeadlineSeconds` | none | How late a run may start. If it misses this window, that run is skipped |
| `jobTemplate` | required | The Job to create (it takes all the Job settings from above) |

**History limits:** by default only the last 3 successful Jobs and the last 1 failed Job are kept. Older ones are deleted automatically, together with their Pods. So you never see more than a few `minute-job-...` Jobs, even after hours.

**Missed runs:** if the cluster was down when a run was due, the CronJob runs it late (within `startingDeadlineSeconds`, if you set it) or skips it. If more than 100 runs were missed, it stops scheduling and logs an error, so set a `startingDeadlineSeconds` for long-running CronJobs.

---

## concurrencyPolicy in Detail

What should happen if the previous run is **still running** when the next one is due?

| Value | Behavior | Good for |
|---|---|---|
| `Allow` (default) | Start the new run anyway. Runs overlap | Independent tasks that don't clash |
| `Forbid` | **Skip** the new run until the old one finishes | Backups and anything that must not run twice at once |
| `Replace` | **Cancel** the old run and start the new one | Tasks where only the latest run matters |

Example for a nightly database backup that sometimes takes long:

```yaml
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid       # never run two backups at once
  startingDeadlineSeconds: 600
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 3600 # give up if a backup runs longer than 1 hour
      template:
        spec:
          containers:
            - name: backup
              image: busybox
              command: ['sh', '-c', 'echo "backing up..."; sleep 30']
          restartPolicy: OnFailure
```

---

## Fast Commands (Exam Shortcuts)

Create a Job:

```bash
kubectl create job hello --image=busybox -- sh -c 'echo hi'
```

Create a CronJob:

```bash
kubectl create cronjob minute-job --image=busybox --schedule="*/1 * * * *" -- sh -c 'date'
```

Generate YAML to edit (the fastest way in the exam):

```bash
kubectl create job hello --image=busybox --dry-run=client -o yaml -- sh -c 'echo hi' > job.yaml
kubectl create cronjob minute-job --image=busybox --schedule="*/1 * * * *" --dry-run=client -o yaml -- sh -c 'date' > cron.yaml
```

Then edit the file to add `completions`, `parallelism`, `backoffLimit` and so on.

Run a CronJob once, right now, as a normal Job:

```bash
kubectl create job manual-run --from=cronjob/minute-job
```

Pause and resume:

```bash
kubectl patch cronjob minute-job -p '{"spec":{"suspend":true}}'
kubectl patch cronjob minute-job -p '{"spec":{"suspend":false}}'
```

Inspect and clean up:

```bash
kubectl get jobs -w
kubectl get cronjob
kubectl describe job <name>
kubectl describe cronjob <name>
kubectl logs job/<name>                 # logs of the Job's Pod
kubectl delete job <name>               # also deletes its Pods
kubectl delete cronjob <name>           # also deletes its Jobs and Pods
kubectl explain job.spec                # look up fields
kubectl explain cronjob.spec
```

---

## Practice Exercises

Try these yourself. The expected result is below each one.

**1. `concurrencyPolicy: Forbid`.** Take `minute-job`, change the command to `sleep 90`, and add `concurrencyPolicy: Forbid`. Watch `kubectl get jobs -w` for 4 minutes.
*Expected:* a run starts, and the runs due in the next minute are skipped while it is still going, so you see fewer Jobs than minutes. With the default `Allow`, a new Job starts every minute and several overlap.

**2. `Replace`.** Change it to `concurrencyPolicy: Replace`.
*Expected:* each new run terminates the old Pod and starts a new one.

**3. History limits.** Set `successfulJobsHistoryLimit: 1`, wait a few minutes, and run `kubectl get jobs`.
*Expected:* only 1 finished Job is kept.

**4. Suspend.** Run the `patch` command above, then `kubectl get cronjob`.
*Expected:* `SUSPEND` shows `True`, and no new Jobs appear.

**5. Run now.** `kubectl create job manual-run --from=cronjob/minute-job`.
*Expected:* a new Job starts immediately, outside the schedule.

**6. Time zone.** Add `timeZone: "Asia/Karachi"` and `kubectl describe cronjob minute-job`.
*Expected:* the `TIMEZONE` column shows `Asia/Karachi`.

**7. Deadline.** A Job with `command: ['sleep', '300']` and `activeDeadlineSeconds: 30`.
*Expected:* after about 30 seconds the Job is `Failed` with the reason `DeadlineExceeded`.

**8. Auto-cleanup.** A Job with `ttlSecondsAfterFinished: 20`.
*Expected:* about 20 seconds after it completes, the Job and its Pod disappear.

**9. Speed run.** Create a CronJob with the imperative command (no YAML), running every 2 minutes. Time yourself. In the exam, aim for under 2 minutes.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `Unsupported value: "Always": supported values: "OnFailure", "Never"` | Missing or wrong `restartPolicy` in the Pod template | Set `restartPolicy: Never` or `OnFailure` |
| Job `Failed` with `BackoffLimitExceeded` | The Pod keeps failing | `kubectl logs <pod>` (use `Never` so the Pods stay) and `kubectl describe job` |
| Job `Failed` with `DeadlineExceeded` | It ran longer than `activeDeadlineSeconds` | Raise the limit or make the task faster |
| Job seems stuck, Pods `Pending` | Not enough resources, or an image or volume problem | `kubectl describe pod <pod>` and read `Events:` |
| `ImagePullBackOff` | Wrong image name, or a local-only image | Check the image, or push it to a registry |
| CronJob never creates Jobs | `suspend: true`, wrong `schedule`, or too many missed runs | `kubectl describe cronjob`, check the schedule and `SUSPEND` |
| CronJob runs at the "wrong" hour | The schedule is in UTC | Set `timeZone` |
| Old Jobs and Pods pile up | Plain Jobs aren't cleaned up | Use `ttlSecondsAfterFinished`, or delete them |
| Two backups ran at the same time | `concurrencyPolicy` is `Allow` (the default) | Use `Forbid` |
| YAML error under `jobTemplate` | Wrong nesting (three levels) | Check the indentation: `jobTemplate.spec.template.spec.containers` |

---

## Exam Tips (CKAD)

- **Generate YAML with `--dry-run=client -o yaml`**, then edit. It's much faster than typing from scratch.
- **Nesting for a CronJob:** `spec.jobTemplate.spec.template.spec.containers`. Job-level settings (`backoffLimit`, `completions`, `parallelism`, `activeDeadlineSeconds`) go under `jobTemplate.spec`. The `restartPolicy` goes in the **Pod** spec, the innermost `spec`.
- Know the defaults: `backoffLimit` 6, `concurrencyPolicy` Allow, history limits 3 and 1.
- `kubectl create job --from=cronjob/<name>` is the quick way to test a CronJob.
- Check the schedule field by field, and always quote it.
- Typical task wordings: "create a CronJob that runs every 5 minutes", "run a Job with 3 completions, 2 in parallel", "make the Job give up after 30 seconds", "delete the Job automatically after it finishes", "skip a run if the previous one is still running".
- Verify with `kubectl get jobs`, `kubectl get pods` and `kubectl logs job/<name>`.

---

## Summary

```
Job                      = run a Pod until it succeeds, then stop
restartPolicy            = Never or OnFailure (never Always)
backoffLimit             = retries before Failed (default 6); N retries means N+1 tries
Never vs OnFailure       = new Pod per retry (logs stay) vs same Pod restarted (removed on failure)
completions / parallelism = how many must succeed / how many at once
activeDeadlineSeconds    = maximum time for the whole Job
ttlSecondsAfterFinished  = automatic cleanup after the Job finishes
CronJob                  = creates a Job on a schedule (CronJob > Job > Pod)
schedule                 = minute hour day-of-month month day-of-week (UTC unless timeZone is set)
concurrencyPolicy        = Allow (default) | Forbid (skip) | Replace (cancel the old one)
History limits           = keep 3 successful and 1 failed Job by default
Shortcut                 = kubectl create cronjob ... / kubectl create job --from=cronjob/<name>
```