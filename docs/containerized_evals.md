# Containerized Eval Cases

By default, agentic evaluations run every scenario as a subprocess inside the eval server pod. All scenarios share one filesystem, one Python environment, and one pod's CPU and memory.

**Containerized execution** runs each eval case as its own short-lived Kubernetes Job on dedicated, autoscaling GKE worker node pools. Enable it per run config with `containerization.enabled: true`.

> [!NOTE]
> Containerized execution supports the **Claude Code** generator (`generator: claude_code`) on batch `agent` / `geminicli` orchestrators only. Unsupported generators, non-agent orchestrators (for example `oneshot`, `interact`, `dataagent`), and streaming evaluations fail fast with `ValueError` instead of falling back to in-process execution.

## How it works

1. `AgentOrchestrator` reads `containerization:` from the run config. When disabled or absent, it runs the normal in-process `AgentEvaluator`.
2. `ContainerAgentEvaluator` splits the evalset into one scenario (or one trial when `num_trials > 1`) per `EvalCaseSpec`. Each spec bundles the scenario JSON, a trimmed run config, inlined model YAMLs, declared `env_files`, and small UTF-8 session files (up to 256 KiB each; 1 MiB ConfigMap limit).
3. `set_up_script` and `tear_down_script` run **once per run on the eval server** and are stripped from child specs so concurrent containers do not race on shared fixtures.
4. `WorkerPoolRouter` assigns cases round-robin across `worker_pools`, bounded by a process-wide per-pool concurrency cap shared by every active session on the server.
5. `KubernetesJobBackend` mounts the spec as a ConfigMap, submits a one-shot Job (`backoffLimit: 0`) to the selected worker pool, polls cluster state via a shared snapshot (2 `LIST` calls per poll interval regardless of active cases), reads the sentinel-delimited JSON result from `stdout` (logs go to `stderr`), and deletes succeeded Jobs (failed Jobs stay until `ttl_seconds_after_finished` when `keep_failed_jobs` is true).
6. The entire case — agent CLI turns, simulated user, and scorers — runs inside the case container. When `reporting.gcs_artifacts` is enabled (non-empty `bucket`, `delegated` not true), the case pod zips and uploads its own sandbox home to `gs://<bucket>/<path_prefix>/<job_id>/<case_id>.zip` (default `path_prefix: results`), records `artifact_uri`, and clears pod-local `fake_home` to `None`. On the server, `ContainerAgentEvaluator` verifies that `artifact_uri` matches the case's exact expected URI and `GcsReporter` skips rows that already have `artifact_uri` or null `fake_home`.

## One-time cluster setup

Worker pools live in the existing GKE cluster and scale to zero when idle. Taints keep case pods off the default pool (where the eval server runs) and keep other workloads off worker pools.

### 1. Create worker pools, RBAC, and the case ServiceAccount

Point `kubectl` at the target cluster first (for example via `gcloud container clusters get-credentials <gke-cluster> --location <zone-or-region> --project <gcp-project>`); `worker_pools.sh` does not modify kubeconfig. `LOCATION` accepts either a GKE zone (for example `us-central1-c`) or a region (for example `us-central1`); `ZONE` is also accepted as an alias.

```bash
PROJECT=<gcp-project> \
CLUSTER=<gke-cluster> \
LOCATION=<zone-or-region> \
CASE_GSA=<case-gsa>@<gcp-project>.iam.gserviceaccount.com \
  ./evalbench_service/k8s/worker_pools.sh create
```

To spread each pool across zones and avoid single-zone machine stockouts, set `NODE_LOCATIONS` (bounds then apply pool-wide via `--total-min-nodes` / `--total-max-nodes` with `LOCATION_POLICY=ANY`):

```bash
PROJECT=<gcp-project> \
CLUSTER=<gke-cluster> \
LOCATION=<zone-or-region> \
NODE_LOCATIONS=us-central1-a,us-central1-b,us-central1-f \
CASE_GSA=<case-gsa>@<gcp-project>.iam.gserviceaccount.com \
  ./evalbench_service/k8s/worker_pools.sh create
```

For a secondary namespace (such as `evalbench-test-namespace`), reuse the existing cluster-wide pools and apply only RBAC and the case ServiceAccount:

```bash
NAMESPACE=evalbench-test-namespace \
KSA=evalbench-test-ksa \
PROJECT=<gcp-project> \
CASE_GSA=<case-gsa>@<gcp-project>.iam.gserviceaccount.com \
  ./evalbench_service/k8s/worker_pools.sh rbac
```

> [!IMPORTANT]
> Keep `CASE_KSA` named `evalbench-case-ksa` in every namespace (including test namespaces). ServiceAccounts are namespace-scoped, and remote run configs cannot override `service_account` away from the default `evalbench-case-ksa`.

Set `DRY_RUN=1` on any subcommand (`create`, `rbac`, `delete`, `list`) to preview commands without calling `gcloud` or `kubectl`. Pass `NODE_SERVICE_ACCOUNT` separately if worker node VMs need a custom GCP service account, and `CASE_GSA_PROJECT` if `CASE_GSA` lives in a different GCP project than the cluster.

