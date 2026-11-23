# Multi-Container Pods: Init Containers and Sidecars

Everything about putting more than one container in a Pod, explained like you are five.

---

## Table of Contents

1. [The Big Picture (the Kitchen Story)](#the-big-picture-the-kitchen-story)
2. [Why Put Two Containers in One Pod?](#why-put-two-containers-in-one-pod)
3. [What Containers in a Pod Share](#what-containers-in-a-pod-share)
4. [What They Do NOT Share](#what-they-do-not-share)
5. [Init Containers](#init-containers)
6. [Sidecar Containers](#sidecar-containers)
7. [The Native Sidecar (Newer Kubernetes)](#the-native-sidecar-newer-kubernetes)
8. [Other Patterns: Ambassador and Adapter](#other-patterns-ambassador-and-adapter)
9. [Working With More Than One Container (kubectl)](#working-with-more-than-one-container-kubectl)
10. [Init vs Sidecar: Side by Side](#init-vs-sidecar-side-by-side)
11. [Mistakes We Made (and How to Read the Errors)](#mistakes-we-made-and-how-to-read-the-errors)
12. [Troubleshooting](#troubleshooting)
13. [Exam Tips (CKAD)](#exam-tips-ckad)
14. [Summary](#summary)

---

## The Big Picture (the Kitchen Story)

Imagine a **Pod is a small kitchen**.

- The **main container** is the **chef**. The chef cooks the food (runs your app).
- An **init container** is the **helper who sets up before the restaurant opens**. They clean the table, put out the ingredients, and then go home. The chef only starts after the helper has finished.
- A **sidecar container** is the **assistant who works next to the chef all day**. They wash the dishes and carry the plates while the chef cooks.
- A **volume** is the **shared table**. Helpers and chefs put things on it and pick things up from it.

```
Pod (the kitchen)
├── initContainer  → the helper: sets things up, then leaves
├── container      → the chef: the main app
├── container      → the sidecar assistant: helps while the chef works
└── volume         → the shared table everyone can use
```

That's the whole topic. Everything below is the details.

---

## Why Put Two Containers in One Pod?

The normal rule is **one job per container**. But sometimes a second job is so tied to the first that the two must:

- run on the **same machine**,
- **talk to each other** easily,
- be **started, stopped and deleted together**.

For these cases, you give each job its own container and keep them in **one Pod**. A Pod is the thing Kubernetes schedules, scales and deletes, so everything inside moves as one family.

**Do not** put things in one Pod just because they are "part of the same app." A web app and its database should be **separate Pods**, because they scale differently. Use the same Pod only when the containers are tightly coupled.

---

## What Containers in a Pod Share

**1. The network.** All containers in a Pod have the **same IP address**, and they can reach each other on `localhost`.

```
Container A listens on port 80
Container B can call  http://localhost:80   ✅
```

Because they share one network, two containers in the same Pod **cannot both listen on the same port**.

**2. Volumes (if you mount them).** This is how containers pass files to each other. A volume is declared once at the Pod level, and each container that needs it mounts it:

```yaml
spec:
  containers:
    - name: a
      volumeMounts:
        - name: shared          # same name...
          mountPath: /data
    - name: b
      volumeMounts:
        - name: shared          # ...in both containers
          mountPath: /stuff     # each can mount it at its own path
  volumes:
    - name: shared
      emptyDir: {}
```

**3. (Optional) The process list.** If you set `shareProcessNamespace: true` on the Pod, containers can see each other's processes (for example `ps` in one shows the other's processes). It is off by default.

---

## What They Do NOT Share

**Their filesystems.** Each container has its own files from its own image. Container A cannot see container B's files unless both mount the same volume. That is why the shared table (volume) matters.

```
Container A files:  /app, /usr, /etc ...      (from image A)
Container B files:  /bin, /usr, /etc ...      (from image B)
Shared volume:      appears in both, at the mountPath you choose
```

They also have their own images, commands, environment variables, and restarts (one container can restart without the other).

---

## Init Containers

### What they are
Containers that run **before** the app containers, **one at a time, in order**, and each must **finish successfully** before the next one starts. Only when **all** of them are done do the normal containers start.

### Kid version
The helper comes in first, sets the table, and leaves. If the helper trips and drops everything, the restaurant doesn't open until they try again.

### What they are used for
- Wait until another service (such as a database) is reachable
- Create or migrate a database schema
- Download a file or config the app needs
- Fix folder permissions on a volume
- Fill a shared volume with starting data

### Example 1: prepare a web page for nginx

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:                 # the helper who goes first
    - name: prepare
      image: busybox
      command: ['sh', '-c', 'echo "<h1>prepared by init</h1>" > /work/index.html']
      volumeMounts:
        - name: shared
          mountPath: /work        # the helper sees the table at /work
  containers:                     # the chef
    - name: nginx
      image: nginx
      volumeMounts:
        - name: shared
          mountPath: /usr/share/nginx/html   # nginx serves files from here
  volumes:
    - name: shared
      emptyDir: {}
```

Run it:

```bash
kubectl apply -f init-demo.yaml
kubectl get pod init-demo -w
kubectl exec init-demo -c nginx -- cat /usr/share/nginx/html/index.html
```

The nginx image never created `index.html`. The init container put it on the shared table, and nginx found it there.

### Example 2: wait for a service before starting

```yaml
spec:
  initContainers:
    - name: wait-for-db
      image: busybox
      command: ['sh', '-c', 'until nslookup my-db-service; do echo waiting; sleep 2; done']
  containers:
    - name: app
      image: my-app
```

The init container keeps asking "does `my-db-service` exist yet?" The app does not start until the answer is yes.

### Several init containers
You can list more than one. They run **in the order written**, each finishing before the next begins:

```yaml
initContainers:
  - name: step-1-download
    ...
  - name: step-2-unpack
    ...
```

### Status you will see
While a Pod is initializing, `kubectl get pod` shows:

| STATUS | Meaning |
|--------|---------|
| `Init:0/1` | 0 of 1 init containers finished |
| `Init:1/2` | 1 of 2 finished |
| `PodInitializing` | Init containers are done, app containers are starting |
| `Running` | App containers are up |
| `Init:Error` / `Init:CrashLoopBackOff` | An init container is failing |

### Rules to remember
- If an init container **fails**, Kubernetes retries it (with the default `restartPolicy: Always` or `OnFailure`). The app containers never start while it keeps failing. If the Pod's `restartPolicy` is `Never`, the whole Pod fails.
- Init containers run **to completion**. They are not meant to stay running (see native sidecars below for the exception).
- Normal init containers do **not** have readiness or liveness probes.
- The `READY` column does not count init containers, only the app containers.
- You can read an init container's logs even after it finished: `kubectl logs <pod> -c <init-name>`. You can't `exec` into one that has finished.

---

## Sidecar Containers

### What they are
Helper containers that run **alongside** the main container for the **whole life of the Pod**. In the traditional way you write them as just **another entry under `containers:`**.

### Kid version
The assistant stands next to the chef all day, washing dishes and carrying plates, from opening time to closing time.

### What they are used for
- Collect log files and send them somewhere (log shipper)
- Refresh config or certificates while the app runs
- Sync files from a Git repo or a bucket into a volume
- A proxy in front of the app (service meshes work this way)

### Example: a log reader next to the app

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-demo
spec:
  containers:
    - name: writer                      # the chef: writes logs to a file
      image: busybox
      command: ['sh', '-c', 'while true; do echo "app log: $(date)" >> /logs/app.log; sleep 3; done']
      volumeMounts:
        - name: logs
          mountPath: /logs
    - name: reader                      # the sidecar: prints new lines
      image: busybox
      command: ['sh', '-c', 'tail -F /logs/app.log']
      volumeMounts:
        - name: logs
          mountPath: /logs
  volumes:
    - name: logs
      emptyDir: {}
```

Run it:

```bash
kubectl apply -f sidecar-demo.yaml
kubectl get pod sidecar-demo            # READY 2/2 : both containers running
kubectl logs sidecar-demo -c reader     # shows the app log lines
kubectl logs sidecar-demo -c writer     # shows nothing
```

**Why does `writer` show nothing?** `kubectl logs` shows only what a container prints to its screen (stdout/stderr). The writer sends its lines **into a file**, not to the screen. The reader opens the same file through the shared volume and prints each new line to **its** screen, where `kubectl logs` can see it. This is exactly how a log-shipping sidecar works with an app that writes logs to a file.

### Example: sharing the network (localhost)

```yaml
spec:
  containers:
    - name: web
      image: nginx
    - name: checker
      image: busybox
      command: ['sh', '-c', 'while true; do wget -qO- http://localhost:80 | head -n 4; sleep 5; done']
```

The `checker` container reaches nginx on `localhost:80`, because both containers are in the same Pod and share one network. No Service is needed. Check with `kubectl logs <pod> -c checker`.

---

## The Native Sidecar (Newer Kubernetes)

There was always one weakness with the traditional sidecar: a sidecar listed under `containers:` starts at the same time as the app and has no guaranteed order. And a Job's Pod would never finish if its sidecar kept running.

Newer Kubernetes fixes this with a **native sidecar**: an entry under `initContainers:` that has `restartPolicy: Always`.

```yaml
spec:
  initContainers:
    - name: log-shipper
      image: busybox
      restartPolicy: Always            # this makes it a sidecar
      command: ['sh', '-c', 'tail -F /logs/app.log']
      volumeMounts:
        - name: logs
          mountPath: /logs
  containers:
    - name: app
      image: busybox
      command: ['sh', '-c', 'while true; do echo hi >> /logs/app.log; sleep 3; done']
      volumeMounts:
        - name: logs
          mountPath: /logs
  volumes:
    - name: logs
      emptyDir: {}
```

How it behaves:
- It **starts before** the app containers (like an init container), in order with other init containers.
- It **keeps running** (it is not expected to exit) for the whole life of the Pod.
- It **stops after** the app containers finish, so Jobs can complete.
- It can have probes (normal init containers can't).

The traditional style (a second entry under `containers:`) still works everywhere and is what most simple examples and exam tasks use. This feature is stable in current Kubernetes versions, including the one used for CKAD at the time of writing.

---

## Other Patterns: Ambassador and Adapter

These two names appear in Kubernetes reading. They are special uses of a sidecar:

| Pattern | Kid version | What it does |
|---------|-------------|--------------|
| **Sidecar** | The assistant | Helps the main app (logs, sync, config refresh) |
| **Ambassador** | The messenger | A proxy for **outgoing** connections. The app talks to `localhost`, and the ambassador deals with the outside world (for example choosing which database to connect to) |
| **Adapter** | The translator | Reshapes the app's **output** into the format another system expects (for example turning custom metrics into a standard format) |

All three are just extra containers in the same Pod. The names describe their job.

---

## Working With More Than One Container (kubectl)

Once a Pod has more than one container, many commands need to know **which one** you mean. Use `-c <container-name>`.

```bash
kubectl logs <pod> -c <container>               # logs of one container
kubectl logs <pod> --all-containers             # logs of all of them
kubectl exec <pod> -c <container> -- <command>  # run a command in one container
kubectl exec -it <pod> -c <container> -- sh     # open a shell in one container
kubectl logs <pod> -c <init-container>          # logs of an init container (even after it finished)
kubectl describe pod <pod>                      # see each container's state and the Events
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name}'   # list container names
```

If you leave out `-c`, kubectl picks a default container and prints a note saying which one, or it asks you to choose.

**READY column:** `2/2` means 2 of the Pod's 2 app containers are ready. For a Pod with a failing sidecar it could say `1/2`.

---

## Init vs Sidecar: Side by Side

| | Init container | Sidecar |
|---|---|---|
| Kid version | Helper who sets up, then leaves | Assistant who stays all day |
| Written under | `initContainers:` | `containers:` (or `initContainers:` with `restartPolicy: Always` for native) |
| Runs | **Before** the app, one by one | **Together with** the app |
| Lifetime | Finishes and exits | Runs as long as the app does |
| If it fails | App does not start until it succeeds | App keeps running (sidecar restarts) |
| Counted in `READY` | No | Yes (for the traditional kind) |
| Typical use | Migrations, waiting for a dependency, downloads | Log shipping, proxies, sync |
| Shares data via | `emptyDir` | `emptyDir` |

**Quick test to choose:** "Must this finish **before** the app can start?" Init container. "Must this run **while** the app runs?" Sidecar.

---

## Mistakes We Made (and How to Read the Errors)

**1. `conatiners` typo.** `kubectl apply` complains about an unknown field. Read the field name in the message and compare it with the real spelling.

**2. `volume` instead of `volumes`.**
```
unknown field "spec.volume"
```
The field is `volumes` (with an **s**), like `containers`. The error shows the exact path, so look at that key first.

**3. `kill 1` to test a container restart.** `kubectl exec ... kill 1` is not a reliable way to crash a container, because Linux generally ignores signals sent to PID 1 from inside its own namespace. A container that exits by itself is a reliable test (`sh -c '...; sleep 20; exit 1'`).

**4. `ErrImagePull` / `ImagePullBackOff` on the first run.** Kubernetes could not pull the image at first (a slow or interrupted network). It retries with growing waits, and the Pod recovered by itself. This is not a YAML problem.

**5. Forgetting `-c`.** With several containers, `kubectl logs` and `exec` need the container name.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Pod stuck in `Init:0/1` | The init container is still running or failing | `kubectl logs <pod> -c <init-name>` and `kubectl describe pod <pod>` |
| `Init:CrashLoopBackOff` | The init command keeps failing | Read its logs; fix the command or the dependency |
| App container never starts | An init container never completes | Same as above; the app waits for all init containers |
| `READY 1/2` | One container is not ready or keeps crashing | `kubectl describe pod`, then `kubectl logs <pod> -c <name>` |
| Sidecar sees no files | The volume is not mounted in both containers, or the names or paths differ | Check `volumeMounts` in each container and the `volumes` name |
| Two containers fail on the same port | They share one network, so a port can only be used once | Change one container's port |
| `kubectl logs` shows nothing for an app | The app writes to a file, not to stdout | Use a sidecar to print the file, or change the app's logging |

---

## Exam Tips (CKAD)

- `kubectl run` cannot create a multi-container Pod. Generate a starting file and edit it:
  ```bash
  kubectl run mypod --image=nginx --dry-run=client -o yaml > pod.yaml
  ```
  Then add the second container, the `initContainers:` section and the volume by editing the file.
- Remember the three parts of sharing a volume: the volume is declared once under `spec.volumes`, and each container that needs it has a `volumeMounts` entry using the **same name**.
- Use `kubectl explain pod.spec.initContainers` (or `pod.spec.containers`) to look up fields quickly if the docs are available.
- Check your work: `kubectl get pod` (is `READY` what you expect?), `kubectl logs <pod> -c <name>`, `kubectl exec <pod> -c <name> -- cat <file>`.
- Typos are the most common time-waster: `containers`, `initContainers`, `volumes`, `volumeMounts`, `mountPath`.

---

## Summary

```
Pod            = a kitchen; all containers inside share one IP and can use localhost
Volume         = the shared table; the only way containers share files
initContainers = helpers who go first, one by one, and must finish
containers     = the chef and (traditional) sidecar assistants, all running together
Sidecar        = a helper that runs next to the app the whole time
Native sidecar = an init container with restartPolicy: Always (starts first, keeps running)
Ambassador     = a sidecar that handles outgoing connections
Adapter        = a sidecar that reshapes the app's output
-c <name>      = how you pick one container for logs and exec
```