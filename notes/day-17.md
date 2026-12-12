# Day 17: Gateway API with Envoy Gateway

## Commands

Baseline
- Guard on every write: `test "$(basename "$PWD")" = k8s-admin-lab && test "$(kubectl config current-context)" = kind-lab`
- `git status -sb` printed `## main...origin/main` (clean, level with the remote). `kubectl get nodes`: 3 Ready on v1.37.0, 56d old. `kubectl get ns`: only the default namespaces and `local-path-storage`. The CRD filter for `gateway|traefik|envoy` printed nothing.

Read the chart before installing
- `helm show chart oci://docker.io/envoyproxy/gateway-helm | grep -E '^(name|version|appVersion|kubeVersion):'` and `helm show crds oci://docker.io/envoyproxy/gateway-helm | grep -E '^  name: ' | sort`
- Pulled `docker.io/envoyproxy/gateway-helm:1.10.1`, digest `sha256:6f8228d0f6828ae86956ac0654d64d5687b6cfc61af41dc163f69e42f1599058`. `name: gateway-helm`, `version: 1.10.1`, `appVersion: v1.10.1`, no `kubeVersion` line.

Install
- `helm install eg oci://docker.io/envoyproxy/gateway-helm --version 1.10.1 -n envoy-gateway-system --create-namespace --wait --timeout 3m` (defaults, no values file).
- `kubectl -n envoy-gateway-system get pods,svc`, `kubectl get crd | grep -c -i gateway`, `kubectl get gatewayclass`.

GatewayClass and Gateway
- `k8s/d17-gateway.yaml` (commit `eea65d7`): GatewayClass `eg` (`controllerName: gateway.envoyproxy.io/gatewayclass-controller`) and Gateway `eg` in `d17` (`gatewayClassName: eg`, listener `http`, protocol HTTP, port 80). Then `kubectl create ns d17` and `kubectl apply`.
- Status read with jsonpath: `kubectl get gatewayclass eg -o jsonpath=...` and `kubectl -n d17 get gateway eg -o jsonpath=...`. `kubectl -n envoy-gateway-system get pods,svc`.

Backends
- `sed 's/namespace: d16/namespace: d17/' k8s/d16-backends.yaml > k8s/d17-backends.yaml` behind a `test -f` check. `diff | grep -c '^[<>]'` printed 8 (four objects, one namespace line each way). Commit `846d317`, then `kubectl apply` and `rollout status` for both Deployments.

Routes
- `k8s/d17-routes.yaml` (commit `ef4ba33`): HTTPRoutes `route-a` (host `a.example.test`, backend `app-a` port 80) and `route-b` (host `b.example.test`, backend `app-b` port 80). Both use `parentRefs: [{name: eg}]` and a `PathPrefix /` match.
- Status per route read with jsonpath (`Accepted`, `ResolvedRefs`).

Testing
- Terminal 1: `kubectl -n envoy-gateway-system port-forward svc/envoy-d17-eg-45254b60 8086:80`. Terminal 2: `curl -H 'Host: <name>' http://127.0.0.1:8086/`.

Broken route and fix
- `k8s/d17-route-broken.yaml` (commit `131e888`): HTTPRoute `route-c`, host `c.example.test`, backend `app-missing` port 80 (no such Service).
- `k8s/d17-svc-missing.yaml` (commit `019b47c`): Service `app-missing`, selector `app: app-b`, port 80 to target port 8080.

Cleanup
- `time kubectl delete ns d17`, then `kubectl delete gatewayclass eg`, then `helm uninstall eg -n envoy-gateway-system` and `kubectl delete ns envoy-gateway-system`.
- A check across 20 Gateway API and Envoy Gateway resource types in all namespaces (`kubectl get gateways,httproutes,... -A`), then deletion of the 21 CRDs matched by `gateway\.(envoyproxy\.io|networking\.k8s\.io|networking\.x-k8s\.io)$`.
- `git push` (`246f4a8..019b47c`). Leftover RBAC and a webhook found and removed (see What broke).

## What broke

