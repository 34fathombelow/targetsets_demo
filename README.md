# TargetSet Git examples

A Kargo `TargetSet` reads a source and creates one `Target` for each item it
finds. A `Target` is a place you promote to, such as a cluster.

These examples use Git as the source. TargetSets require Kargo Enterprise.

| Folder | One Target per | Example Target |
| --- | --- | --- |
| [`config-per-cluster`](config-per-cluster) | `config.yaml` file | `prd-aws-na-us-virginia-001` |
| [`env-and-cluster`](env-and-cluster) | Cluster folder | `prd-gcp-na-us-iowa-001` |
| [`flat-inventory`](flat-inventory) | File in the folder | `store-us-chicago-001` |

Each example creates 100 Targets.

The [`kargo`](kargo) folder holds the Project and one TargetSet per example, each
named after its folder.

## Names

Clusters are named `<env>-<cloud>-<geo>-<country>-<city>-<id>`. For example,
`prd-aws-na-us-virginia-001` is the first production cluster on AWS in Virginia.
Environments are `tst`, `stg` and `prd`.

Stores are named `store-<country>-<city>-<id>`.

## Try it

Create the Project, then the TargetSet you want:

```shell
kubectl apply -f kargo/project.yaml
kubectl apply -f kargo/config-per-cluster.yaml
```

Check that it is ready:

```shell
kubectl get targetsets.ee.kargo.akuity.io -n targetsets-demo
```

Targets are not Kubernetes resources, so `kubectl get targets` does not work.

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

Create a Secret with this label in the Project's namespace:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: git-credentials
  namespace: targetsets-demo
  labels:
    kargo.akuity.io/cred-type: git
stringData:
  username: <username>
  password: <personal access token>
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
