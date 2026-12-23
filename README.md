# TargetSet Git examples

A Kargo `TargetSet` reads a source and creates one `Target` for each item it
finds. A `Target` is a place you promote to, such as a cluster.

TargetSets require Kargo Enterprise.

## Why use a TargetSet?

Without one, you need a Stage for each cluster, or another way to track them all. A
TargetSet keeps the list for you: add a cluster to the source and its Target appears,
remove it and the Target is deleted. One Stage can then promote to many Targets by
label.

## Generators

The generator tells a TargetSet where to find your clusters. Choose the one that
matches where your list already lives. Each TargetSet uses one.

| Generator | Use it when |
| --- | --- |
| `list` | You have a few Targets that rarely change |
| `git` | You want changes reviewed in pull requests, or need your own labels |
| `argoCDCluster` | Your clusters are registered in Argo CD |
| `argoCDApps` | You promote to Argo CD Applications, not whole clusters |
| `eks`, `gke`, `aks` | Your clusters are created and removed often in a cloud account |
| `vcluster` | You use vCluster Platform |

These examples use `git` because it works with any kind of cluster and keeps a history
of every change.

## What's in this repo

| Folder | One Target per | Example Target |
| --- | --- | --- |
| [`config-per-cluster`](config-per-cluster) | `config.yaml` file | `prd-aws-na-us-virginia-001` |
| [`env-and-cluster`](env-and-cluster) | Cluster folder | `prd-gcp-na-us-iowa-001` |
| [`flat-inventory`](flat-inventory) | File in the folder | `store-us-chicago-001` |

Each example creates 100 Targets.

The [`kargo`](kargo) folder holds one TargetSet per example. Each example has its own
Kargo Project, so their Targets stay separate. The Project, the TargetSet and the
folder all share the same name.

## Names

Clusters are named `<env>-<cloud>-<geo>-<country>-<city>-<id>`. For example,
`prd-aws-na-us-virginia-001` is the first production cluster on AWS in Virginia.
Environments are `tst`, `stg` and `prd`.

Stores are named `store-<country>-<city>-<id>`.

## Try it

Use the Kargo UI, the `kargo` CLI or GitOps with Argo CD. You need permission to
create Projects and TargetSets.

### Kargo UI

1. Create a Project named `config-per-cluster`.
2. In the Project, open **Project settings → TargetSets → Add TargetSet**.
3. Paste the contents of `kargo/config-per-cluster.yaml` and select **Create**.
4. Check that the TargetSet shows **Ready** with 100 Targets.

The UI can create and view a TargetSet, but not edit or delete it. Use the CLI
or GitOps for that.

### Kargo CLI

Log in, create the Projects, then create the TargetSet you want:

```shell
kargo login https://<your-kargo-url> --sso
kargo apply -f kargo/projects.yaml
kargo apply -f kargo/config-per-cluster.yaml
```

If the TargetSet fails because its namespace is not found, wait a few seconds and
apply it again. Check the result in the UI under **Project settings → TargetSets**.

To change a TargetSet, edit the file and run `kargo apply` again. To delete it and all
of its Targets:

```shell
kargo delete -f kargo/config-per-cluster.yaml
```

### GitOps with Argo CD

On the Akuity Platform, add your Kargo instance to Argo CD under **Clusters →
+ Integration**. Then create this Application, using the cluster name you chose:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: targetsets-demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/34fathombelow/targetsets_demo.git
    targetRevision: main
    path: kargo
  destination:
    name: <cluster-name>
```

Sync it to create all three Projects and TargetSets. If a TargetSet fails because its
namespace is not found, sync again. To change or delete a TargetSet, change it in Git
and sync, with **Prune** selected for deletes.

See [GitOps for Kargo Resources](https://docs.akuity.io/kargo/managing-instances/managing-kargo-resources-with-argocd)
for the full setup.

### Forks

If you fork this repo, change `repoURL` in the TargetSets. A private repo also
needs [credentials](#private-repositories).

## Examples

### config-per-cluster

```
config-per-cluster/
  prd-aws-apac-au-sydney-001/config.yaml
  prd-aws-apac-au-sydney-002/config.yaml
  ...
  tst-aws-na-us-virginia-002/config.yaml
```

Each `config.yaml` describes one cluster, and its keys are available in the
TargetSet as `resource.<key>`. To add a cluster, add a folder with a `config.yaml`.

**Use it when** you want each cluster's details written down. This is a good
default.

### env-and-cluster

```
env-and-cluster/
  _template/example/
  prd/gcp-na-us-iowa-001/
  ...
  stg/gcp-na-us-iowa-001/
  ...
  tst/gcp-na-us-iowa-001/
  ...
```

The environment and cluster names come from the folder path. The files inside are
not read. `_template` is excluded, so it does not create a Target.

The Target name is the environment plus the cluster folder, such as
`prd-gcp-na-us-iowa-001`. The environment is needed because `gcp-na-us-iowa-001`
exists in all three, and names must be unique.

**Use it when** your repo is already organized by environment and cluster.

### flat-inventory

```
flat-inventory/
  store-au-sydney-001.yaml
  store-au-sydney-002.yaml
  ...
  store-us-seattle-010.yaml
```

Each file is one store. Store 001 in each city is in the `canary` ring and the rest
are in `stable`. The `ring` label lets one Stage promote to `canary` stores first
and another promote to `stable` stores later.

**Use it when** you have many similar locations, or a script generates the files.

## Good to know

- Values in files read by a TargetSet must be strings. Write `replicas: "3"`, not
  `replicas: 3`.
- Kargo checks Git every 5 minutes, so changes are not instant.
- Removing a file or folder deletes its Target.
- If a path matches nothing, **all** of that TargetSet's Targets are deleted. Be
  careful when renaming folders.

## Private repositories

Create credentials in each Project you use:

```shell
kargo create repo-credentials git-credentials \
  --project=config-per-cluster \
  --git --repo-url=https://github.com/<org>/<repo>.git \
  --username=<username> --password=<personal access token>
```

Then reference it in the TargetSet:

```yaml
spec:
  generator:
    git:
      secretRef:
        name: git-credentials
```

Use an HTTPS `repoURL`. SSH keys are not supported.