### 2. Minimal dispatcher RBAC

`evalbench_service/k8s/worker_rbac.yaml` creates `ServiceAccount/evalbench-case-ksa` (with `automountServiceAccountToken: false` and **no** RBAC bindings) and binds `Role/evalbench-case-dispatcher` only to the eval server's dispatcher KSA (`evalbench-ksa`):

| API group | Resource | Verbs | Used for |
|---|---|---|---|
| `batch` | `jobs` | `create`, `list`, `delete` | Submit cases, shared snapshot poll, orphan sweep, cleanup |
| `""` | `configmaps` | `create`, `list`, `patch`, `delete` | Mount case spec, attach Job ownerReference, ownerless sweep, cleanup |
| `""` | `pods` | `get`, `list` | Resolve server image digest, shared snapshot poll, log lookup |
| `""` | `pods/log` | `get` | Read sentinel-delimited case result |
| `""` | `serviceaccounts` | `get` | Preflight check that `evalbench-case-ksa` exists |

### 3. Eval server Deployment environment

The eval server Deployment needs the downward-API identity variables so case Jobs carry an `ownerReference` to the server pod (garbage-collecting in-flight Jobs if the server pod is deleted) and resolve the server's own image digest by default:

- `POD_NAME`, `POD_UID`, `POD_NAMESPACE` (already set in `evalbench.yaml` and `evalbench-test.yaml`).
- `EVALBENCH_SERVER_CONTAINER`: required when the server container name is not `evalbench-eval` and sidecars may be present (set to `evalbench-test-eval` in `evalbench-test.yaml`).

## Security and isolation model

| Isolated per case | Shared across cases |
|---|---|
| Container filesystem (`fake_home`, `/tmp`, Python env) | Worker node Linux kernel |
| Process namespace (PID 1 SIGTERM handler exits immediately) | Run-level `set_up_script` / `tear_down_script` fixtures |
| CPU, memory, and ephemeral-storage requests/limits | Workload Identity GCP service account (`CASE_GSA`) |
| Pod IP and zero Kubernetes API access (`evalbench-case-ksa`, token unmounted) | |
| `seccompProfile: RuntimeDefault` | |

- **Least-privilege `CASE_GSA`:** Case pods authenticate to GCP via Workload Identity (no mounted SA key secret needed). Bind `evalbench-case-ksa` to a dedicated least-privilege GCP service account that has only the APIs and test fixtures evaluations need — **never** cluster-admin or `container.*` roles. When `reporting.gcs_artifacts` is enabled, grant create-only object writes (`storage.objects.create`) scoped to a dedicated sandbox bucket or non-`results/` prefix rather than broad access to server result storage.
- **Root inside the container:** Case pods run as `uid=0` (same as the eval server) so Claude Code can `chown` its sandbox home for `claudeuser`. Each case can read its own `/etc/evalbench-case` mount, but cannot access other cases or the Kubernetes API.

## Run config reference

Start from [datasets/claude-code-tools/example_run_containerized_config.yaml](/datasets/claude-code-tools/example_run_containerized_config.yaml).

### Keys allowed in run configs sent to the eval server

`eval_service.py` enforces `reject_server_owned_settings`: a remote run config may only set these keys under `containerization:`:

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Turn on per-case container execution |
| `worker_pools` | required | List of pool names or `{name, max_concurrent, resources}` mappings |
| `max_concurrent_per_pool` | `8` | Cluster-wide cap on active cases per pool |
| `resources` | see below | Per-case `requests`/`limits` (`cpu`, `memory`, `ephemeral-storage`) |
| `env` | `{}` | Extra non-secret environment variables for case pods |
| `job_timeout` | `eval_case_timeout + 10m` | Kubernetes Job `activeDeadlineSeconds` (fallback `60m + 10m`) |
| `poll_interval_seconds` | `5` | Shared snapshot poll interval (clamped to `>= 1.0`) |
| `ttl_seconds_after_finished` | `900` | Retention window for kept failed Jobs and their ConfigMaps |
| `keep_failed_jobs` | `true` | Keep failed Jobs until TTL for `kubectl logs` / `describe` |
| `image_pull_grace_seconds` | `300` | Grace period for `ErrImagePull` / `ImagePullBackOff` / `ContainerCreating` |
| `unschedulable_grace_seconds` | `600` | Grace period for `Unschedulable` pods while pools scale from zero |

Default per-case resources when unspecified: `cpu` request `1` / limit `4`, `memory` request `4Gi` / limit `4Gi` (equal request and limit prevents OOM-killing neighbour pods), `ephemeral-storage` request `8Gi` / limit `20Gi`.

