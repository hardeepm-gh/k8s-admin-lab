# Day 19: Affinity, anti-affinity and topology spread

## Commands

Baseline
- Guard on writes: `test "$(basename "$PWD")" = k8s-admin-lab`. Every kubectl command names the cluster (`kubectl --context kind-lab`).
- First run: `git status -sb` printed `## main...origin/main`, top commit `3471157` (Day 18 notes). `kubectl get nodes` failed (see What broke).
- Second run: 3 nodes `Ready` on v1.37.0, 62d old. `kubectl get nodes -L kubernetes.io/hostname,topology.kubernetes.io/zone`: the `HOSTNAME` column equals each node name, the `ZONE` column is empty for all three. Taints: `lab-control-plane` has `NoSchedule` on `node-role.kubernetes.io/control-plane`, the two workers have none.

Six Pods, no rules
- `k8s/d19-plain.yaml` (commit `a62f70e`): Deployment `plain`, 6 replicas, busybox:1.36 `sleep 3600`, `requests: cpu 10m, memory 8Mi`, `terminationGracePeriodSeconds: 5`. Then `kubectl create ns d19`, `apply`, `rollout status`. Count per node: `kubectl -n d19 get pods -l app=plain -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c`.

Required anti-affinity
- `k8s/d19-anti.yaml` (commit `1464a65`): Deployment `anti`, 3 replicas, `podAntiAffinity` `requiredDuringSchedulingIgnoredDuringExecution`, `labelSelector: app=anti`, `topologyKey: kubernetes.io/hostname`. Then `get pods -l app=anti -o wide` and `get events --field-selector reason=FailedScheduling -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | sort -u`.

Preferred anti-affinity
- `k8s/d19-soft.yaml` (commit `ed368b1`): Deployment `soft`, 3 replicas, `preferredDuringSchedulingIgnoredDuringExecution`, `weight: 100`, same selector and topology key (under `podAffinityTerm`). Then `get pods -l app=soft -o wide` and `get deploy anti soft`.

Topology spread
- `k8s/d19-spread.yaml` (commit `1112398`): Deployment `spread`, 6 replicas, `topologySpreadConstraints` with `maxSkew: 1`, `topologyKey: kubernetes.io/hostname`, `whenUnsatisfiable: DoNotSchedule`, `labelSelector: app=spread`. Per-node count with phase, then `get deploy spread` and the `FailedScheduling` messages for the `spread` Pods.
- A web search for the `nodeTaintsPolicy` field, then the fix: one added line, `nodeTaintsPolicy: Honor`, in the same file (commit `d6b8ba7`), applied with `kubectl apply`. Count after 40s.

Scale-down
- `kubectl -n d19 scale deploy/spread --replicas=2`, then `get pods -l app=spread -o wide` after 20s. Then `kubectl apply -f k8s/d19-spread.yaml` and a per-node count after 30s.

Cleanup
- `time kubectl --context kind-lab delete ns d19`: 21.964s. `get ns` listed only the default namespaces and `local-path-storage`, 66d old.
- `git push` (`3471157..d6b8ba7`). `## main...origin/main`, five Day 19 commits on the remote: `a62f70e`, `1464a65`, `ed368b1`, `1112398`, `d6b8ba7`.

## What broke

1. The first `kubectl get nodes` failed with `connection refused`: five `memcache.go:381 Couldn't get current server API group list` errors for `https://127.0.0.1:57871/api?timeout=32s`, then `The connection to the server 127.0.0.1:57871 was refused`.
2. A code block meant for reading (a diagram of the anti-affinity rule) was pasted into the terminal. zsh answered `zsh: missing end of string`, then `zsh: command not found: labelSelector:` and `zsh: command not found: topologyKey:`.
3. The `anti` Deployment (3 replicas, required anti-affinity) stayed at `2/3`. One Pod, `anti-54d9988df9-tk8w2`, was `0/1 Pending` with no node.
4. The `spread` Deployment (6 replicas, `maxSkew: 1`, `DoNotSchedule`) stayed at `2/6`. Four Pods were Pending (`nmwm7`, `sc4b6`, `wcfvb`, `zmnbb`), and one Pod was Running on each worker.
5. A statement made in chat earlier, that the Day 14 `web` Pods landed two on one worker, was wrong.

## Root cause

1. Not confirmed. The Docker and container checks (`docker info`, `docker ps -a --filter name=lab-`, the kubeconfig server address, `kind get clusters`) were not run, and the cluster answered again on the next run. The port 57871 is the same one in the Day 12 outage. This is the third outage with no confirmed cause, after Days 7 and 12.
2. The block was explanatory text in a code block, and not a command. Nothing was executed, and no cluster or repo state changed.
3. The rule is `required`, and there are only two schedulable nodes. The scheduler message for the Pending Pod read: `0/3 nodes are available: 1 node(s) had untolerated taint(s), 2 node(s) didn't match pod anti-affinity rules. preemption: 0/3 nodes are available: 1 Preemption is not helpful for scheduling, 2 No preemption victims found for incoming pod.` The 1 is the control-plane node with its taint, and the 2 are the workers that each already ran an `anti` Pod. The counts add up to 3 nodes.
4. The message for all four Pending Pods was: `0/3 nodes are available: 1 node(s) had untolerated taint(s), 2 node(s) didn't match pod topology spread constraints. preemption: ...` (same preemption text). The Kubernetes documentation states that `nodeTaintsPolicy` defaults to `Ignore`, which includes tainted nodes in the skew calculation. The tainted control-plane node would then count as an area with zero matching Pods, making the lowest count 0, so each worker could hold at most 1 Pod. The 1 + 1 result, the message split and the documented default fit this reading. The output does not state it directly.
5. On Day 14 the first two `web` Pods were on different workers (`ftkcq` on `lab-worker`, `nhpwx` on `lab-worker2`). The two-on-one-worker layout came from Day 12, when a scale-down left both survivors on `lab-worker2`.

