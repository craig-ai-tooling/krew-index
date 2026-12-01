# krew-index

A [krew](https://krew.sigs.k8s.io/) plugin index for the craig-ai-tooling kubectl plugins.

| Plugin | Source |
|---|---|
| `palette` | [craig-ai-tooling/kubectl-palette](https://github.com/craig-ai-tooling/kubectl-palette) |

## Use it

```
kubectl krew index add craig https://github.com/craig-ai-tooling/krew-index
kubectl krew install craig/palette
```

Later releases arrive with:

```
kubectl krew upgrade
```

## How it is updated

Each `v*` release of a plugin regenerates its manifest and pushes it to `plugins/` with a
deploy key. Nobody edits the manifests by hand. Pre-release tags (with a `-`) are not
published here.
