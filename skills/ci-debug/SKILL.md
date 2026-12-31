---
name: ci-debug
description: Triage a failing GitHub Actions run from the first failing step to a verified fix. Covers pulling failed logs and artifacts with gh, separating root cause from cascade, and the known failure modes of this project's self-hosted mlops-ghrunner pool, including shared-home git config poisoning checkout, SSH being unusable in the runner's user namespace, missing host tools, inotify exhaustion, pruned image tags, and private module auth. Use this skill whenever the user pastes a run or job URL, says CI is red or failing, a job failed, E2E failed, the runner is broken, or asks to debug, fix, monitor, rerun, or explain CI.
---

# CI Debug

Debug a red pipeline by finding the first failing step, naming the layer it
belongs to, and proving the fix. The expensive mistake is treating a cascade as
the cause and rerunning before there is a hypothesis.

## Stance

- Read the logs before touching anything. The first failing step is the cause;
  later red steps are usually fallout.
- Name the layer: workflow or repo, runner host, or application. Each has a
  different owner and a different fix.
- Rerun only to test a stated hypothesis. Say what the rerun will prove.
- A job that dies in under a minute is usually plumbing. One that dies after
  minutes usually reached the application.
- Keep host actions separate from repo changes. They are reviewed and applied by
  different people.

## 1. Pull the evidence

The URL contains the run and job ids.

```bash
gh run view <run-url|run-id>                 # jobs, step status, annotations
gh run view --job <job-id>                   # step-level pass/fail
gh run view --log-failed --job <job-id>      # only the failing steps
gh run view --log --job <job-id>             # full log, find the last green step
gh api repos/<owner>/<repo>/actions/jobs/<job-id> \
  -q '.steps[] | "\(.number) \(.name) \(.started_at) \(.completed_at) \(.conclusion)"'
```

`Set up job` prints the runner name and machine name. Note whether the run is
self-hosted; most failures below are specific to self-hosted pools.

Download the artifacts before they expire, then read them:

```bash
gh run download <run-id> -D /tmp/run-artifacts
```

The skip-e2e artifact contains `summary.md`, `up.log`, `install.log`,
`runtest.log`, and `cleanup.log`. The summary's image table names the source of
every image (`E2E override` or `Chart default`), which is often the answer. The
tw-healthchain artifact is different; see the tw-healthchain section below.

## 2. Classify by first failing step

| First failure | Layer | Look at |
| --- | --- | --- |
| Set up job, pre-checkout | runner | label, runner online, disk, network |
| checkout | auth, git config | token permissions, shared global config |
| setup (Go, Kind, kubectl, Helm, registry login) | runner tooling | PATH, host packages, user namespace |
| run (make, cluster create, install, tests) | application or infra | images, inotify, chart, credentials |

These are almost never the root cause:

- `Publish summary` failing because the workspace is missing.
- artifact upload finding no files.
- `Cleanup` failing with `make: No such file or directory`.
- `Post` steps.
- `ambiguous argument 'HEAD'` or "Unable to clean or reset the repository":
  checkout recovering a workspace left behind by a prior failed attempt.

## 3. Known failure modes

### 3.1 Checkout fetches over SSH, "Bad owner or permissions"

Symptom: checkout fails with `Could not read from remote repository`, or with
`Bad owner or permissions on /etc/ssh/ssh_config.d/...`.

Cause: some job ran

```bash
git config --global url."ssh://git@github.com/".insteadOf "https://github.com/"
```

on a non-ephemeral runner whose home directory is shared. `actions/checkout`
copies `$HOME/.gitconfig` into its temporary HOME, so the next job rewrites its
token-authenticated HTTPS origin to SSH and loses the token.

Check: the checkout log contains `Copying '/ghrunner/.gitconfig'`, and the fetch
is over `ssh://`. The previous job's post-step will also copy the file.

Fix: never write global git config in CI. Scope rewrites through the environment
(`GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_0`, `GIT_CONFIG_VALUE_0` exported with
`$GITHUB_ENV`) or a per-job `GIT_CONFIG_GLOBAL` under `$RUNNER_TEMP`. On the host,
clear the stale entry:

```bash
HOME=/ghrunner git config --global --unset-all 'url.ssh://git@github.com/.insteadOf'
```

### 3.2 SSH cannot work inside the runner user namespace

Symptom: the same `Bad owner or permissions` error survives `chown root:root`
and `chmod 644`, yet `ssh -G github.com` as the runner user works on the host.

Cause: the service runs in a user namespace. `/proc/self/uid_map` maps only the
runner uid, host root is unmapped, every root-owned file appears owned by
`nobody`, and OpenSSH requires system config to be owned by uid 0. The failure
happens before authentication, so a key or deploy key changes nothing.

Check from inside a job:

