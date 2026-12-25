# Day 20: Probes, QoS and zero-downtime rollout

## Commands

Baseline
- Guard on writes: `test "$(basename "$PWD")" = k8s-admin-lab`. Every kubectl command names the cluster (`kubectl --context kind-lab`).
- Load tool: `get pod load`, `logs load --tail=2`, `logs load | grep -c FAIL`, `exec load -- sh -c 'grep -E "^TCP" /proc/net/sockstat'`. Result: Running, RESTARTS 0, AGE 3d22h to 3d23h, `ok=3654107 fail=13`, grep 0, `tw 1139` to `1172`.
- History: `rollout history deploy/web | tail -5`. Revisions 12, 13, 14, 15, CHANGE-CAUSE `<none>`.

Rollback
- Baseline `21:18:38 ok=3658647 fail=13`, `rollout undo deploy/web`, `rollout status --timeout=120s`. Success, with last-applied-configuration warning.
- After `21:18:55 ok=3658967 fail=13`, history 12, 13, 15, 16, `image=app:2`, `ready=3/3`.

Re-run and recovery
- Second undo: baseline `ok=3670587 fail=13`, rollout timed out 1/3 updated, after `ok=3672847 fail=13`, history 12, 13, 16, 17, live readiness `path: /nope`.
- Files: `k8s/d20-web.yaml` app:2 `/health`, `k8s/d20-web-badprobe.yaml` app:2 `/nope`.
- Recovery: `apply -f k8s/d20-web.yaml`, baseline `ok=3677727 fail=13`, after `ok=3677947 fail=13`, revision 18, `path=/health`, `ready=3/3` via `-o json | jq`.

Proof
- `diff -f k8s/d20-web.yaml`: no output, `diff-exit=0`. Endpoints 3, Pods `web-d4fd4656c-*` x3 1/1 Running RESTARTS 0 AGE 21h, final `ok=3682147 fail=13`.
- Git: first commit attempt in wrong repo failed pathspec, nothing committed. In lab repo `main`, status clean before note, k8s files already committed.

## What broke

1. `grep -c FAIL` returned 0 while counter showed `fail=13`.
2. Broken readiness `/nope` never became Ready, rollout timed out 1/3.
3. Second `rollout undo` restored broken template as revision 17.
4. jsonpath revision blank, then `invalid array index` error.
5. Commit ran in `enterprise-aiops-langgraph`, pathspec failed.
6. `notes/day-20.md` missing in lab repo when checked.

## Root cause

1. Log trimmed, counter kept lifetime total. `fail=` is truth.
2. `/nope` never returns 200, new Pods get no endpoints, old Pods serve. Gate working.
3. Undo restores previous revision whatever it is, not idempotent, copies template forward, reuses and renumbers ReplicaSet.
4. Annotation dots parsed as separators, bracket form not accepted. Use `jq`.
5. Wrong directory in prompt, `;` chain continued after failed add.
6. Heredoc had not landed in lab repo.

## Fix

1. Trust `fail=` delta, baseline before each change.
2. Restore `/health`.
3. Apply good file, revision 18, idempotent, updates last-applied-configuration.
4. Use `get deploy web -o json | jq`.
5. Verify pwd, branch, remote before commit.
6. Rewrite note in lab repo, verify ls, head, status.

## Findings

Pass line, corrected
- No new failures: lifetime `fail=13`, delta 0 every step, rollback +320 ok, recovery +220 ok.

Readiness as a gate
- Broken Pods never entered endpoints, 3 good endpoints stayed, Pods AGE 21h survived toggles.

Undo versus apply
- Undo fast, not idempotent, file left broken. Apply idempotent, diff exit 0 proves agreement, exit 1 means differences.

Measuring tool first
- AGE, RESTARTS, ok rate, tw prove tool health before interpreting numbers.

Production
- Bad readiness is safe, bad liveness restart-loops. Fix file in same change as rollback.

## Not observed

- When or why the 13 failures occurred, FAIL lines trimmed.
- QoS class, requests and limits not printed.
- Liveness bad-path behaviour, only readiness tested.
- Commit hashes for k8s files, status clean only.
- Whether endpoints dropped below 3 during toggles.
- README Versions table still not updated.