## Fix

1. No fix applied. Left as cause unconfirmed.
2. None needed.
3. No fix applied for the required rule. It is behaving as written. The `soft` Deployment (preferred rule) placed all three Pods.
4. Added `nodeTaintsPolicy: Honor` to the constraint (commit `d6b8ba7`, applied with `kubectl apply`). After 40s: 3 Pods `Running` on `lab-worker`, 3 `Running` on `lab-worker2`, and the Deployment at `6/6`.
5. Corrected here. No change to the earlier notes was needed.

## Findings

Three rules, three things they match
- Node affinity matches node labels. Pod anti-affinity matches other Pods' labels (presence). Topology spread constraints match counts of matching Pods per area. A topology key is a node label name, and `kubernetes.io/hostname` makes each node one area. The cluster has no zone label, so a zone key has nothing to match.

Results
- `plain` (no rules, 6 Pods): 3 on `lab-worker` and 3 on `lab-worker2`, none on the control plane.
- `anti` (required anti-affinity, 3 Pods): 2 Running on different workers (`dblkq` on `lab-worker`, `n5k4s` on `lab-worker2`) and 1 Pending. The Deployment read `2/3` at 31s and was still `2/3` at 4m50s.
- `soft` (preferred anti-affinity, weight 100, 3 Pods): all Running, 2 on `lab-worker` (`jcjtl`, `nmg2f`) and 1 on `lab-worker2` (`v6fc2`). The Deployment read `3/3`.
- `spread` (default policy): 1 + 1 Running, 4 Pending, `2/6`. After `nodeTaintsPolicy: Honor`: 3 + 3, `6/6`.
- After scaling `spread` to 2, the survivors were one per worker (`tq74p` on `lab-worker2`, `tzz9k` on `lab-worker`, both 6m4s old). Applying the file brought it back to 6, 3 on each worker.

Required versus preferred
- A required rule gives a guarantee and can leave Pods Pending. A preferred rule only adds to a node's score and always schedules. `anti` read `2/3` and `soft` read `3/3`, with the same rule shape. The preferred form needs an extra `podAffinityTerm` level and a `weight`.

Reading `FailedScheduling`
- Pod listings show `Pending` and nothing else, and every running Pod looks healthy. The `FailedScheduling` event carries the scheduler's explanation. The counts in the message split the nodes by reason and add up to the node total.
- The preemption text at the end of the message is the scheduler also checking whether evicting a lower-priority Pod would help. Here it reported `1 Preemption is not helpful for scheduling, 2 No preemption victims found for incoming pod`. Why the two counts differ is not shown.

Topology spread
- `maxSkew: 1` allows any number of Pods while keeping counts within 1 of each other. Anti-affinity cannot express that.
- `nodeTaintsPolicy`: documented default `Ignore` (tainted nodes counted as areas), `Honor` includes a tainted node only if the Pod tolerates its taint. The documentation lists the field as GA since Kubernetes 1.33, and the cluster is v1.37.0.
- Production: most real clusters taint their control-plane nodes, so a strict `maxSkew: 1` rule can leave most replicas Pending on a cluster with spare capacity. The symptom looks like a capacity problem and is not.

Timing of rules
- The affinity fields end in `IgnoredDuringExecution`: the rule is checked when a Pod is placed, and a running Pod is never moved by it. In the scale-down test the survivors were balanced, but the output does not show which Pods were removed or how, so this run neither confirms nor refutes that a scale-down can unbalance a Deployment.

Cleanup
- `delete ns d19` took 21.964s with 5 Deployments and their Pods. Days 15, 17 and 18 took about 15.6 to 15.9s with the same 5-second grace period. A larger namespace is a possible explanation, and the output does not show the cause.

## Not observed

- The cause of the first `connection refused`. The Docker and kind diagnostics were not run, so Docker state, container state and the kubeconfig address were not checked. This is the third outage with an unconfirmed cause.
- Whether the control-plane node was actually counted as an area in the `spread` calculation. Only the 1 + 1 result, the message split and the documented default point to it.
- Which four `spread` Pods were removed in the scale-down, in what order, and how the choice was made.
- A scale-down starting from an uneven layout.
- The creation order of the `soft` Pods, and whether a second run places the extra Pod on the other worker.
- Why the two preemption counts differ in the `FailedScheduling` message.
- Node affinity and zone-based spreading. The cluster has no zone labels, and neither was tested today.
- Whether the rolling replacement after adding `nodeTaintsPolicy: Honor` happened in one step or several.
- The `git status --short` output after the individual commits. After the push, `## main...origin/main` showed no `[ahead]`.
- The README Versions table. It still lists `TBD`. Observed values so far: Helm v4.3.0, Envoy Gateway chart 1.10.1, Traefik chart 42.3.2, metrics-server chart 3.14.0.
