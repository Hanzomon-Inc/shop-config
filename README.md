# shop-config

What should run in each environment of the shop. Argo CD reads this repository. The page itself is in [shop](https://github.com/Hanzomon-Inc/shop). Both belong to our video series about GitHub Actions, Argo CD and Kargo on [our YouTube channel](https://www.youtube.com/@hanzomonlearning).

| Folder | What is in it |
|---|---|
| `base` | The Deployment and the Service, the same everywhere |
| `overlays` | What is different in `dev`, `staging` and `production` |
| `argocd` | One Argo CD Application for each environment |
| `kargo` | The path of a new image: dev, then staging, then production. Each promotion checks the page |
| `kargo-analysis` | The same check in a second way, as a Kargo verification. Needs Argo Rollouts |

Each environment has its own namespace: `shop-dev`, `shop-staging`, `shop-production`.

## Use it with your own account

1. Make your own copy, then replace `hanzomon-inc` in all files with your GitHub account, in lowercase.
2. Put a tag that exists in your registry into the three overlays.

Look at the result without a cluster:

```bash
kubectl kustomize overlays/dev
```

## Argo CD

```bash
kubectl apply -f argocd/
```

`dev` syncs by itself. `staging` and `production` wait for a person or for Kargo.
Argo CD does not delete objects by itself here (`prune` is off).

## Kargo

Create the project first. Kargo then creates the namespace `kargo-shop`.

```bash
kubectl apply -f kargo/project.yaml
kubectl wait --for=condition=Ready project.kargo.akuity.io/kargo-shop
kubectl apply -f kargo/
```

After Argo CD has synced, Kargo waits until the new Pods are ready. Then it requests the page and
looks for the heading "My shop". Without it the promotion fails, and the version cannot move on.

Kargo needs a GitHub token that can write to this repository only (Contents: read and write).
The command asks for the token, so it is not saved in your shell history.
Never put the token in a file here.

```bash
kargo create repo-credentials --project kargo-shop shop-config --git \
  --repo-url https://github.com/hanzomon-inc/shop-config.git --username hanzomon-inc
```

Made by [NAOS Technologies](https://naos.tech) and [Hanzomon](https://hanzomon.ai).
