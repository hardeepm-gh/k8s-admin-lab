# Day 18: metrics-server and the HPA

## Commands

Baseline
- Guard on every write: `test "$(basename "$PWD")" = k8s-admin-lab && test "$(kubectl config current-context)" = kind-lab`. From Step 3 onward, reads and writes also name the cluster (`kubectl --context kind-lab`, `helm --kube-context kind-lab`).
- `git status -sb` printed `## main...origin/main`, top commit `97d4174` (Day 17 notes). `kubectl get ns`: only the default namespaces and `local-path-storage`, 58d old.
- `kubectl top nodes` printed `error: Metrics API not available`, and `kubectl get apiservice | grep -i metrics` printed nothing.

Read the chart before installing
- `helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/`, `helm repo update`, `helm search repo metrics-server/metrics-server --versions | head -4`.
- `helm show chart ... | grep -E '^(name|version|appVersion|kubeVersion):'`, `helm show crds ... | grep -c '^kind: CustomResourceDefinition'`, `helm template ms metrics-server/metrics-server -n kube-system | grep -E '^kind: ' | sort | uniq -c`.

Install, failure and fix
- `helm install metrics-server metrics-server/metrics-server --version 3.14.0 -n kube-system --wait --timeout 90s` (no values file).
- `helm history metrics-server -n kube-system`, `kubectl -n kube-system get pods -l app.kubernetes.io/name=metrics-server`, `kubectl -n kube-system logs deploy/metrics-server --tail=12`.
- `helm show values metrics-server/metrics-server --version 3.14.0 | grep -n -A3 '^args'` (line 104, `args: []`).
- `k8s/d18-metrics-server-values.yaml` (commit `89600b6`): `args:` with `--kubelet-insecure-tls`. Then `helm upgrade metrics-server metrics-server/metrics-server --version 3.14.0 -n kube-system -f k8s/d18-metrics-server-values.yaml --wait --timeout 90s`.
- `kubectl -n kube-system get pods -l app.kubernetes.io/name=metrics-server; kubectl top nodes`.

The Metrics API
- `kubectl --context kind-lab get apiservice v1beta1.metrics.k8s.io`, `kubectl --context kind-lab top pods -A --sort-by=cpu | head -6`, `kubectl --context kind-lab get --raw /apis/metrics.k8s.io/v1beta1/nodes/lab-worker`.

Test app image check
- `docker manifest inspect registry.k8s.io/hpa-example | grep -E '"architecture"' | sort | uniq -c` (no output), `docker manifest inspect ... | head -12`, `docker pull registry.k8s.io/hpa-example`, `docker image inspect registry.k8s.io/hpa-example --format 'platform={{.Os}}/{{.Architecture}} ports={{.Config.ExposedPorts}} cmd={{.Config.Cmd}}'`.

Burner app and HPA
- `k8s/d18-burn.yaml` (commit `f796fc4`): Deployment `burn` and Service `burn` in `d18`. busybox:1.36 with `httpd` serving a CGI script `/cgi-bin/burn` that loops 300000 times, `requests: cpu 100m, memory 32Mi`, `limits: cpu 500m, memory 64Mi`, `terminationGracePeriodSeconds: 5`, `replicas: 1`. Service port 80 to target port 8080.
- Timing test: a throwaway Pod sent five sequential requests to `http://burn/cgi-bin/burn`.
- `k8s/d18-hpa.yaml` (commit `a325310`): HPA `burn`, `autoscaling/v2`, target Deployment `burn`, `minReplicas: 1`, `maxReplicas: 5`, CPU `Utilization` target 50.
- `kubectl -n d18 get hpa` at creation and 60s later, `kubectl -n d18 describe hpa burn | grep -A14 -E '^Metrics:|^Conditions:'`.

Load and scale
- Terminal 1: `kubectl --context kind-lab -n d18 get hpa burn -w`. Terminal 2: `kubectl --context kind-lab -n d18 run load --image=busybox:1.36 --restart=Never -- sh -c 'while true; do wget -q -O- http://burn/cgi-bin/burn >/dev/null; done'`.
- `kubectl --context kind-lab -n d18 get hpa,pods -o wide`, `get events --sort-by=.lastTimestamp | grep -i -E 'rescale|hpa'`, `top pods -n d18`.
- After the load stopped: `describe hpa burn | grep -A9 '^Conditions:'`, `diff -f k8s/d18-burn.yaml | grep -E '^[+-] +replicas'`, and a 12-round watch loop (30s apart) of `get hpa burn --no-headers` with `date -u +%T`.

Cleanup
- `time kubectl --context kind-lab delete ns d18`: 15.742s. `helm --kube-context kind-lab uninstall metrics-server -n kube-system`: `release "metrics-server" uninstalled`.
- A search of APIServices, ClusterRoles, ClusterRoleBindings and both webhook types for `metrics` printed nothing. `kubectl top nodes` printed `error: Metrics API not available`.
- `git push` (`97d4174..a325310`). `## main...origin/main`, three Day 18 commits on the remote: `89600b6`, `f796fc4`, `a325310`.

