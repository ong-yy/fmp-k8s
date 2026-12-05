# Kubernetes deployment

Monitoring and recovery verification are documented in
[`observability/README.md`](observability/README.md).

The manifests use a conventional Kustomize layout:

```text
fmp-k8s/
├── base/                  # Environment-independent workloads and services
└── overlays/
    ├── local/             # Local image and ClusterIP service
    └── digitalocean/      # DO Gateway API and registry images
```

## Local deployment

Build both application images from the application directory:

```sh
docker build -t feedme-backend:latest sre-take-home-assignment/backend
docker build -t feedme-frontend:latest sre-take-home-assignment/frontend
```

For a local cluster, load the image into the cluster if required (for example,
`kind load docker-image feedme-backend:latest`). Then render and apply the
manifests:

```sh
kubectl kustomize fmp-k8s/overlays/local
kubectl apply -k fmp-k8s/overlays/local
kubectl -n feedme rollout status statefulset/mongodb
kubectl -n feedme rollout status deployment/backend
kubectl -n feedme rollout status deployment/frontend
```

Both services are intentionally exposed as `ClusterIP` locally. For local
frontend testing, forward both services (the static frontend expects `/api`
on the same public origin, so a local reverse proxy is needed for full UI
functionality):

```sh
kubectl -n feedme port-forward service/backend 3000:3000
kubectl -n feedme port-forward service/frontend 8080:80
```

## DigitalOcean Kubernetes deployment

Prerequisites: `doctl`, `kubectl`, Docker, an existing DOKS cluster, and a
DigitalOcean Container Registry. Authenticate Docker and connect kubectl:

```sh
doctl registry login
doctl kubernetes cluster kubeconfig save <cluster-name>
```

Set the registry name and an immutable image tag, then build and push the
application images:

```sh
REGISTRY_NAME=<your-registry>
IMAGE_TAG=$(git -C sre-take-home-assignment rev-parse --short HEAD)
for APP in backend frontend; do
  docker build -t registry.digitalocean.com/$REGISTRY_NAME/feedme-$APP:$IMAGE_TAG \
    sre-take-home-assignment/$APP
  docker push registry.digitalocean.com/$REGISTRY_NAME/feedme-$APP:$IMAGE_TAG
done
```

Update `newName` and `newTag` in
`overlays/digitalocean/kustomization.yaml`, attach registry credentials to the
cluster if the registry is private, and deploy:

```sh
kubectl apply -f fmp-k8s/base/namespace.yaml
doctl registry kubernetes-manifest "$REGISTRY_NAME" --namespace feedme | kubectl apply -f -
kubectl patch serviceaccount default -n feedme \
  -p '{"imagePullSecrets":[{"name":"registry-'"$REGISTRY_NAME"'"}]}'
kubectl apply -k fmp-k8s/overlays/digitalocean
kubectl -n feedme rollout status statefulset/mongodb --timeout=5m
kubectl -n feedme rollout status deployment/backend --timeout=5m
kubectl -n feedme rollout status deployment/frontend --timeout=5m
kubectl -n feedme get gateway public
kubectl -n feedme wait certificate/fmp-test-tls --for=condition=Ready \
  --timeout=10m
```

The DigitalOcean overlay uses the cluster's Cilium Gateway API controller and
its `cilium` `GatewayClass`. The controller provisions the public DigitalOcean
load balancer. cert-manager obtains a Let's Encrypt certificate through the
Gateway HTTP listener and maintains `gateway-tls-secret`; do not create that
Secret manually. Point the DNS A record for `fmp-test.lyfoo.space` at the
Gateway address. Requests to `/api`
are prefix-rewritten and sent to the backend; all other requests go to the
frontend. Verify with:

```sh
curl https://fmp-test.lyfoo.space/
curl https://fmp-test.lyfoo.space/api/orders
```

MongoDB uses ephemeral `emptyDir` storage for this POC. Its data is lost when
the MongoDB Pod is replaced.

The DigitalOcean overlay also scales the backend from one to three replicas
when average memory usage exceeds 60% of its request. Scale-down has a
five-minute stabilization window. This demonstrates recovery and scaling, but
does not correct the backend's intentional per-order memory retention.

For a production service, prefer DigitalOcean Managed MongoDB (or enable
authentication and provide the URI through a Secret), configure TLS and DNS,
and pin both application and MongoDB images to immutable versions.
