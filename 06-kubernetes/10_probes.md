# Probes: Readiness, Liveness and Startup

How Kubernetes knows whether a container is ready for traffic, still alive, or still starting up. Explained simply, with the experiments we ran.

---

## Table of Contents

1. [The Big Picture (the Kitchen Story)](#the-big-picture-the-kitchen-story)
2. [Running Is Not the Same as Ready](#running-is-not-the-same-as-ready)
3. [The Three Probes](#the-three-probes)
4. [Four Ways a Probe Can Check](#four-ways-a-probe-can-check)
5. [Probe Settings](#probe-settings)
6. [Experiment 1: Readiness Probe](#experiment-1-readiness-probe)
7. [Experiment 2: Liveness Probe](#experiment-2-liveness-probe)
8. [Startup Probe](#startup-probe)
9. [Probes and Rolling Updates](#probes-and-rolling-updates)
10. [Good Habits and Common Mistakes](#good-habits-and-common-mistakes)
11. [Troubleshooting](#troubleshooting)
12. [Exam Tips (CKAD)](#exam-tips-ckad)
13. [Summary](#summary)

---

## The Big Picture (the Kitchen Story)

A Pod is a kitchen and the container is the chef. Kubernetes is the manager who keeps asking the chef questions.

| Probe | The manager asks | If the answer is "no" |
|-------|------------------|-----------------------|
| **Startup probe** | "Have you finished getting ready for the day?" | Wait, and don't ask the other questions yet. If it takes too long, replace the chef. |
| **Readiness probe** | "Are you ready to take orders right now?" | Stop sending customers to this kitchen. The chef stays. |
| **Liveness probe** | "Are you still alive and working?" | Replace the chef (restart the container). |

---

## Running Is Not the Same as Ready

When a container starts, Kubernetes marks it `Running` immediately. But your app may need time: loading data, warming up a cache, connecting to a database. During that time it is `Running`, but it cannot answer requests yet.

Without any probe, a Service sends traffic to the Pod as soon as the container starts. Users then see:

- connection refused or connection reset errors
- 502, 503 or 504 errors at the Ingress or gateway
- empty or half-initialized responses
- failed requests during rollouts, because new Pods get traffic the moment they start

You see the two states in `kubectl get pod`:

```
NAME         READY   STATUS    RESTARTS   AGE
ready-demo   0/1     Running   0          2s      ← running, but not ready
ready-demo   1/1     Running   0          40s     ← running and ready
```

- `STATUS Running`: the container started.
- `READY 1/1`: the container passed its readiness probe, so the Pod is in the Service's endpoints.

---

## The Three Probes

| | Readiness | Liveness | Startup |
|---|---|---|---|
| Question | Can I take traffic? | Am I still alive, not stuck? | Have I finished starting? |
| On failure | Pod removed from Service endpoints | Container killed and restarted | Container killed and restarted (after its allowed time) |
| Restarts the container? | **No** | **Yes** | Yes |
| Runs | Throughout the Pod's life | Throughout the Pod's life | Only at startup, then stops |
| Typical use | Hide a Pod that is warming up or temporarily busy | Recover from deadlocks and hangs | Give a slow-starting app time without being killed |

You can use one, two or all three on the same container. Probes are written **per container**.

---

## Four Ways a Probe Can Check

**1. `httpGet`: call a URL.** A status code from 200 to 399 is a pass.

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
```

**2. `tcpSocket`: can a connection be opened on the port?** Good for databases and non-HTTP apps.

```yaml
livenessProbe:
  tcpSocket:
    port: 5432
```

**3. `exec`: run a command inside the container.** Exit code 0 is a pass.

```yaml
readinessProbe:
  exec:
    command: ['cat', '/tmp/ready']
```

**4. `grpc`: a gRPC health check** on a port, for apps that implement the standard gRPC health protocol.

```yaml
livenessProbe:
  grpc:
    port: 9090
```

Prefer `httpGet` when you can. An `exec` probe needs the command to exist inside the image, and a minimal image may not have `curl` or `wget`.

---

## Probe Settings

These go inside any probe:

| Setting | Default | Meaning |
|---------|---------|---------|
| `initialDelaySeconds` | 0 | Wait this long after the container starts before the first check |
| `periodSeconds` | 10 | How often to check |
| `timeoutSeconds` | 1 | How long to wait for an answer before counting a failure |
| `successThreshold` | 1 | Consecutive passes needed to count as healthy again (must be 1 for liveness and startup) |
| `failureThreshold` | 3 | Consecutive failures before Kubernetes gives up and acts |

Failure takes **`failureThreshold` failures in a row**, not one. So with the defaults, a liveness probe needs about 3 × 10 = 30 seconds of consecutive failures before the container is restarted.

---

## Experiment 1: Readiness Probe

This Pod needs 30 seconds to "load". It creates a file when ready, and the readiness probe checks for that file.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ready-demo
  labels:
    app: ready-demo
spec:
  containers:
    - name: app
      image: busybox
      command: ['sh', '-c', 'sleep 30; touch /tmp/ready; sleep 3600']
      readinessProbe:
        exec:
          command: ['cat', '/tmp/ready']
        initialDelaySeconds: 5
        periodSeconds: 5
```

Run it, with a Service in front:

```bash
kubectl apply -f ready-demo.yaml
kubectl expose pod ready-demo --name=ready-svc --port=80
kubectl get pod ready-demo -w
kubectl get endpointslices -l kubernetes.io/service-name=ready-svc -w     # in a second terminal
kubectl describe pod ready-demo | tail -12
```

Start the watch **immediately** after applying, or you will miss the first 30 seconds (we missed it the first time).

What happens:

| Time | Pod | Service endpoints |
|------|-----|-------------------|
| 0-30s | `0/1 Running` | Empty, so no traffic reaches the Pod |
| about 35s | `1/1 Running` | The Pod IP appears |

In `describe`, the `Events:` section shows each failed check:

```
Warning  Unhealthy  47s (x5 over 67s)  kubelet  Readiness probe failed: cat: can't open '/tmp/ready': No such file or directory
```

- `x5 over 67s`: it failed 5 times, once per `periodSeconds: 5`, until the file existed.
- The message is the probe command's own output, so it tells you *why* it failed.
- `RESTARTS` stayed at 0. **A failing readiness probe never restarts the container**; it only removes the Pod from traffic.

> `kubectl get endpoints` still works, but `v1 Endpoints` is deprecated in newer Kubernetes in favor of **EndpointSlices**. Both list the Pod IPs behind a Service, so know both names.

Clean up: `kubectl delete pod ready-demo` and `kubectl delete svc ready-svc`.

---

## Experiment 2: Liveness Probe

This Pod creates a health file, then deletes it after 20 seconds to pretend the app got stuck.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: live-demo
spec:
  containers:
    - name: app
      image: busybox
      command: ['sh', '-c', 'touch /tmp/healthy; sleep 20; rm -f /tmp/healthy; sleep 3600']
      livenessProbe:
        exec:
          command: ['cat', '/tmp/healthy']
        initialDelaySeconds: 5
        periodSeconds: 5
```

```bash
kubectl apply -f live-demo.yaml && kubectl get pod live-demo -w
kubectl describe pod live-demo | tail -15
```

We saw: `1/1 Running`, and then `RESTARTS 1` at about 67 seconds, without touching the Pod.

**Why 67 seconds and not about 25?**

| Time | What happens |
|------|--------------|
| about 3s | Container starts, creates the file |
| about 8s | First probe (after `initialDelaySeconds: 5`) passes |
| about 23s | The file is removed, standing in for "the app got stuck" |
| about 28s, 33s, 38s | Three probes in a row fail (`failureThreshold` is 3) |
| about 38s | The kubelet decides the container is dead and sends a stop signal (SIGTERM) |
| about 68s | The container's main process (`sh`, as PID 1) ignores SIGTERM, so after the default **30-second grace period** (`terminationGracePeriodSeconds`) the kubelet force-kills it |

Then the container restarts, and the cycle repeats forever: create the file, wait 20 seconds, remove it, fail the probe, restart. So `RESTARTS` keeps climbing, roughly once a minute.

In `describe`, `Events:` shows `Unhealthy ... Liveness probe failed: cat: can't open '/tmp/healthy'` (3 times), then `Killing ... failed liveness probe, will be restarted`.

**Readiness vs liveness, as tested:**

| | Readiness probe | Liveness probe |
|---|---|---|
| Question | Can this Pod take traffic? | Is this container alive? |
| On failure | Removed from Service endpoints | Container killed and restarted |
| `RESTARTS` | Unchanged | Goes up |

Clean up: `kubectl delete pod live-demo`.

---

## Startup Probe

### The problem
Your app takes 3 minutes to start. A liveness probe with `initialDelaySeconds: 5` and the defaults starts failing about 15 seconds in, after 3 failures in a row. The kubelet kills the app **before it ever finishes starting**, it restarts, and the same thing happens again. The app never gets to start.

### The fix
A startup probe protects the slow start:

- While the startup probe has **not yet succeeded**, the liveness and readiness probes are switched **off**.
- When it succeeds, it stops running, and liveness and readiness take over.
- If it never succeeds within its allowed time, the container is killed and restarted, and the startup probe starts from scratch.

The allowed startup time is:

```
failureThreshold × periodSeconds
```

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10
  failureThreshold: 30        # 30 × 10s = 300s allowed to start
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 5            # only begins after the startup probe passes
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 5
```

### Worked example
The app can take up to 3 minutes (180 seconds) to start, and you check every 10 seconds. The minimum is 180 / 10 = **18** failures. But 18 leaves no margin: if the app takes 181 seconds, it is killed. So pick a safer number such as 24 or 30 (240 or 300 seconds).

### Why not just a large `initialDelaySeconds`?
A big fixed delay makes **every** start wait the full time, even when the app starts fast, and a real hang during that delay isn't detected. A startup probe moves on as soon as the app is ready, and still allows the slow case.

---

## Probes and Rolling Updates

During a Deployment rolling update, Kubernetes waits for each **new** Pod to become Ready before it removes an old one.

- **With a readiness probe:** the new Pod is only counted as ready, and only receives traffic, after it passes the check. The old Pod keeps serving until then, so users don't see errors.
- **Without one:** the new Pod counts as ready the moment the container starts, traffic arrives before the app can answer, and users see the errors listed at the top of this file.

A readiness probe is what makes a rolling update safe.

---

## Good Habits and Common Mistakes

- **Always add a readiness probe** to anything that receives traffic.
- **Keep liveness probes simple.** A liveness check should only test whether the app itself is stuck. If it also checks an external database and the database goes down, **every** Pod fails liveness and restarts at once, which makes the outage worse. Dependency checks belong in the **readiness** probe, if anywhere.
- **Don't make probes too aggressive.** A tiny `timeoutSeconds` or `failureThreshold: 1` on a slow app causes needless restarts.
- **Use a startup probe** for slow-starting apps instead of a huge `initialDelaySeconds`.
- **Check the probe command exists** in the image. If `curl` is missing, an `exec` probe that uses it fails. Prefer `httpGet`.
- **Match the port** in the probe with the port the app really listens on.
- **A `Running` Pod with `0/1` READY** is a probe failure, not a crash. Read `describe`.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| `Running` but `READY 0/1` | Readiness probe failing | `kubectl describe pod <pod>` and read `Events:` |
| Service has no endpoints but the Pod is Running | The Pod is not ready (or labels don't match the selector) | Check READY, then check the selector against the Pod labels |
| `RESTARTS` keeps going up | Liveness probe failing, or the app crashing | `kubectl describe pod`, `kubectl logs <pod> --previous` |
| App is killed during startup | Liveness probe starts too early for a slow app | Add a startup probe |
| Probe fails with "executable file not found" | The `exec` command isn't in the image | Use `httpGet` or a command that exists |
| All Pods restart together | A liveness probe depends on an external service | Make liveness check only the app itself |

Useful commands:

```bash
kubectl describe pod <pod>                        # probe failures show under Events
kubectl logs <pod> --previous                     # logs of the container before its last restart
kubectl get pod <pod> -w                          # watch READY and RESTARTS change
kubectl get endpointslices -l kubernetes.io/service-name=<svc>
```

---

## Exam Tips (CKAD)

- Generate the starting file, then add the probe by editing it:
  ```bash
  kubectl run mypod --image=nginx --dry-run=client -o yaml > pod.yaml
  ```
- A probe goes **inside the container** entry, at the same level as `image` and `command`.
- Look up fields fast with `kubectl explain pod.spec.containers.livenessProbe` (and `readinessProbe`, `startupProbe`).
- Know the defaults: `periodSeconds` 10, `timeoutSeconds` 1, `failureThreshold` 3, `successThreshold` 1.
- Check your work with `kubectl get pod`, `kubectl describe pod` and `kubectl get endpointslices` or `kubectl get endpoints`.
- Classic exam wordings: "add a readiness probe that checks `/ready` on port 80", "add a liveness probe that runs `cat /tmp/healthy`", "the app takes up to N seconds to start".

---

## Summary

```
Running ≠ Ready      → the container started, but it may not be able to answer yet
Readiness probe      → failing means out of the Service's endpoints; never restarts
Liveness probe       → failing means kubelet restarts the container
Startup probe        → pauses the other two until the app has started; time = failureThreshold × periodSeconds
httpGet / tcpSocket / exec / grpc → the four ways to check
failureThreshold     → consecutive failures needed before acting (default 3)
Rolling updates      → readiness probes keep users from seeing errors during a deploy
Liveness rule        → check only the app itself, not its dependencies
```