```bash
id
cat /proc/self/uid_map
stat -Lc '%u:%g %a %n' /etc/ssh/ssh_config.d/*.conf
ssh -G github.com; echo "exit=$?"
```

Fix: do not use SSH for CI auth. Use authenticated HTTPS. Also do not plan on
`sudo` or `apt`: install tools as the runner user under `$RUNNER_TEMP`. Only
removing the namespace (for example `PrivateUsers=` on the systemd unit) makes
SSH viable.

### 3.3 Private modules need a credential

Symptom: `go: downloading github.com/<org>/<private>` followed by
`exit status 128`, `404`, or a username prompt.

Cause: the per-run `GITHUB_TOKEN` is scoped to the workflow's repository and
cannot read a different private repository.

Fix: use a fine-grained token with Contents read-only on that repository, stored
as a repo secret, and passed to a reusable workflow explicitly through
`on.workflow_call.secrets` plus every caller. Rewrite only the org path so the
token is not sent for public modules:

```yaml
- name: Configure private Go access
  env:
    CI_TOKEN: ${{ secrets.CI_TOKEN }}
  run: |
    {
      echo 'GIT_CONFIG_COUNT=1'
      echo "GIT_CONFIG_KEY_0=url.https://x-access-token:${CI_TOKEN}@github.com/<org>/.insteadOf"
      echo 'GIT_CONFIG_VALUE_0=https://github.com/<org>/'
    } >> "$GITHUB_ENV"
```

Do not use `secrets: inherit` when one read-only token is enough.

### 3.4 Missing host tools

Symptom: `required tool not found: kubectl`, or `make: command not found`
(exit 127).

The E2E harness checks `docker kubectl helm go jq ssh-keygen`. Install what can
be installed without root into the job (pinned kubectl matching the cluster
minor, static jq into `$RUNNER_TEMP`). `make` belongs in the runner image, and
must be verified on every runner in the pool, not only the one that failed
first: the pool can be heterogeneous.

### 3.5 inotify exhaustion

Symptom: control plane, CNI, and StorageClass come up, then `Joining worker
nodes` fails on every attempt with `kubelet-check ... not healthy after 4m0s`
and the hint `required cgroups disabled`. `kind export logs` may also fail, so
no kubelet logs are captured.

Check on the Docker host, not in the job:

```bash
sysctl fs.inotify.max_user_instances fs.inotify.max_user_watches
docker info -f '{{.OperatingSystem}} | {{.Architecture}} | {{.ServerVersion}}'
docker context inspect default
```

Fix:

```bash
sudo sysctl -w fs.inotify.max_user_instances=1024
sudo sysctl -w fs.inotify.max_user_watches=524288
```

Persist under `/etc/sysctl.d/`. If the daemon is Docker Desktop, apply it inside
the VM. Docker context matters: the daemon may be a different machine than the
runner.

### 3.6 Pruned image tags and stale chart defaults

Symptom: `ErrImagePull` or `not found` for an image, a rollout that waits until
timeout, or a chart default that points at `branch-...`.

Cause: registry cleanup deletes branch tags older than about a month and only
excludes `vX.Y.Z` tags. Any default or pin to a branch tag eventually returns
404, even if it worked at release time.

Check the exact manifest, not just the tag list:

```bash
TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:<owner>/<repo>:pull&service=ghcr.io" \
  | jq -r .token)
curl -s -o /dev/null -w '%{http_code}\n' \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.oci.image.index.v1+json, application/vnd.docker.distribution.manifest.v2+json" \
  "https://ghcr.io/v2/<owner>/<repo>/manifests/<tag>"
```

Fix: point chart defaults at released tags. In the E2E summary, a component
whose source is `Chart default` is not covered by the build matrix and is the
first place to look.

### 3.7 A standalone dispatch has no images

Symptom: `gh workflow run` on a branch fails with
`_branch-<branch>-<sha>: not found`.

Cause: a non-PR dispatch derives images from the triggering revision. A branch
with no build has no such tags.

Fix: run through the PR path (`e2e` label, base-branch fallback) or build images
for the branch. This is usage, not a workflow bug.

### 3.8 A run cancelled right after a green job

Symptom: every job is `success`, but the run conclusion is `cancelled`.

Check the step timings. A timeout fails the step with an explicit message; a
cancellation can land after the last job finished. Look for a newer run in the
same concurrency group or a manual cancel. Rerun the same commit; if it passes,
record it as noise and move on.

## 4. This project's runner pool

- Labels `mlops-ghrunner` for builds and `mlops-ghrunner-e2e` for the live E2E.
  The machine is `tus1-309-blade-01` with runner services `e2e-1..6` that share
  `HOME=/ghrunner`.