## What broke

1. `helm install metrics-server ... --wait --timeout 90s` failed: `Error: INSTALLATION FAILED: resource Deployment/kube-system/metrics-server not ready. status: InProgress, message: Available: 0/1`, then `context deadline exceeded`. `helm history` recorded revision 1 as `failed` (updated Sat Dec 12 13:20:29 2026).
2. The Pod `metrics-server-c4994bc54-lwb7s` was `0/1 Running` with 0 restarts (4m2s old). Its log repeated, for all three nodes: `Failed to scrape node ... tls: failed to verify certificate: x509: cannot validate certificate for 172.19.0.x because it doesn't contain any IP SANs` (`172.19.0.3` is `lab-worker2`, `172.19.0.2` is `lab-worker`, `172.19.0.4` is `lab-control-plane`), plus `Failed probe ... probe="metric-storage-ready" err="no metrics to serve"`.
3. In Step 3, `kubectl get apiservice v1beta1.metrics.k8s.io` returned `NotFound`, `kubectl top pods -A` returned `error: Metrics API not available`, and the raw Metrics API request returned `the server could not find the requested resource`. `kubectl config current-context` then printed a different kind cluster with a single control-plane node.
4. `docker manifest inspect registry.k8s.io/hpa-example | grep -E '"architecture"'` printed nothing. The manifest was a single image, not a list. `docker image inspect` reported `platform=linux/amd64`, `ports=map[80/tcp:{}]`, `cmd=[apache2-foreground]`. The lab nodes are arm64.
5. During the load, the HPA stayed at its cap: `cpu: 98%/50%` to `124%/50%` at 5 replicas (max 5).

## Root cause

1. The Pod never became Ready, because the readiness probe `metric-storage-ready` depends on metrics-server having collected data, and it had none (see 2).
2. metrics-server connects to each kubelet by IP address, and the kubelet serving certificates carry no IP address in their SANs, so TLS verification fails and nothing is scraped. The log states this.
3. The shell was pointed at the other cluster, so the Metrics API genuinely did not exist there. Kubeconfig is one file shared by every terminal, and the active context changed between Step 2 and Step 3. Which action switched it is not shown.
4. `hpa-example` is published only as amd64. A single-image manifest carries no architecture field, which is why the filter printed nothing.
5. The load is one client sending requests in a loop. Adding replicas divides the same work, so each Pod's utilization falls but stays above the target, and the HPA keeps asking for more than `maxReplicas` allows. This reading comes from the CPU numbers, and `ScalingLimited` was not read during the load.

## Fix

1. Created `k8s/d18-metrics-server-values.yaml` (`args: [--kubelet-insecure-tls]`), committed it (`89600b6`), then `helm upgrade` of the existing release (revision 2, `STATUS: deployed`, `LAST DEPLOYED: Sat Dec 12 13:30:24 2026`, image `registry.k8s.io/metrics-server/metrics-server:v0.9.0`). Helm 4.3.0 upgraded the `failed` release without complaint.
2. The new Pod `metrics-server-995d47bd7-czktp` was `1/1 Running`. `kubectl top nodes` printed `lab-control-plane` 97m (0%) 1301Mi (10%), `lab-worker` 15m (0%) 403Mi (3%), `lab-worker2` 22m (0%) 295Mi (2%).
3. Switched back with `kubectl config use-context kind-lab` and named the cluster in each later command (`--context kind-lab`). Rereads then succeeded: `v1beta1.metrics.k8s.io` was `kube-system/metrics-server`, `AVAILABLE True`.
4. Did not use `hpa-example`. Built a CPU burner from `busybox:1.36` (busybox `httpd` runs CGI), which runs natively on arm64.
5. Deleted the namespace `d18` at the end of the test. No fix applied during the test.

## Findings

Chart and install
- Newest chart 3.14.0 (app 0.9.0), then 3.13.1 (0.8.1) and 3.13.0 (0.8.0). No `kubeVersion` limit. 0 CRDs. `helm template` listed 1 `APIService`, 2 `ClusterRole`, 2 `ClusterRoleBinding`, 1 `Deployment`, 1 `RoleBinding`, 1 `Service`, 1 `ServiceAccount`.
- On kind, the install needs `--kubelet-insecure-tls`, and the cold rebuild must apply `k8s/d18-metrics-server-values.yaml`. The flag disables kubelet certificate verification and is a lab shortcut (the project describes it as for testing). The proper fix, kubelet serving certificates signed by the cluster CA, was not tried.
- A `failed` Helm release leaves its objects on the cluster. The name is taken, so the fix was `helm upgrade`, not a second `install`.

The Metrics API
- Raw `NodeMetrics` for `lab-worker`: `timestamp 2026-12-13T18:07:23Z`, `window 20.014s`, `usage` cpu `14865544n` (about 14.9m) and memory `389Mi`. CPU is stored in nanocores, and `kubectl top` converts it. Each reading is a ~20s average.
- `kubectl top pods -A --sort-by=cpu` top rows: `kube-apiserver-lab-control-plane` 31m/659Mi, `etcd-lab-control-plane` 14m/128Mi, `kube-controller-manager-lab-control-plane` 12m/89Mi, `kube-scheduler-lab-control-plane` 7m/35Mi, `metrics-server-995d47bd7-czktp` 3m/30Mi.
- `kubectl top nodes` shows `0%` for 97m of CPU. The percentage is against node capacity, and Day 9 showed the kind nodes advertise 15 CPUs each. Node capacity was not printed on Day 18.

