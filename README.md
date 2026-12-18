# EKS Fargate Profile

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonaws&logoColor=white)
![Fargate](https://img.shields.io/badge/AWS-Fargate-FF9900?logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/kubernetes-v1.37-326CE5?logo=kubernetes&logoColor=white)
![Region](https://img.shields.io/badge/region-eu--central--2%20(Z%C3%BCrich)-informational)

Send selected pods in an existing EKS cluster to AWS Fargate, while everything else keeps running on EC2. Pods in the `dev` namespace with the label `profile=fargate` each get their own isolated compute with no node group to manage; `kube-system` and `default` stay on the EC2 node group.

Everything was configured through the AWS Management Console and `kubectl`, without IaC, so each setting and its tradeoff had to be understood rather than inherited from a module.

> Looking for the node-group version? See [eks-cluster-node-group](https://gitlab.com/cloudbuildops/eks-cluster-node-group).

**What you get:** an IAM pod execution role (`eks-fargate-role`), a Fargate profile (`dev-profile`) with a namespace and label selector, and an nginx Deployment that lands on its own Fargate node.

**Verified state:** profile `Active` with 0 health issues; after applying the manifest, the `fargate-ip-…` node was `Ready` about 67 seconds later and the nginx pod reached `1/1 Running` shortly after that.

---

## Architecture

<img src="screenshots/00-architecture.png" alt="Architecture: EKS control plane with the dev-profile Fargate profile, EC2 node group in public subnets, Fargate node in a private subnet" width="800">

Editable source: [`screenshots/00-architecture.svg`](screenshots/00-architecture.svg)

## Tech stack

| Layer | Technology | Notes |
|---|---|---|
| Orchestration | Amazon EKS | cluster `eks-cluster-test`, nodes `v1.37.1` |
| Serverless compute | AWS Fargate | profile `dev-profile`, one pod per node |
| Existing compute | EC2 managed node group | 2 nodes, from the node-group project |
| Identity | IAM role `eks-fargate-role` | pod execution role |
| Network | VPC with private subnets | pods take their IPs from the subnet range |
| Tooling | AWS Management Console, `kubectl` | no IaC |
| Region | `eu-central-2` (Zürich) | |

---

## Build walkthrough

### Prerequisites

- A running EKS cluster whose VPC has private subnets with NAT gateway access (here: `eks-cluster-test` from [eks-cluster-node-group](https://gitlab.com/cloudbuildops/eks-cluster-node-group))
- `kubectl` configured for that cluster
- Permission to create IAM roles and EKS Fargate profiles

### 1. Create the IAM role for Fargate

1. Go to **IAM → Roles → Create role**.
2. Trusted entity type: **AWS service**, use case **EKS - Fargate pod**. This sets the trust policy to `eks-fargate-pods.amazonaws.com` and attaches the AWS-managed `AmazonEKSFargatePodExecutionRolePolicy`.
3. Role name: `eks-fargate-role`.

### 2. Create the Fargate profile

1. Go to **EKS** → cluster `eks-cluster-test` → **Compute** tab → **Fargate profiles**.
2. Profile configuration:
   - Name: `dev-profile`
   - Pod execution role: `eks-fargate-role`
   - Subnets: the cluster's private subnets (Fargate requires private subnets; pods get their IPs from the subnet range)
3. Pod selectors:
   - Namespace: `dev`
   - Match labels: `profile=fargate`

Pod selectors cannot be changed after creation — a wrong label means deleting and recreating the profile.

The wizard asks for the selectors in step 2, "Configure pod selection":

<img src="screenshots/01-fargate-profile-wizard.png" alt="Add Fargate profile wizard, step 2 Configure pod selection: namespace dev, match label profile=fargate" width="800">

The finished profile shows status `Active` with the subnets and role ARNs on the Details tab:

<img src="screenshots/02-fargate-profile-details.png" alt="dev-profile details: Active, two subnets, pod execution role eks-fargate-role" width="800">
<img src="screenshots/03-fargate-profile-pod-selectors.png" alt="dev-profile Pod selectors tab: namespace dev, match label profile=fargate" width="800">

### 3. Deploy a pod through Fargate

Before the profile is used, the cluster has only the two EC2 nodes (nodes are cluster-scoped, so `get node -n kube-system` still lists all of them):

<img src="screenshots/04-kubectl-nodes-before.png" alt="kubectl get pod and kubectl get node -n kube-system: nginx pod Running in default, two EC2 nodes, no Fargate node" width="800">

Two settings in `nginx-config.yaml` make the pod match the profile:

    metadata:
      name: nginx
      namespace: dev          # matches the profile's namespace selector
    spec:
      template:
        metadata:
          labels:
            app: nginx
            profile: fargate  # matches the profile's match label

Commands (indentation shown above and below is only for safe copying — remove the leading four spaces when you paste into the README):

    kubectl create ns dev          # without it the profile has nothing to match
    kubectl apply -f nginx-config.yaml
    kubectl get pods -n dev        # nginx pod: 1/1 Running
    kubectl get nodes              # a fargate-ip-… node is Ready next to the two EC2 nodes

(`kubectl create ns` fails if the namespace exists; reruns are safe with `apply`.)

Notes:

- The Service in the manifest has no `namespace` field, so it is created in the current context's namespace (`default` here). It selects pods only in its own namespace, so the pod in `dev` is **not** behind that load balancer — the apply output shows `service/nginx unchanged` because the node-group project already created an identical Service. Adding `namespace: dev` to the Service would expose the pod properly (roadmap item).
- Nodes are cluster-scoped; `kubectl get node -n dev` ignores `-n` and is equivalent to `kubectl get nodes`.
- The Fargate node and the EC2 nodes can report different EKS build suffixes (here `v1.37.1-eks-577a51e` vs. `v1.37.1-eks-8418f54`); both are Kubernetes `v1.37.1`.

Result:

<img src="screenshots/05-kubectl-fargate-pod-node.png" alt="kubectl create ns dev, apply, get pods -n dev, get node -n dev: a fargate-ip node is Ready next to the two EC2 nodes" width="800">

### 4. Clean up

Delete in this order, inside the cluster first and the IAM role last:

1. The nginx Deployment and the `dev` namespace (`kubectl delete ns dev`)
2. The Fargate profile (EKS cluster → **Compute** → delete `dev-profile`)
3. The node group last, so the Fargate pod keeps working until it is gone — Fargate pods depend on `kube-system` components (`aws-node`, `kube-proxy`, CoreDNS) that run on the EC2 nodes
4. The IAM role `eks-fargate-role`, if nothing else uses it

Note: the shared cluster and VPC belong to the node-group project; deleting them removes the compute this profile runs beside.

---

## Fargate compared with the node group

| | Fargate (this project) | Managed node group |
|---|---|---|
| Compute unit | one pod per node, each in its own VM | many pods share an EC2 node |
| Placement rule | profile selectors: namespace and labels | scheduler picks any fitting node |
| Node management | none for these pods | node group, instance type, scaling |
| Scaling | per pod, no Cluster Autoscaler needed | Cluster Autoscaler or fixed size |
| Subnets | private only | public or private |
| DaemonSets | not supported (use sidecars) | supported |
| Persistent storage | no EBS volumes; EFS static provisioning only | EBS supported |

## Security practices

- **Dedicated pod execution role.** `eks-fargate-role` is created from the *EKS - Fargate pod* use case and used for nothing else.
- **Isolation per pod.** Each Fargate pod runs in its own VM with its own kernel, CPU, memory and network interface.
- **Narrow blast radius.** Only pods in `dev` with `profile=fargate` go to Fargate; system pods and `default` stay on EC2.
- **No instance metadata for pods.** The EC2 metadata service is not available to Fargate pods; pods needing AWS credentials use IAM roles for service accounts.

## Design decisions

- **Selectors on namespace and label, not the whole cluster.** `kube-system` stays on EC2 because its DaemonSets need real nodes. Tradeoff: selectors are immutable.
- **Existing cluster instead of a new one.** Proves EC2 and Fargate compute can run side by side. Tradeoff: shared VPC and cleanup order.
- **Private subnets.** Required by Fargate; image pulls and AWS API calls go out through the NAT gateways.
- **Fargate for stateless, node group for stateful.** Follows the platform limits: no EBS, no DaemonSets on Fargate.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `service/nginx unchanged` after `kubectl apply` | The Service has no namespace, so it targets `default`, where the node-group project already created an identical one | Expected here; only the Deployment is created, in `dev` |
| `kubectl get node -n dev` prints all nodes | Nodes are cluster-scoped, `-n` is ignored | Use `kubectl get nodes` |
| Matching pod stays `Pending` | Per the AWS docs, a pod that matches a Fargate profile that is not yet `Active` (for example during creation or deletion) is not scheduled onto Fargate | Wait for the profile to be `Active`, then delete the pending pod so it is rescheduled |

## Roadmap

- Rebuild the role and profile in Terraform
- CI pipeline that validates and applies the manifest
- Expose the Fargate pod with a Service in `dev`
- Test Amazon EFS static provisioning as storage for Fargate pods
- Add logging and metrics for Fargate pods

The Fargate limits above follow the [Amazon EKS documentation on Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html), checked on 2026-11-15; they may change.

---

## Author

**N.Dorjee**
*CloudBuildOps — DevOps portfolio project*

[![GitHub](https://img.shields.io/badge/GitHub-dor--jee-181717?logo=github&logoColor=white)](https://github.com/dor-jee)
[![GitLab](https://img.shields.io/badge/GitLab-CloudBuildOps-FC6D26?logo=gitlab&logoColor=white)](https://gitlab.com/cloudbuildops/)
[![Website](https://img.shields.io/badge/Website-dorjee.dev-0A66C2?logo=googlechrome&logoColor=white)](https://dorjee.dev)