- Workspaces are `/ghrunner/skip-e2e-<n>/_work`. E2E state lives under
  `e2e/.e2e`, and CI uploads `e2e/.e2e/ci-artifacts/<run>-<attempt>/`.
- Jobs run in a user namespace. The Docker socket works; `sudo`, `apt`, and
  `ssh` do not.
- E2E entry point is `make -C e2e run-plan`. `decoy` creates kind clusters
  (`kindest/node:v1.37.0`). See `docs/e2e.md` for host prerequisites such as
  inotify.
- `e2e.yaml` is reusable and manually dispatchable. `ci.yaml` runs `e2e-ci` only
  when the PR has the `e2e` label and after `bake-ci`. `release.yaml` runs
  `e2e-release`.
- The private `github.com/tensorwavecloud/decoy` module is read over HTTPS with
  the `CI_TOKEN` secret.

### tw-healthchain E2E

The repository `tensorwave-sandbox/tw-healthchain` has a different, single-job
workflow: `.github/workflows/e2e.yaml`. It runs on the same
`mlops-ghrunner-e2e` label and:

1. installs Go, Decoy, kind, Helm, and kubectl;
2. builds the cluster with `make cluster-up`, `make argocd-install`, and
   `make apps-install`;
3. runs `make e2e` (baseline suite, then the ECC fault suite);
4. collects diagnostics on failure;
5. deletes `tw-healthchain-e2e-ci-<run>-<attempt>` with `make cluster-delete`
   on every exit path once Decoy has written cluster state.

Triggers are `workflow_dispatch`, a push to `main`, and `pull_request` types
`opened, synchronize, reopened, labeled` gated on the `e2e` label. A newer push
to a labelled PR replaces the old run; unrelated label changes get their own
concurrency group and are ignored. Main runs are never cancelled.

`CI_TOKEN` is the single private credential. It is used for the Decoy install
(`go install github.com/tensorwavecloud/decoy/cmd/decoy@v0.0.4`), the GHCR chart
and image pulls, and the `tensorwavecloud/skip` Git repository. The workflow
scopes the Go rewrite to `github.com/tensorwavecloud/` through
`GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_0`, not a global git config. It writes the
token to a `$RUNNER_TEMP` file for the Makefile, which creates the Argo CD
repository credentials and Kubernetes pull secrets.

Manual dispatch inputs override component images and chart versions. An empty
input keeps the value committed in `e2e/applicationsets`, so a blank field is
normal, not a failure:

- `tw_auto_recovery_image_repo`, `tw_auto_recovery_image_tag`,
  `tw_auto_recovery_chart_version`
- `tw_gpuhc_controller_image_repo`, `tw_gpuhc_controller_image_tag`,
  `tw_gpuhc_controller_chart_version`
- `skip_slurmd_image_repo`, `skip_slurmd_image_tag`, `skip_chart_version`

Local equivalents: copy `.env.example` to `.env` and set `GHCR_USERNAME` plus
`GHCR_TOKEN_FILE`; the same overrides are the `TW_*`/`SKIP_*` Make variables.
`make apps-render` renders them into `.e2e/applicationsets/` (gitignored) and
`make apps-install` applies that copy.

The committed `tw-gpuhc-controller` image tag is `e2e-pr16-bf521d3`, a PR-style
tag. If a default run fails with `ErrImagePull`/`not found`, check the tag with
the manifest probe in 3.6 before assuming the workflow or chart is wrong; a
manual dispatch can override `tw_gpuhc_controller_image_tag`.

The workflow sets `ORBSTACK=0` and strips the `rosetta:` block into
`$RUNNER_TEMP` because the E2E runner is native Linux. Do not remove the block
from the committed `e2e/decoy/cluster.yaml`; macOS runs still need it.

Failure artifacts are named `e2e-<run>-<attempt>` and contain `status.txt`,
`nodes.txt`, `pods.txt`, `applications.yaml`, `events.txt`, and
`decoy-status.txt`.

## 5. Report

Use this template. Keep host actions out of the repo-change list.

```text
Verdict: <layer> / <one-line root cause>
Evidence: <timestamps and log lines, or artifact files>
Fix: <repo change with files, or host command with who applies it>
Verification: <run or job, and the line that proves it>
Open items: <anything intentionally left>
```

## 6. Do not

- Do not run `git config --global` in a workflow, or rewrite all of github.com
  when only one org needs the token.
- Do not treat summary, upload, cleanup, or post-step failures as the cause.
- Do not rerun to "see".
- Do not chmod `/etc/ssh` and expect SSH to work while the user namespace exists.
- Do not point chart defaults or image pins at `branch-` tags.
- Do not treat an empty tw-healthchain dispatch input as missing config; an
  empty input selects the value committed in `e2e/applicationsets`.
- Do not assume the runner that failed represents the pool.
