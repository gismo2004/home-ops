# CLAUDE.md

Guidance for Claude Code (or any agent) working in this repository.

**This repository is public.** This file holds only the general rules. Cluster-specific
operational notes (addresses, storage layout, per-app pitfalls, history) live in the untracked
`CLAUDE.local.md` next to it, which is loaded automatically. Read it before changing anything, and
add new notes of that kind there, not here.

## What goes into a public repo

- No credentials in plaintext, see "Secrets" below.
- Commit messages, comments and docs stay neutral and technical: what the setting does, not who
  uses which device, what happened, or why it was wanted.
- Settings that are personal by themselves (per-device rules, per-person exceptions, private
  lists) do not belong in a manifest. Put them in a SOPS secret or in a file on the app's own
  volume, and keep only the neutral mount in git.
- Operational history (incidents, dated findings, measurements) goes into `CLAUDE.local.md`.

## What this is

A FluxCD GitOps repo for a single-node Talos Linux Kubernetes cluster. Every cluster change is a
git commit to `origin/main`; Flux reconciles the live cluster to match the repo, not the other way
around.

## Environment & tooling

Tool versions are pinned in `.mise/config.toml` (the top-level `mise.toml` is an empty leftover
of the template). Run `mise install` once per checkout; its `[env]` block exports `KUBECONFIG`,
`SOPS_AGE_KEY_FILE`, `SOPS_CONFIG` and `TALOSCONFIG` from repo-relative paths. `kubectl` and
`talosctl` pins track the live cluster.

Common commands (`just --list --list-submodules` for the full menu):

- `just kube reconcile`: force Flux to pull. A GitHub webhook does this on every push, so only
  use it when reconciliation genuinely seems stuck.
- `just talos diff` / `just talos apply` / `apply-node <node>`: preview and apply machine config
  (shows a diff and asks first). `just talos upgrade-node <node>`, `just talos upgrade-k8s`.
- `just bootstrap talos` / `just bootstrap apps`: the two-phase cluster bootstrap.
- `sops -d <file>`: decrypt a `*.sops.yaml`. Never print or commit decrypted content. Encryption
  is a manual `sops -e -i <file>`; no hook does it.
- Pre-commit (`lefthook`) formats staged YAML/JSON/Markdown with `oxfmt`, formats `.justfile`s and
  mise config, and runs `zizmor` on workflows. If it fails with `oxfmt: not found`, run
  `export PATH="$HOME/.local/share/mise/shims:$PATH"` rather than skipping the hook.

## Repository layout

```
kubernetes/
  flux/cluster/ks.yaml     the root Kustomization ("cluster-apps"), applies ./kubernetes/apps
  apps/<group>/<app>/
    ks.yaml                the Flux Kustomization, points at ./app, sets targetNamespace
    app/kustomization.yaml lists that app's resource files
    app/helmrelease.yaml   almost always app-template, via chartRef -> app/ocirepository.yaml
  components/              shared building blocks (secrets, backup wiring)
bootstrap/                 helmfile-driven CRD/core-component bootstrap
talos/                     topf-rendered machine config (topf.yaml + fragments)
```

**`apps/default/` is a directory grouping, not the `default` namespace.** Each app sets its own
`targetNamespace` in its `ks.yaml`; a namespace is part of the backup identity, so moving an app
is not a rename.

**Never `kubectl apply -f` a repo file containing unresolved `${...}` placeholders:** it writes the
literal placeholder into the live object.

## Secrets

**Never put a credential in a manifest in plaintext** — API keys, passwords, tokens, also for
LAN-only apps. It goes in `app/secret.sops.yaml` (encrypt with `sops -e -i`) and reaches the
container via `envFrom`/`secretKeyRef`.

- `gitleaks` runs as a pre-commit hook and in CI (`.github/workflows/gitleaks.yaml`) with
  `.gitleaks.toml`: default rules plus a rule for credential-looking keys in YAML. Never skip the
  hook.
- A finding means: **rotate first**, then move it to SOPS. Deleting it from the file does not
  help, since the history is public. Add to `.gitleaksignore` only after rotating.
- Local-only files (`age.key`, `kubeconfig`, `talos/talosconfig`, `talos/rendered/`,
  `cluster.toml`, `deploy.key`, `CLAUDE.local.md`) are gitignored; keep it that way.

## Workflow: git+Flux for configuration, kubectl for state changes

Configuration (a resource's desired spec) belongs in git. State changes (scaling a Deployment,
deleting a pod or a stray cache PVC, triggering an existing CR) are fine via `kubectl`. A live
`kubectl patch` on something that _is_ configuration is silently reverted on the next reconcile.

**Per-app patches go in `app/kustomization.yaml`, never in `ks.yaml`'s `spec.patches`.** The root
`cluster-apps` Kustomization patches a `spec.patches` block onto every child, and that merge
replaces the list wholesale, so a child's own entries are dropped without any error. A `patches:`
block in `app/kustomization.yaml` works, also on component-generated resources, and shows up in a
local `kustomize build`. Target by `group`+`kind` only: `postBuild.substitute` runs after the
build, so at patch time a component object is still literally named `${KOPIUR_NAME}`.

## Validating a change before merge

- `kustomize build kubernetes/apps/<group>/<app>/app`, optionally piped into
  `kubeconform -strict -ignore-missing-schemas`. Literal `${KOPIUR_*}` placeholders in the output
  are expected; Flux substitutes them.
- CI's `flate` workflow runs `flate test all` against `kubernetes/flux/cluster` on every PR touching
  `kubernetes/**`. It is the closest thing to a dry-run of Flux's dependency graph; a clean
  `kustomize build` does not guarantee it passes. It never starts a container.
