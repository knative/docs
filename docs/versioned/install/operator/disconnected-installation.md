---
audience: administrator
components:
  - serving
function: how-to
---

# Install Serving with the Operator in a disconnected cluster

This procedure installs Knative Operator 1.24.2, Serving 1.24.0, and Kourier
using an internal registry. It replaces the ordinary Operator and Serving
installation steps in [Install by using the Knative Operator](knative-with-operators.md).

You need a supported Kubernetes cluster with the
[Operator installation prerequisites](knative-with-operators.md), access to an
internal registry, and trust for its TLS certificate. Prepare the manifests and
images on a machine that can reach GitHub and the public registries, using
[yq v4](https://github.com/mikefarah/yq) and
[Skopeo](https://github.com/podman-container-tools/skopeo).

For a different release or ingress, inventory the corresponding bundled
manifests again and update the mirror mapping and custom resource. This example
does not install Eventing or other optional components. Also inventory images
for any additional components and applications that you plan to run.

## Find the source images

Download the Operator manifest from its release and the component manifests from
the same Operator tag. This identifies the images that this Operator actually
installs. A standalone ingress release can use a different digest from the
version bundled with the Operator.

```bash
OPERATOR_TAG=knative-v1.24.2
SERVING_VERSION=1.24.0
SERVING_MINOR=1.24
BUNDLE="https://raw.githubusercontent.com/knative/operator/${OPERATOR_TAG}/cmd/operator/kodata"

curl -fLo operator.yaml "https://github.com/knative/operator/releases/download/${OPERATOR_TAG}/operator.yaml"
curl -fLo serving-core.yaml "${BUNDLE}/knative-serving/${SERVING_VERSION}/2-serving-core.yaml"
curl -fLo serving-hpa.yaml "${BUNDLE}/knative-serving/${SERVING_VERSION}/3-serving-hpa.yaml"
curl -fLo serving-jobs.yaml "${BUNDLE}/knative-serving/${SERVING_VERSION}/4-serving-post-install-jobs.yaml"
curl -fLo kourier.yaml "${BUNDLE}/ingress/${SERVING_MINOR}/kourier/kourier.yaml"
```

Save the workload/container keys and upstream image references in
`source-images.tsv`. The queue proxy also appears in `config-deployment`, which
controls the sidecar injected into Serving Revisions. Use `queue-proxy` as its
inventory key.

```bash
(
  set -e
  yq --no-doc -r '
    select(.kind == "Deployment" or .kind == "Job") |
    (.metadata.generateName // .metadata.name) as $workload |
    .spec.template.spec.containers[] |
    [($workload + "/" + .name), .image] | @tsv
  ' operator.yaml serving-core.yaml serving-hpa.yaml serving-jobs.yaml kourier.yaml

  yq eval-all --no-doc -r '
    select(.kind == "ConfigMap" and .metadata.name == "config-deployment") |
    ["queue-proxy", .data."queue-sidecar-image"] | @tsv
  ' serving-core.yaml
) > source-images.tsv
```

## Transfer the images

Copy all twelve source images to separate OCI archives in the `images`
directory. The mapping below names each archive for its mirror repository.
`--all` includes every platform in a multi-architecture image.

```bash
(
  set -e
  mkdir -p images
  while read -r key mirror_name; do
    source=$(awk -F '\t' -v key="$key" '$1 == key {print $2}' source-images.tsv)
    if [ -z "$source" ]; then
      printf 'Missing source image for %s\n' "$key" >&2
      exit 1
    fi
    skopeo copy --all "docker://${source}" "oci-archive:images/${mirror_name}.tar"
  done <<'IMAGES'
knative-operator/knative-operator operator
operator-webhook/operator-webhook operator-webhook
activator/activator serving-activator
autoscaler/autoscaler serving-autoscaler
controller/controller serving-controller
webhook/webhook serving-webhook
autoscaler-hpa/autoscaler-hpa serving-autoscaler-hpa
storage-version-migration-serving-/migrate serving-migrate
cleanup-serving-/cleanup serving-cleanup
net-kourier-controller/controller kourier-controller
3scale-kourier-gateway/kourier-gateway kourier-gateway
queue-proxy serving-queue
IMAGES
)
```

Transfer the twelve archives and `operator.yaml` to a directory containing no
other `.tar` files in the disconnected environment. Run the following commands
from that directory. Replace `registry.example.com/knative` with your internal
registry and repository prefix throughout this guide. Authenticate to the
internal registry using `skopeo login` if needed.

Copy each archive into its corresponding repository. The example uses the local
tag `operator-v1.24.2` for all mirror entries, including the bundled components.

```bash
(
  set -e
  for archive in ./*.tar; do
    mirror_name=${archive##*/}
    mirror_name=${mirror_name%.tar}
    skopeo copy --all "oci-archive:${archive}" \
      "docker://registry.example.com/knative/${mirror_name}:operator-v1.24.2"
  done
)
```

## Configure the Operator and Serving

In `operator.yaml`, set the two Deployment images to
`registry.example.com/knative/operator:operator-v1.24.2` and
`registry.example.com/knative/operator-webhook:operator-v1.24.2`, respectively.
If the registry requires credentials, create the `knative-operator` namespace
and a registry Secret in it before installing. Reference that Secret in each
Deployment's `spec.template.spec.imagePullSecrets`. Apply the edited local
manifest and wait for both Deployments:

```bash
kubectl apply -f operator.yaml
kubectl -n knative-operator rollout status deployment/knative-operator
kubectl -n knative-operator rollout status deployment/operator-webhook
```

Create the `knative-serving` namespace and, if needed, a registry Secret named
`mirror-credentials` in that namespace. Create a `KnativeServing` resource with
the following settings. Omit `imagePullSecrets` if nodes can already pull from
the mirror. Keep both queue proxy settings so that the caching resource and
injected sidecar use the same image.

```yaml
apiVersion: operator.knative.dev/v1beta1
kind: KnativeServing
metadata:
  name: knative-serving
  namespace: knative-serving
spec:
  version: "1.24.0"
  ingress:
    kourier:
      enabled: true
  config:
    network:
      ingress-class: kourier.ingress.networking.knative.dev
    deployment:
      queue-sidecar-image: registry.example.com/knative/serving-queue:operator-v1.24.2
  registry:
    imagePullSecrets:
      - name: mirror-credentials
    override:
      activator/activator: registry.example.com/knative/serving-activator:operator-v1.24.2
      autoscaler/autoscaler: registry.example.com/knative/serving-autoscaler:operator-v1.24.2
      controller/controller: registry.example.com/knative/serving-controller:operator-v1.24.2
      webhook/webhook: registry.example.com/knative/serving-webhook:operator-v1.24.2
      autoscaler-hpa/autoscaler-hpa: registry.example.com/knative/serving-autoscaler-hpa:operator-v1.24.2
      storage-version-migration-serving-/migrate: registry.example.com/knative/serving-migrate:operator-v1.24.2
      cleanup-serving-/cleanup: registry.example.com/knative/serving-cleanup:operator-v1.24.2
      net-kourier-controller/controller: registry.example.com/knative/kourier-controller:operator-v1.24.2
      3scale-kourier-gateway/kourier-gateway: registry.example.com/knative/kourier-gateway:operator-v1.24.2
      queue-proxy: registry.example.com/knative/serving-queue:operator-v1.24.2
```

Save the resource as `knative-serving.yaml`. Apply it and check the Serving
status and image references in the system namespace:

```bash
kubectl apply -f knative-serving.yaml
kubectl -n knative-serving wait knativeserving/knative-serving --for=condition=Ready --timeout=300s
kubectl -n knative-serving get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
kubectl -n knative-serving get configmap config-deployment -o jsonpath='{.data.queue-sidecar-image}{"\n"}'
kubectl -n knative-serving get image queue-proxy -o jsonpath='{.spec.image}{"\n"}'
```

All workload image references must use your mirror. The ConfigMap and caching
Image must both reference the mirrored `serving-queue` image.

The CR's registry Secret applies to the managed Knative resources. For a
Revision in an application namespace, configure pull credentials on the Service
or its ServiceAccount. See [Deploying images from a private container
registry](../../serving/deploying-from-private-registry.md).

## Configure application access

The Operator, Serving, and Kourier are now installed. Do not repeat the ordinary
Operator or Serving installation steps.

Get the external address of Kourier's gateway:

```bash
kubectl -n knative-serving get service kourier
```

Use its external IP address or hostname for the DNS records or HTTP requests
described in [Configure DNS](knative-with-operators.md#configure-dns).
If the external address is pending, arrange gateway access for your Kubernetes
environment before continuing.

Choose **Real DNS** or **No DNS**. Add the domain suffix to
`spec.config.domain` in your saved `knative-serving.yaml`, keeping the existing
registry overrides and queue proxy settings. For example, use your own domain
for Real DNS, or `example.com` for the No DNS Host-header test. The following
fragment shows the domain setting to merge into the existing file; it is not a
replacement resource:

```yaml
spec:
  # Keep the existing version, ingress, registry, and other config settings.
  config:
    domain:
      example.com: ""
```

Apply the updated file:

```bash
kubectl apply -f knative-serving.yaml
```

Follow the linked guide's DNS-record or Host-header instructions. For the
**No DNS** option, skip its direct `config-domain` patch: the Operator manages
that ConfigMap through the custom resource.

The **Magic DNS** option downloads another manifest and runs a `default-domain`
Job whose image is not in this inventory. If you choose that option, transfer
its manifest and mirror its image separately before applying it. The cluster
also needs DNS resolution for `sslip.io` names.