Test app
- Five sequential requests to the burner returned `ok` and took `total=2s` (one-second clock). The CGI works in this busybox build.
- The image check changed the plan: `hpa-example` is amd64, the nodes are arm64. A single-image manifest hides its architecture from `manifest inspect`, and the image's own config (`docker image inspect`) shows it. The pull used `latest`, digest `sha256:581697a37f0e136db86d6b30392f0db40ce99c8248a7044c770012f4e8491544`. Whether the image would run under emulation was not tested.

HPA behavior
- At 17s and 77s old, the HPA read `cpu: 0%/50%` with 1 replica. It had a reading at the first look.
- `describe hpa` metric line: `resource cpu on pods (as a percentage of request): 0% (0) / 50%`. Conditions at creation: `AbleToScale=True (ScaleDownStabilized)`, `ScalingActive=True (ValidMetricFound)`, `ScalingLimited=False (DesiredWithinRange)`.
- Load results (Terminal 1 watch): `0%/50%` at 1 replica, `497%/50%` at 1, `500%/50%` at 4, `155%/50%` at 5, then 89 to 124% at 5 for the rest of the paste.
- Events: `SuccessfulRescale` `New size: 4` and `New size: 5`, both `Normal`, reason `cpu resource utilization (percentage of request) above target`. By Pod ages, the first scale-up came about 32s after the load started and the second about 15s later. The count went 1, 4, 5 and not 1 to 5 in one step. A per-step growth limit fits that, but the output does not say so.
- Per-Pod CPU at 5 replicas: 99m, 157m, 134m, 94m, 63m (requests were 100m), about 547m in total. The load Pod used 3m. The total stayed near the single-Pod figure of about 500m, so the replicas shared the same work.
- Placement: 3 `burn` Pods on `lab-worker` and 2 on `lab-worker2`, none on the control plane. The `load` Pod ran on `lab-worker`.
- After the load stopped: `103%`, `59%`, then `0%` at 5 replicas (HPA age 38m), with no scale-down event yet in the list taken at that moment.
- A day later: HPA age 21h, 1 replica, `0%/50%`, events expired (`grep rescale` printed nothing). Conditions: `AbleToScale=True (ReadyForNewScale)`, `ScalingActive=True (ValidMetricFound)`, `ScalingLimited=True (TooFewReplicas)` with message `the desired replica count is less than the minimum replica count`, `ScaledToZero=False (NotScaledToZero)`. `kubectl diff -f k8s/d18-burn.yaml | grep replicas` printed nothing.
- Production: the HPA's percentage is usage over the request, so the request defines the target. Events expire, so a scale-down must be watched live with timestamps. A manifest with `replicas: 1` and an HPA that has scaled to 5 disagree, and `apply` of the file would side with the file (not observed here). Autoscaled Deployments normally omit `replicas` from the file.

Cleanup
- `delete ns d18` took 15.742s. Days 15 and 17 took about 15.6s and 15.9s with a 5-second grace period, and Days 13 and 14 took about 42s with the 30-second default. The `burn` Pods had a 5-second grace period. The output does not show the cause.
- metrics-server left no cluster-wide leftovers: the search for `metrics` across APIServices, ClusterRoles, ClusterRoleBindings and both webhook types printed nothing. The chart has no CRDs, and its rendered objects showed no hooks.
- A second `helm uninstall` returned `Error: uninstall: Release not loaded: metrics-server: release: not found`, which confirmed the first.

## Not observed

- The scale-down: its delay after the load stopped, its size steps and its events. It finished before the watch loop began, and the events had expired.
- `ScalingLimited=True (TooManyReplicas)` at the cap. `describe hpa` was not run during the load.
- Whether the live Deployment and the file disagreed at 5 replicas. The `kubectl diff` ran after the scale-down and printed nothing.
- The time the `load` Pod was deleted, and its delete output.
- Why the HPA's first readings were available at once, and what generated the `ScaleDownStabilized` reason in the first `describe` before any scale-up.
- Whether a per-step growth limit explains 1 to 4 to 5.
- What changed the active kubectl context between Step 2 and Step 3.
- Node CPU capacity today. The `0%` reading is explained by the Day 9 finding, not by a fresh measurement.
- Whether `hpa-example` would run under emulation on these nodes.
- The ScalingActive/AbleToScale conditions during the load itself.
- `git status --short` after the individual Day 18 commits. After the push, `## main...origin/main` showed no `[ahead]`.
- The README Versions table. It still lists `TBD`. Observed values: Helm v4.3.0, Envoy Gateway chart 1.10.1, Traefik chart 42.3.2, metrics-server chart 3.14.0 (app v0.9.0).
