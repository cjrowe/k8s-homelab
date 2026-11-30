# Kubernetes cheat sheet

Add to this weekly. Only keep commands and flags that were worth looking up.

## How to use this

Add only what you had to look up; bookmark the kubernetes.io page you used.

## Shell setup

Locally, `mise activate` loads the `k` alias and kubectl completion from [`mise.toml`](mise.toml) when you enter this repo. On the exam node, set it yourself:

```bash
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
export do='--dry-run=client -o yaml'
```

## Imperative commands

Generate YAML with `$do` (`--dry-run=client -o yaml`), inspect it, then apply:

```bash
k run nginx --image=nginx $do > pod.yaml
k create deploy nginx --image=nginx $do > deploy.yaml
k scale deploy nginx --replicas=3
k expose deploy nginx --port=80 --target-port=80
k create cm my-cm --from-literal=key=value $do > cm.yaml
k create secret generic my-secret --from-literal=key=value $do > secret.yaml
k set image deploy/nginx nginx=nginx:1.27
k rollout status deploy/nginx
k rollout undo deploy/nginx
```

Then `k apply -f <file>`.

## Inspect & debug

```bash
k get pods -o wide
k describe pod <pod>
k logs <pod> -p
k get events --sort-by='.metadata.creationTimestamp'
k exec -it <pod> -- /bin/sh
k explain pod --recursive
```

## Contexts

```bash
k config get-contexts
k config use-context <context>
k config set-context --current --namespace=<namespace>
```

## kind

```bash
kind create cluster --name study
kind delete cluster --name study
kind create cluster --name multi --config kind-multi-node.yaml
```

Example multi-node config (`kind-multi-node.yaml`):

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

## Bookmarks

- [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [CKA exam page](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)

## Week log

## Week 1 (w/c 30 Nov 2026)

-