1. The Gateway reported `Programmed=False (AddressNotAssigned)` right after creation.
2. Route `route-c` (missing backend) was accepted, but its status read `ResolvedRefs=False (BackendNotFound)`, and a request for `c.example.test` returned `HTTP/1.1 500 Internal Server Error`.
3. `curl` failed three times with `curl: (7) Failed to connect to 127.0.0.1 port 8086 ... Couldn't connect to server` (twice around the `route-c` tests, once after the Service fix).
4. After `helm uninstall eg` and the namespace delete, cluster-wide objects remained: 21 CRDs, a ClusterRole and ClusterRoleBinding named `eg-gateway-helm-certgen:envoy-gateway-system`, and a MutatingWebhookConfiguration `envoy-gateway-topology-injector.envoy-gateway-system`.

## Root cause

1. The proxy Service `envoy-d17-eg-45254b60` is type `LoadBalancer` and showed `EXTERNAL-IP <pending>`, with ports `80:32496/TCP`. Kind has no cloud load balancer to assign an address, which fits the reason code. The status shows the reason code and not the cause, so this is the likely reading.
2. `route-c` named `app-missing`, which did not exist. The condition message read: `Failed to process route rule 0 backendRef 0: service d17/app-missing not found.` The API server accepted the object with no error.
3. Nothing was listening on local port 8086. The `kubectl port-forward` process was not running. Why it ended is not shown.
4. The CRDs come from the chart's own CRD folder, which Helm does not remove on uninstall. The ClusterRole and binding carry `helm.sh/hook: pre-install, pre-upgrade` and `helm.sh/hook-weight: -1`, so they are hook resources, which the release does not track. The webhook configuration survived the uninstall and the namespace delete, and why is not shown.

## Fix

1. No fix needed. Requests worked through a port-forward while the status stayed `False`.
2. Created Service `app-missing` selecting `app-b` (commit `019b47c`). `route-c` then read `Accepted=True` and `ResolvedRefs=True`, and `c.example.test` returned `200 OK` with `hello from app-b`. The route was not edited.
3. Restarted the port-forward each time. The requests that followed got responses.
4. Deleted the CRDs (count 21 before the delete, none left after), deleted the ClusterRoleBinding and then the ClusterRole, then deleted the webhook configuration. A final search across ClusterRoles, ClusterRoleBindings, both webhook types and CRDs for `envoy|gateway` printed nothing.

## Findings

Install and chart
- The registry's newest chart was 1.10.1 (app v1.10.1). A documentation page found during research referred to v1.9.1, so it was behind the registry.
- The chart carries 21 CRDs in three groups: `gateway.envoyproxy.io` (8: `backends`, `backendtrafficpolicies`, `clienttrafficpolicies`, `envoyextensionpolicies`, `envoypatchpolicies`, `envoyproxies`, `httproutefilters`, `securitypolicies`), `gateway.networking.k8s.io` (10: `backendtlspolicies`, `gatewayclasses`, `gateways`, `grpcroutes`, `httproutes`, `listenersets`, `referencegrants`, `tcproutes`, `tlsroutes`, `udproutes`) and `gateway.networking.x-k8s.io` (3: `xbackends`, `xbackendtrafficpolicies`, `xmeshes`). The lab used 3 of the 21.
- The install ran under Helm v4.3.0: `STATUS: deployed`, `REVISION: 1`, deployed Thu Dec 10 2026 14:38:27 (local time). The controller Pod `envoy-gateway-689f65f696-6ftpk` was `1/1 Running`, and its Service `envoy-gateway` is `ClusterIP` `10.96.94.63` on 18000, 18001, 18002, 19001 and 9443. The CRD count after install was 21.
- The chart does not create a GatewayClass (`No resources found` after install). The class has to be declared separately. The cold rebuild needs the same `helm install` command, since no values file was used.

Gateway and status
- GatewayClass `eg`: `Accepted=True (Accepted)`. Gateway `eg`: `Accepted=True (Accepted)` and `Programmed=False (AddressNotAssigned)`.
- Envoy Gateway created a proxy Pod `envoy-d17-eg-45254b60-55499bf7b4-b4q4w` (`2/2 Running`) and a `LoadBalancer` Service `envoy-d17-eg-45254b60`, both in `envoy-gateway-system`, 43s after the Gateway appeared. The controller Pod was 40m old at that point.
- Both routes read `Accepted=True (Accepted)` and `ResolvedRefs=True (ResolvedRefs)`, with status filled in 14s after the apply.
- Production: `Programmed=False (AddressNotAssigned)` describes the external address. Traffic still flowed through a port-forward, so read status and send requests, because each shows something different.

