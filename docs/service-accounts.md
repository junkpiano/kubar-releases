# Signing in as a role or service account

Kubar has no login of its own: it runs `kubectl` with your kubeconfig. To have it act as an AWS IAM
role, a Google service account or an Azure service principal instead of as you, add a kubeconfig
context whose user signs in as that identity, and pick the context in Kubar. The sections below do
this for EKS, GKE and AKS.

How usual this is depends on the cloud:

- **EKS:** assuming a role is the normal way people reach a cluster, often through IAM Identity
  Center.
- **GKE:** impersonating a service account is done for least privilege or break-glass access.
- **AKS:** signing in as a service principal is rare for people; it is meant for automation.

**If your own account is refused, check the rule first.** Most organisations allow personal accounts
only from a managed device, a certain network or with MFA, through context-aware or conditional
access. The fix is then usually the device or the network (enrolling the Mac, connecting the VPN),
not a service account. Working as a service account can also break your organisation's policy, and
it hides who did what. Use it only when the people who run the cluster agree.

These apply to all three:

- **Variables:** put them in the kubeconfig with `--exec-env`, not in your shell. Apps opened from
  Finder don't see variables you export in a terminal.
- **Credential plugins:** Kubar looks for them on PATH and in these places:
  - `/opt/homebrew/bin` and `/usr/local/bin`
  - `share/google-cloud-sdk/bin` under either of them
  - `~/google-cloud-sdk/bin` and `~/.local/bin`
  - `/opt/zerobrew/bin`

  If yours is elsewhere, give its full path to `--exec-command`.
- **Network:** you must be able to reach the cluster's endpoint (on a VPN, for example).
- **Check:** in a terminal, run `kubectl --context <context> auth whoami`. It should name the identity,
  not you. This needs kubectl 1.27 or later and a cluster on 1.28 or later.
- **Timed out:** Kubar waits 5 seconds for most kubectl calls, including the connection check. A slow
  token refresh or VPN can hit that; refresh again.
- **Permissions:** Kubar's restart and delete buttons act with all of the identity's permissions, and
  audit logs name the identity. Use the least powerful one that does the job, and remove the context
  and user with `kubectl config delete-context` and `delete-user` when you no longer need them.

Sources: [Kubernetes: client-go credential plugins](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#client-go-credential-plugins), [kubectl config set-credentials](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_set-credentials/), [kubectl auth whoami](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_whoami/), [Google Cloud: context-aware access](https://docs.cloud.google.com/chrome-enterprise-premium/docs/overview), [Microsoft Entra Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview).

## EKS: assume an IAM role

Add a profile for the role to `~/.aws/config`:

```ini
[profile my-cluster-role]
role_arn = arn:aws:iam::<account>:role/<role>
source_profile = <your profile>
```

Then let the AWS CLI write the context. `--profile` stores `AWS_PROFILE` in the kubeconfig, so Kubar
gets it too:

```sh
aws eks update-kubeconfig --name <cluster> --region <region> \
  --profile my-cluster-role --alias my-cluster-role --user-alias my-cluster-role
```

- Before that:
  - your own profile must be allowed to assume the role (`sts:AssumeRole`)
  - the role needs an EKS access entry, or an `aws-auth` mapping, for the cluster
  - the role needs `eks:DescribeCluster`, which `update-kubeconfig` calls
- If your own profile uses IAM Identity Center, run `aws sso login --profile <your profile>` when its
  session ends. Kubar then shows the AWS CLI's error until you do.
- Each kubectl call runs `aws eks get-token`. On a slow link this can come close to Kubar's timeout.

Sources: [AWS CLI: use an IAM role](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html), [aws eks update-kubeconfig](https://docs.aws.amazon.com/cli/latest/reference/eks/update-kubeconfig.html), [EKS: connect kubectl](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html), [EKS access entries](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html), [AWS CLI: IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html).

## GKE: impersonate a service account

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
  - have the role `roles/iam.serviceAccountTokenCreator` on the service account, in a project with
    the IAM Service Account Credentials API enabled
  - have the cluster entry from `gcloud container clusters get-credentials`
- **Unauthorized** after it worked: `gke-gcloud-auth-plugin` keeps its token in one cache file, and a
  call with your own account can replace it. Delete `~/.kube/gke_gcloud_auth_plugin_cache` and
  refresh.

Sources: [Google Cloud: service account impersonation](https://docs.cloud.google.com/docs/authentication/use-service-account-impersonation), [roles for service account impersonation](https://docs.cloud.google.com/iam/docs/service-account-permissions), [GKE: kubectl access and gke-gcloud-auth-plugin](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl), [gcloud properties as environment variables](https://docs.cloud.google.com/sdk/docs/properties).

## AKS: sign in as a service principal

Use Microsoft's `kubelogin` with a certificate. Install it with `brew install Azure/kubelogin/kubelogin`;
plain `brew install kubelogin` gets a different tool with the same name.

```sh
kubectl config set-credentials my-sp \
  --exec-api-version=client.authentication.k8s.io/v1beta1 \
  --exec-command=kubelogin \
  --exec-arg=get-token --exec-arg=--login --exec-arg=spn \
  --exec-arg=--server-id --exec-arg=6dae42f8-4368-4678-94ff-3960e28e3630 \
  --exec-arg=--tenant-id --exec-arg=<tenant ID> \
  --exec-arg=--client-id --exec-arg=<application ID> \
  --exec-arg=--client-certificate --exec-arg=<path to .pfx>
kubectl config set-context my-cluster-sp --cluster=<cluster entry> --user=my-sp
```

- Before that:
  - the cluster uses Microsoft Entra ID authentication; the server ID above is the one for
    AKS-managed Entra ID
  - have the cluster entry from `az aks get-credentials`
  - the service principal has a role on the cluster. With Azure RBAC for Kubernetes authorization
    turned on, that is an Azure role such as "Azure Kubernetes Service RBAC Reader" on the cluster or
    a scope above it. Without it, it is a Kubernetes RoleBinding to the service principal's object ID
- Give the full path to the `.pfx` file. `~` is not expanded there.
- A `.pfx` with a password also needs `--client-certificate-password`, which then sits in the
  kubeconfig like a secret would. A certificate without a password, readable only by you, avoids that.
- Prefer a certificate to a client secret. A secret passed with `--exec-arg` or `--exec-env` sits in
  plain text in the kubeconfig. Keep the `.pfx` file readable only by you (`chmod 600`).
- **Unauthorized** after a change on the Azure side: delete `~/.kube/cache/kubelogin`, if it exists, and
  refresh.

Sources: [kubelogin: service principal login](https://azure.github.io/kubelogin/concepts/login-modes/sp.html), [kubelogin: install](https://azure.github.io/kubelogin/install.html), [AKS: kubelogin authentication](https://learn.microsoft.com/en-us/azure/aks/kubelogin-authentication), [AKS: Azure RBAC for Kubernetes](https://learn.microsoft.com/en-us/azure/aks/entra-id-authorization).