**Server-owned settings** (rejected in remote run configs; controlled by server defaults or deployment env vars): `backend`, `image`, `namespace`, `service_account`, `secrets`, `inherit_env`, `command`, `image_pull_policy`, `taint_key`, `taint_value`, `pool_selector_label`, `automount_service_account_token`, `bind_to_server_pod`, and `worker_pools[].node_selector`.

Case pods inherit `EVAL_GCP_PROJECT_ID`, `EVAL_GCP_PROJECT_REGION`, `GOOGLE_CLOUD_PROJECT`, and `GOOGLE_CLOUD_LOCATION` from the server environment when set (`env:` wins on collision).

### Server and local CLI environment variables

| Variable | Default | Purpose |
|---|---|---|
| `POD_NAME`, `POD_UID`, `POD_NAMESPACE` | downward API | OwnerReference binding and default Job namespace (`evalbench-namespace` fallback) |
| `EVALBENCH_SERVER_CONTAINER` | `evalbench-eval` | Container name used to resolve the server's immutable image digest |
| `EVALBENCH_CASE_IMAGE` | server digest (`self`) | Explicit case image override when not pinning to the server pod |
| `EVALBENCH_CONTAINER_EVAL_THREADS` | `512` | Max concurrent containerized `Eval` RPCs (separate from `EVALBENCH_EVAL_THREADS`) |
| `EVALBENCH_CONTAINER_DISPATCH_THREADS` | `512` | Shared thread pool for slot-holding cases |
| `EVALBENCH_ALLOW_LOCAL_KUBECONFIG` | unset | Set to `1` to allow submitting Jobs from outside a cluster via local kubeconfig |

## Reliability, multi-trial, and failure reporting

- **Self-image digest pinning:** Leaving `image` unset runs every case on the eval server pod's exact `@sha256:` digest (`imagePullPolicy: IfNotPresent`), preventing mid-run image drift.
- **RPC cancellation and cleanup:** Cancelling an `Eval` RPC cancels queued cases and deletes running Jobs. On server restart, a startup sweep deletes orphaned running Jobs and ownerless case ConfigMaps.
- **Fail-fast diagnostics:** Permanent startup errors (`InvalidImageName`, `ErrImageNeverPull`, `CreateContainerConfigError`) fail immediately; missing `evalbench-case-ksa` or RBAC `LIST` 403s fail in `prepare()` before any Job is created.
- **Failure categories and incomplete runs:** Harness/cluster failures produce a failure row tagged with `failure_category` (`capacity`, `startup`, `timeout`, `cancelled`, or `infrastructure`) instead of silently dropping the scenario. When any case fails to produce a result, partial results are still reported and the run finishes with an error (`incomplete_reason`).
- **Multi-trial (`num_trials > 1`):** Each trial expands into its own case container (`<scenario_id>_trial_<k>`) running **in parallel**. Cloud resources are not reset between trials; set `num_trials: 1` on scenarios that mutate shared cloud state.
- **Sandbox artifact uploads:** When `reporting.gcs_artifacts` is configured (and `delegated` is not true), each case pod uploads its sandbox archive before exiting using a 60 s upload timeout and a 256 MiB uncompressed archive cap, skipping hidden files/directories, `.venv`, `__pycache__`, `node_modules`, `venv`, symlinks, and special files. Upload runs on scored cases, `eval_case_timeout` timeouts, zero-row failures, and uncaught evaluator exceptions, and logs the error without failing the case if GCS is unreachable; it does **not** run when a pod is hard-killed (`activeDeadlineSeconds`, RPC cancel `SIGTERM`, or `OOMKilled`).
- **Unshippable local inputs:** Uploaded session directories, binary files, and files over 256 KiB fail up front with an error. `resolved_work_dir` is re-rooted to `/tmp/evalbench-work/<case_id>` without copying host files (a non-empty work dir logs a warning).

## Troubleshooting

- **Jobs stuck `Pending` / `failure_category=capacity`:** Verify node pools carry label `evalbench.io/worker-pool=<pool>` and taint `evalbench.io/dedicated=eval-worker:NoSchedule`, and that `resources.requests` fits `MACHINE_TYPE`.
  ```bash
  kubectl get nodes -L evalbench.io/worker-pool
  kubectl -n <namespace> get jobs -l app=evalbench-eval-case
  kubectl -n <namespace> describe job <job-name>
  ```
- **`Case service account ... does not exist` or RBAC 403:** Run `./evalbench_service/k8s/worker_pools.sh rbac` in the server's namespace.
- **`Case container produced no result payload`:** With `keep_failed_jobs: true`, inspect `kubectl -n <namespace> logs job/<job-name>` before `ttl_seconds_after_finished` expires.
- **Local CLI refuses kubeconfig:** Set `EVALBENCH_ALLOW_LOCAL_KUBECONFIG=1` and `EVALBENCH_CASE_IMAGE=<image>` intentionally before running against a cluster from a workstation.

## Related

- [Agentic evaluations](/docs/agentic-evals.md)
- [Claude Code agent testing](/docs/claude_code_agent_testing.md)
- [Run config reference](/docs/configs/run-config.md)
