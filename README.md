# Kubar

<p align="center">
  <img src="kubar-icon.png" alt="Kubar icon" width="128" height="128">
</p>

<p align="center">Your Kubernetes cluster in the macOS menu <b>bar</b>, and the <code>kubar</code> command line for Linux.</p>

- Switch kubeconfig contexts and check the connection
- Nodes with readiness and CPU/memory usage
- Browse namespaces, deployments and pods
- Restart deployments, delete deployments and pods
- `kubectl describe` for nodes, deployments and pods
- Pin any custom resources (Crossplane, Flux, cert-manager, Argo CD, …) by their Ready/Synced conditions

Kubar runs your own `kubectl` and kubeconfig, so every way you sign in to a cluster works.

## Download

Downloads are on the [latest release](https://github.com/junkpiano/kubar-releases/releases/latest):

- **macOS**: `Kubar.dmg`. Open it and drag Kubar to Applications. Signed with a Developer ID and notarized by Apple.
- **Linux (CLI only)**: `kubar-linux-x86_64.tar.gz` or `kubar-linux-aarch64.tar.gz`, the `kubar` command line
  as a static binary with no dependencies. There is no menu bar app for Linux.
  It needs `kubectl` on PATH.

  ```sh
  curl -sSfL https://github.com/junkpiano/kubar-releases/releases/latest/download/kubar-linux-$(uname -m).tar.gz | tar -xz
  ./kubar --help
  ```

Betas are on the [releases page](https://github.com/junkpiano/kubar-releases/releases), marked Pre-release. The latest is v1.2.0-beta.7, built from commit `c36b41b`.

## Pinning custom resources

List kinds or categories in `~/.config/kubar/pinned`, one per line, or with **Pin…** in the window.
Each one the cluster has gets a section with its resources, failing ones first. Common entries:

| Entry | Tool |
|---|---|
| `managed` | Crossplane managed resources |
| `kustomizations`, `helmreleases` | Flux |
| `certificates` | cert-manager |
| `applications` | Argo CD |

`kubar get [<entry>]` prints the same in a terminal.

## Signing in as a role or service account

To have Kubar act as an AWS IAM role, a Google service account or an Azure service principal, add a
kubeconfig context that signs in as it and pick that context in Kubar.
[docs/service-accounts.md](docs/service-accounts.md) shows how on EKS, GKE and AKS.

This repository only hosts the builds; the source is not public.
