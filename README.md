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
- **Linux**: `kubar-linux-x86_64.tar.gz` or `kubar-linux-aarch64.tar.gz`, a static binary with no dependencies.
  It needs `kubectl` on PATH.

  ```sh
  curl -sSfL https://github.com/junkpiano/kubar-releases/releases/latest/download/kubar-linux-$(uname -m).tar.gz | tar -xz
  ./kubar --help
  ```

Betas are on the [releases page](https://github.com/junkpiano/kubar-releases/releases), marked Pre-release. The latest is v1.2.0-beta.6, built from commit `c3e845c`.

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

## Clusters that don't allow personal accounts

Some organisations let only service accounts reach a cluster's API, through context-aware or
conditional access. Kubar has no login of its own: it runs `kubectl` with your kubeconfig. So add a
context whose user signs in as a service account, and pick that context in Kubar.

On GKE, impersonate the service account:

```sh
kubectl config set-credentials my-sa \
  --exec-api-version=client.authentication.k8s.io/v1beta1 \
  --exec-command=gke-gcloud-auth-plugin \
  --exec-interactive-mode=Never \
  --exec-env=CLOUDSDK_AUTH_IMPERSONATE_SERVICE_ACCOUNT=<name>@<project>.iam.gserviceaccount.com
kubectl config set-context my-cluster-sa --cluster=<cluster entry> --user=my-sa
```

- Before that:
  - sign in with `gcloud auth login`, since impersonation starts from your account
  - have the role `roles/iam.serviceAccountTokenCreator` on the service account, in a project
    with the IAM Service Account Credentials API enabled
  - be able to reach the endpoint (VPN, for example)
  - have the cluster entry from `gcloud container clusters get-credentials`
- Put the variable in the kubeconfig with `--exec-env`, as above, not in your shell. Apps opened from
  Finder don't see variables you export in a terminal.
- Kubar looks for credential plugins on PATH and in these places:
  - `/opt/homebrew/bin` and `/usr/local/bin`
  - `share/google-cloud-sdk/bin` under either of them
  - `~/google-cloud-sdk/bin` and `~/.local/bin`
  - `/opt/zerobrew/bin`

  If yours is elsewhere, give its full path to `--exec-command`.
- Check it in a terminal with `kubectl --context my-cluster-sa auth whoami`. It should name the
  service account (this needs kubectl 1.27 or later and a cluster on 1.28 or later).
- **Unauthorized** after it worked: `gke-gcloud-auth-plugin` keeps one cached token for all contexts,
  and a call with your own account replaces it. Delete `~/.kube/gke_gcloud_auth_plugin_cache` and
  refresh.
- **Timed out**: Kubar waits 5 seconds for most kubectl calls, including the connection check. A slow
  token refresh or VPN can hit that; refresh again.

Other clouds work the same way, with the role in the user entry. On EKS, for example, use
`--exec-command=aws`, with `eks`, `get-token`, `--cluster-name`, `<name>`, `--role-arn` and `<role ARN>`
each passed as its own `--exec-arg`.

Kubar's restart and delete buttons act with the service account's permissions, and audit logs name
the service account. Use the least powerful service account that does the job. When you no longer
need it, run `kubectl config delete-context my-cluster-sa` and `kubectl config delete-user my-sa`.

This repository only hosts the builds; the source is not public.
