# actions
Reusable github actions (mainly for CI/CD)

## Workflows

| Workflow | Use |
|---|---|
| `build-ghcr.yaml` / `build-ghcr-cached.yaml` | Build and push an image to GHCR |
| `deploy.yaml` | Bump an image in a **kustomize** app of raf555/argocd (`kustomize edit set image`) |
| `deploy-chart.yaml` | Bump one or more images in a **Helm** app of raf555/argocd (`.images.<name>.tag` in `apps/<app>/values.yaml`, or the env override with `env: staging`), verify the chart renders, push. List several images in `image_name`, separated by spaces, to set them to the same tag in one commit |

See `examples/` for callers.