Traffic
- The port-forward printed `Forwarding from 127.0.0.1:8086 -> 10080`, so Service port 80 lands on Pod port 10080.
- `a.example.test` returned `hello from app-a` and `b.example.test` returned `hello from app-b`.
- A host with no route (`unknown.example.test`) returned `HTTP/1.1 404 Not Found`, `content-length: 0`, no body. A route whose backend was missing (`c.example.test`) returned `HTTP/1.1 500 Internal Server Error`, `content-length: 0`. On Day 16, Traefik returned the same `404 page not found` for both cases. Here a client can separate "no route matched" from "a route matched and its backend is missing" by the status code alone.
- After the fix, `c.example.test` returned `200 OK` with `hello from app-b`, `content-type: text/html`, `content-length: 17`, `etag: "6b1b3468-11"` and `last-modified: Thu, 10 Dec 2026 23:23:20 GMT` (backend headers, unchanged by the proxy).

Status versus request
- A route can show `Accepted=True` and still not work. `Accepted` means the route attached to the Gateway, and `ResolvedRefs` means its backend exists. Read both.
- Ingress gave no warning for the same fault on Day 16. The Gateway API status named the rule, the backend reference and the Service in a message.

Cleanup
- `delete ns d17` took 15.908s. Days 13 and 14 took about 42s, and Day 15 took 15.6s. The output does not show why.
- After `kubectl delete gatewayclass eg`, the proxy Pod and its Service were gone from `envoy-gateway-system`, with the controller Pod (23h old) still running. The order used was the `d17` namespace, then the GatewayClass, then the controller.
- The ClusterRole `eg-gateway-helm-certgen:envoy-gateway-system` had rules on `mutatingwebhookconfigurations`: `get`, `list` and `watch` on all of them, and `update` and `patch` on the one named `envoy-gateway-topology-injector.envoy-gateway-system`. The binding's subject was the ServiceAccount `eg-gateway-helm-certgen` in `envoy-gateway-system`, a namespace that no longer existed.
- The webhook `topology.webhook.gateway.envoyproxy.io` had `failurePolicy=Ignore`, matched only `CREATE` of `pods/binding`, and was limited by namespace selector to `envoy-gateway-system`. It called Service `envoy-gateway`, port 9443, path `/inject-pod-topology`, which no longer existed. It could not have blocked anything.
- Production: after a Helm uninstall, search for three kinds of leftovers at cluster level: CRDs, hook RBAC and webhook configurations. Read each object's rules, subjects and `failurePolicy` before deleting. An early expectation that the ClusterRole covered Secrets was wrong, since it covered webhook configurations.
- The same leftover-check applies on Day 16 (25 Traefik CRDs). A leftover webhook configuration with the same name can make a later reinstall fail (known Helm behavior, not observed here).

## Not observed

- The first line of the Step 0 paste (the guard line). The paste started at `kubectl get ns`, and `git status -sb` and the node list were seen.
- How long `helm install --wait` took.
- What the second container in the `2/2` proxy Pod is.
- The `Programmed` condition after Step 3. It was not re-read.
- Why the port-forward ended each time before the `route-c` and fix tests. Terminal 1's output was not pasted for the restarted tunnels.
- Whether the proxy picked up the new Service at once or after a delay. The status was read straight after the apply, and the request came later.
- Why Envoy returned a 500 for a missing backend and a 404 for no route, and whether other versions differ. This is the behavior of v1.10.1 only.
- Headers the proxy sends beyond `date` and `content-length` on its own responses.
- Whether the webhook was created by the chart's templates or at runtime, and what the topology injector changes.
- Why Helm left the hook RBAC and the webhook in place. The Helm 4 documentation was not checked.
- Whether the proxy Pod passed through `Terminating` after the GatewayClass delete.
- Why the `d17` namespace delete took 15.9s against 42s on Days 13 and 14.
- `git status --short` after the individual Day 17 commits. After the push, `## main...origin/main` showed no `[ahead]`.
- The README versions table. It still lists `TBD` for Helm and Envoy Gateway. Observed values: Helm v4.3.0 and Envoy Gateway chart 1.10.1 (app v1.10.1).
