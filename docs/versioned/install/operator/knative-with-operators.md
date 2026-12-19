---
audience: administrator
components:
  - serving
  - eventing
function: how-to
---

# Install by using the Knative Operator

Knative provides the [Kubernetes Operator](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) to install, configure and manage Knative. You can install the Serving component, Eventing component, or both on your cluster.

This topic describes how to install the Knative Operator and the Serving and Eventing components using manifests and other resources. To install the Operator and the components using a CLI, see [Knative Operator CLI](knative-with-operator-cli.md).

This installation requires the following prerequisites:

- The [CLI Tools](../../client/install-kn.md) are installed.
- Sufficient hardware:

  One node requires at least 6 CPUs, 6 GB of memory, and 30 GB of disk storage.

  Multiple nodes require 2 CPUs, 4 GB of memory, and 20 GB of disk storage.

- The existing Kubernetes is running a supported version.

For information on other Knative installs, see the [Installation Roadmap](../README.md#installation-roadmap).

## Install the Knative Operator

Before you install the Knative Serving and Eventing components, first install the Knative Operator from the provided K8S Manifests, or via Helm.

### Install K8S Manifests (Option 1)

!!! warning
    Knative Operator 1.5 is the last version that supports CRDs with both `v1alpha1` and `v1beta1`. If you are upgrading an existing Operator install from v1.2 or earlier to v1.3 or later, run the following command to upgrade the existing custom resources to `v1beta1` before installing the current version:

    ```bash
    kubectl create -f https://github.com/knative/operator/releases/download/knative-v1.5.1/operator-post-install.yaml
    ```

To install the latest stable Operator release, run the command:

```bash
kubectl apply -f {{artifact(org="knative",repo="operator",file="operator.yaml" )}}
```

You can find information about the released versions of the Knative Operator on the [releases page](https://github.com/knative/operator/releases).

### Install via Helm (Option 2)

You can install the Knative Operator with our helm chart:

```
helm repo add knative-operator https://knative.github.io/operator
helm install knative-operator --create-namespace --namespace knative-operator knative-operator/knative-operator
```

To see available values, run:

```
helm show values -n knative-operator knative-operator/knative-operator
```

!!! note
    To deploy Knative components to remote clusters from this Operator,
    enable multi-cluster support through the `knative_operator.multicluster.*`
    Helm values. For prerequisites and configuration details, see
    [Deploy Knative to a remote cluster](multi-cluster-deployment.md).

### Verify your Knative Operator installation

1. Because the Operator is installed in the `knative-operator` namespace, switch your current context namespace to `knative-operator` (or pass `-n knative-operator` to the commands below):

    ```bash
    kubectl config set-context --current --namespace=knative-operator
    ```

1. Check the Operator deployment status by running the command:

    ```bash
    kubectl get deployment knative-operator
    ```

    If the Operator is installed correctly, the deployment shows a `Ready` status:

    ```{.bash .no-copy}
    NAME               READY   UP-TO-DATE   AVAILABLE   AGE
    knative-operator   1/1     1            1           19h
    ```

### Track the log

To track the log of the Operator, run the command:

```bash
kubectl logs -f deploy/knative-operator
```

## Install in a disconnected cluster

Prepare the installation on a machine that can reach the public registries. The
cluster needs access to an internal registry and must trust its TLS certificate.
The example below installs Knative Operator 1.24.2 with Serving 1.24.0 and Kourier.
For a different release or ingress, inventory the corresponding bundled
manifests again. Include any Eventing, optional components, or application images
that you plan to run.

### Find the source images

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

Use [yq v4](https://github.com/mikefarah/yq) to print the workload/container
keys and their exact upstream image references. The queue proxy also appears in
`config-deployment`, which controls the sidecar injected into Serving Revisions.

```bash
yq --no-doc -r '
  select(.kind == "Deployment" or .kind == "Job") |
  (.metadata.generateName // .metadata.name) as $workload |
  .spec.template.spec.containers[] |
  [($workload + "/" + .name), .image] | @tsv
' operator.yaml serving-core.yaml serving-hpa.yaml serving-jobs.yaml kourier.yaml | awk NF

yq eval-all --no-doc -r '
  select(.kind == "ConfigMap" and .metadata.name == "config-deployment") |
  .data."queue-sidecar-image"
' serving-core.yaml
```

| Workload/container key or setting | Repository in the mirror |
| --- | --- |
| `knative-operator/knative-operator` | `operator` |
| `operator-webhook/operator-webhook` | `operator-webhook` |
| `activator/activator` | `serving-activator` |
| `autoscaler/autoscaler` | `serving-autoscaler` |
| `controller/controller` | `serving-controller` |
| `webhook/webhook` | `serving-webhook` |
| `autoscaler-hpa/autoscaler-hpa` | `serving-autoscaler-hpa` |
| `storage-version-migration-serving-/migrate` | `serving-migrate` |
| `cleanup-serving-/cleanup` | `serving-cleanup` |
| `net-kourier-controller/controller` | `kourier-controller` |
| `3scale-kourier-gateway/kourier-gateway` | `kourier-gateway` |
| `config-deployment` → `queue-sidecar-image` | `serving-queue` |

### Transfer the images

Use [Skopeo](https://github.com/podman-container-tools/skopeo) to copy each
source reference to a separate OCI archive named for its mirror repository.
`--all` includes every platform in a multi-architecture image. For example, to
export the Operator image from the downloaded manifest:

```bash
SOURCE=$(yq eval-all --no-doc -r '
  select(.kind == "Deployment" and .metadata.name == "knative-operator") |
  .spec.template.spec.containers[] | select(.name == "knative-operator") | .image
' operator.yaml)
skopeo copy --all "docker://${SOURCE}" oci-archive:operator.tar
```

Transfer the archives and `operator.yaml` to a dedicated directory in the
disconnected environment. Authenticate to the internal registry using `skopeo login` if needed. Copy each
archive into the corresponding repository. The example uses the local tag
`operator-v1.24.2` for all mirror entries, including the bundled components.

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

### Configure the Operator and Serving

In `operator.yaml`, set the two Deployment images to the mirrored `operator`
and `operator-webhook` references from the table. If the registry requires
credentials, create the `knative-operator` namespace and a registry Secret in
it before installing. Reference that Secret in each Deployment's
`spec.template.spec.imagePullSecrets`. Apply the edited local manifest and wait
for both Deployments:

```bash
kubectl apply -f operator.yaml
kubectl -n knative-operator rollout status deployment/knative-operator
kubectl -n knative-operator rollout status deployment/operator-webhook
```

Create the `knative-serving` namespace and, if needed, a registry Secret named
`mirror-credentials` in that namespace. Apply a `KnativeServing` resource with
these settings. Omit `imagePullSecrets` if nodes can already pull from the
mirror. Keep both queue proxy settings so that the caching resource and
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
```

The CR's registry Secret applies to the managed Knative resources. For a
Revision in an application namespace, configure pull credentials on the Service
or its ServiceAccount. See [Deploying images from a private container
registry](../../serving/deploying-from-private-registry.md).

## Install Knative Serving

To install Knative Serving you must create a custom resource (CR), add a networking layer to the CR, and configure DNS.

### Create the Knative Serving custom resource

To create the custom resource for the latest available Knative Serving in the Operator:

1. Copy the following YAML into a file:

    ```yaml
    apiVersion: v1
    kind: Namespace
    metadata:
      name: knative-serving
    ---
    apiVersion: operator.knative.dev/v1beta1
    kind: KnativeServing
    metadata:
      name: knative-serving
      namespace: knative-serving
    ```
    !!! note
        When you don't specify a version by using `spec.version` field, the Operator defaults to the latest available version.

1. Apply the YAML file by running the command:

    ```bash
    kubectl apply -f <filename>.yaml
    ```

    Where `<filename>` is the name of the file you created in the previous step.

### Install the networking layer

Knative Operator can configure the Knative Serving component with different network layer options.
Istio is the default network layer if the ingress is not specified in the
Knative Serving CR. If you choose to use the default Istio network layer, you must install Istio on your cluster.
Because of this, you might find it easier to configure Kourier as your networking layer.

Click on each of the following tabs to see how you can configure
Knative Serving with different ingresses:

=== "Kourier (Choose this if you are not sure)"

    The following steps install Kourier and enable its Knative integration:

    1. To configure Knative Serving to use Kourier, add `spec.ingress.kourier` and
    `spec.config.network` to your Serving CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeServing
        metadata:
          name: knative-serving
          namespace: knative-serving
        spec:
          # ...
          ingress:
            kourier:
              enabled: true
          config:
            network:
              ingress-class: "kourier.ingress.networking.knative.dev"
        ```

    1. Apply the YAML file for your Serving CR by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of your Serving CR file.

    1. Fetch the External IP or CNAME by running the command:

        ```bash
        kubectl --namespace knative-serving get service kourier
        ```

        Save this for configuring DNS later.

=== "Istio (default)"

    The following steps install Istio to enable its Knative integration:

    1. [Install Istio](../installing-istio.md).

    1. If you installed Istio under a namespace other than the default `istio-system`:
        1. Add `spec.config.istio` to your Serving CR YAML file as follows:

            ```yaml
            apiVersion: operator.knative.dev/v1beta1
            kind: KnativeServing
            metadata:
              name: knative-serving
              namespace: knative-serving
            spec:
              # ...
              config:
                istio:
                  local-gateways: |
                    - name: knative-local-gateway
                      namespace: <local-gateway-namespace>
                      service: knative-local-gateway.<istio-namespace>.svc.cluster.local
            ```

            Where:

            - `<local-gateway-namespace>` is the local gateway namespace, which is the same as Knative Serving namespace `knative-serving`.
            - `<istio-namespace>` is the namespace where Istio is installed.

        1. Apply the YAML file for your Serving CR by running the command:

            ```bash
            kubectl apply -f <filename>.yaml
            ```

            Where `<filename>` is the name of your Serving CR file.

    1. Fetch the External IP or CNAME by running the command:

        ```bash
        kubectl get svc istio-ingressgateway -n <istio-namespace>
        ```

        Save this for configuring DNS later.

=== "Contour"

    The following steps install Contour and enable its Knative integration:

    1. Install a properly configured Contour:

        ```bash
        kubectl apply --filename {{artifact(repo="net-contour",org="knative-extensions",file="contour.yaml")}}
        ```

    1. To configure Knative Serving to use Contour, add `spec.ingress.contour`
    and `spec.config.network` to your Serving CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeServing
        metadata:
          name: knative-serving
          namespace: knative-serving
        spec:
          # ...
          ingress:
            contour:
              enabled: true
          config:
            network:
              ingress-class: "contour.ingress.networking.knative.dev"
        ```

    1. Apply the YAML file for your Serving CR by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of your Serving CR file.

    1. Fetch the External IP or CNAME by running the command:

        ```bash
        kubectl --namespace contour-external get service envoy
        ```

        Save this for configuring DNS later.

=== "Gateway API"

    The following steps install Gateway API and enable its Knative integration:

    1. Install a [Gateway API implementation](https://gateway-api.sigs.k8s.io/implementations/)
    in your cluster (for example, [Istio](../installing-istio.md), Contour, or Envoy Gateway).

    1. Install the Gateway API CRDs if they are not already installed on your cluster:

        ```bash
        kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/latest/download/standard-install.yaml
        ```

    1. Create `Gateway` resources in your cluster for Knative to use and configure the gateway
    settings in your Serving CR. For more information, see
    [Configure Gateway API gateways](configuring-serving-cr.md#configure-gateway-api-gateways).

    1. To configure Knative Serving to use Gateway API, add `spec.ingress.gateway-api`
    and `spec.config.network` to your Serving CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeServing
        metadata:
          name: knative-serving
          namespace: knative-serving
        spec:
          # ...
          ingress:
            gateway-api:
              enabled: true
          config:
            network:
              ingress-class: "gateway-api.ingress.networking.knative.dev"
        ```

    1. Apply the YAML file for your Serving CR by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of your Serving CR file.

    1. Fetch the External IP or CNAME by running the command:

        ```bash
        kubectl get gateway --all-namespaces
        ```

        Save this for configuring DNS later.

### Verify the Knative Serving deployment

1. Monitor the Knative deployments:

    ```bash
    kubectl get deployment -n knative-serving
    ```

    If Knative Serving has been successfully deployed, all deployments of the
    Knative Serving will show `READY` status. Here is a sample output:

    ```{ .bash .no-copy }
    NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
    activator              1/1     1            1           18s
    autoscaler             1/1     1            1           18s
    autoscaler-hpa         1/1     1            1           14s
    controller             1/1     1            1           18s
    webhook                1/1     1            1           17s
    ```

1. Check the status of Knative Serving Custom Resource:

    ```bash
    kubectl get KnativeServing knative-serving -n knative-serving
    ```

    If Knative Serving is successfully installed, you should see:

    ```{ .bash .no-copy }
    NAME              VERSION             READY   REASON
    knative-serving   <version number>    True
    ```

### Configure DNS
<!-- These are snippets from the docs/snippets directory -->
You can configure DNS to avoid specifying the host header in curl commands, or to access the content with a web browser.

The following tabs show instructions for configuring DNS. Follow the procedure for the DNS of your choice.

=== "Magic DNS (sslip.io)"
{% filter indent(width=4) %}
{% include "dns.md" %}
{% endfilter %}
=== "Real DNS"
{% filter indent(width=4) %}
{% include "real-dns-operator.md" %}
{% endfilter %}
=== "No DNS"
{% filter indent(width=4) %}
{% include "no-dns.md" %}
{% endfilter %}

## Install Knative Eventing

To install Knative Eventing you must apply the custom resource (CR).
Optionally, you can install the Knative Eventing component with different event sources.

### Create the Knative Eventing custom resource

To create the custom resource for the latest available Knative Eventing in the Operator:

1. Copy the following YAML into a file:

    ```yaml
    apiVersion: v1
    kind: Namespace
    metadata:
      name: knative-eventing
    ---
    apiVersion: operator.knative.dev/v1beta1
    kind: KnativeEventing
    metadata:
      name: knative-eventing
      namespace: knative-eventing
    ```

    !!! note
        When you do not specify a version by using `spec.version` field, the Operator defaults to the latest available version.

1. Apply the YAML file by running the command:

    ```bash
    kubectl apply -f <filename>.yaml
    ```

Where `<filename>` is the name of the file you created in the previous step.

### Installing a specific version of Eventing

Cluster administrators can install a specific version of Knative Eventing by using the `spec.version` field. For example, if you want to install Knative Eventing v1.7, you can apply the following KnativeEventing CR:

```yaml
apiVersion: operator.knative.dev/v1beta1
kind: KnativeEventing
metadata:
  name: knative-eventing
  namespace: knative-eventing
spec:
  version: "1.7"
```

You can also run the following command to make the equivalent change:

```bash
kn operator install --component eventing -v 1.7 -n knative-eventing
```

If `spec.version` is not specified, the Knative Operator installs the latest available version of Knative Eventing.
If users specify an invalid or unavailable version, the Knative Operator will do nothing. The Knative Operator always
includes the latest 3 minor release versions.

If Knative Eventing is already managed by the Operator, updating the `spec.version` field in the KnativeEventing CR enables upgrading or downgrading the Knative Eventing version, without requiring modifications to the Operator.

Note that the Knative Operator only permits upgrades or downgrades by one minor release version at a time. For example, if the current Knative Eventing deployment is version 1.4, you must upgrade to 1.5 before upgrading to 1.6.

### Installing customized Knative Eventing

The Operator provides you with the flexibility to install Knative Eventing customized to your own requirements.
As long as the manifests of customized Knative Eventing are accessible to the Operator, you can install them.

There are two modes available for you to install customized manifests: _overwrite mode_ and _append mode_.
With overwrite mode, under `.spec.manifests`, you must define all manifests needed for Knative Eventing
to install because the Operator will no longer install any default manifests.
With append mode, under `.spec.additionalManifests`, you only need to define your customized manifests.
The customized manifests are installed after default manifests are applied.

#### Overwrite mode

Use overwrite mode when you want to customize all Knative Eventing manifests to be installed.

For example, if you want to install a customized Knative Eventing only, you can create and apply the following
Eventing CR:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: knative-eventing
---
apiVersion: operator.knative.dev/v1beta1
kind: KnativeEventing
metadata:
  name: knative-eventing
  namespace: knative-eventing
spec:
  version: $spec_version
  manifests:
  - URL: https://my-eventing/eventing.yaml
```

This example installs the customized Knative Eventing at version `$spec_version` which is available at
`https://my-eventing/eventing.yaml`.

!!! attention
    You can make the customized Knative Eventing available in one or multiple links, as the `spec.manifests` supports a list of links.
    The ordering of the URLs is critical. Put the manifest you want to apply first on the top.

We strongly recommend you to specify the version and the valid links to the customized Knative Eventing, by leveraging
both `spec.version` and `spec.manifests`. Do not skip either field.

#### Append mode

You can use append mode to add your customized manifests into the default manifests.

For example, if you only want to customize a few resources but you still want to install the default Knative Eventing,
you can create and apply the following Eventing CR:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: knative-eventing
---
apiVersion: operator.knative.dev/v1beta1
kind: KnativeEventing
metadata:
  name: knative-eventing
  namespace: knative-eventing
spec:
  version: $spec_version
  additionalManifests:
  - URL: https://my-eventing/eventing-custom.yaml
```

This example installs the default Knative Eventing, and installs your customized resources available at
`https://my-eventing/eventing-custom.yaml`.

Knative Operator installs the default manifests of Knative Eventing at the version `$spec_version`, and then
installs your customized manifests based on them.

### Installing Knative Eventing with event sources

Knative Operator can configure the Knative Eventing component with different event sources.
Click on each of the following tabs to
see how you can configure Knative Eventing with different event sources:

=== "Ceph"

    To configure Knative Eventing to install Ceph as the event source:

    1. Add `spec.source.ceph` to your Eventing CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeEventing
        metadata:
          name: knative-eventing
          namespace: knative-eventing
        spec:
          # ...
          source:
            ceph:
              enabled: true
        ```

    1. Apply the YAML file by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of the file you created in the previous step.

=== "GitHub"

    To configure Knative Eventing to install GitHub as the event source:

    1. Add `spec.source.github` to your Eventing CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeEventing
        metadata:
          name: knative-eventing
          namespace: knative-eventing
        spec:
          # ...
          source:
            github:
              enabled: true
        ```

    1. Apply the YAML file by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of the file you created in the previous step.

=== "GitLab"

    To configure Knative Eventing to install GitLab as the event source:

    1. Add `spec.source.gitlab` to your Eventing CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeEventing
        metadata:
          name: knative-eventing
          namespace: knative-eventing
        spec:
          # ...
          source:
            gitlab:
              enabled: true
        ```

    1. Apply the YAML file by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of the file you created in the previous step.

=== "Apache Kafka"

    To configure Knative Eventing to install Kafka as the event source:

    1. Add `spec.source.kafka` to your Eventing CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeEventing
        metadata:
          name: knative-eventing
          namespace: knative-eventing
        spec:
          # ...
          source:
            kafka:
              enabled: true
        ```

    1. Apply the YAML file by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of the file you created in the previous step.

=== "RabbitMQ"

    To configure Knative Eventing to install RabbitMQ as the event source,

    1. Add `spec.source.rabbitmq` to your Eventing CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeEventing
        metadata:
          name: knative-eventing
          namespace: knative-eventing
        spec:
          # ...
          source:
            rabbitmq:
              enabled: true
        ```

    1. Apply the YAML file by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of the file you created in the previous step.

=== "Redis"

    To configure Knative Eventing to install Redis as the event source:

    1. Add `spec.source.redis` to your Eventing CR YAML file as follows:

        ```yaml
        apiVersion: operator.knative.dev/v1beta1
        kind: KnativeEventing
        metadata:
          name: knative-eventing
          namespace: knative-eventing
        spec:
          # ...
          source:
            redis:
              enabled: true
        ```

    1. Apply the YAML file by running the command:

        ```bash
        kubectl apply -f <filename>.yaml
        ```

        Where `<filename>` is the name of the file you created in the previous step.

### Verify the Knative Eventing deployment

1. Monitor the Knative deployments:

    ```bash
    kubectl get deployment -n knative-eventing
    ```

    If Knative Eventing has been successfully deployed, all deployments of the
    Knative Eventing will show `READY` status. Here is a sample output:

    ```{.bash .no-copy}
    NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
    eventing-controller     1/1     1            1           43s
    eventing-webhook        1/1     1            1           42s
    imc-controller          1/1     1            1           39s
    imc-dispatcher          1/1     1            1           38s
    mt-broker-controller    1/1     1            1           36s
    mt-broker-filter        1/1     1            1           37s
    mt-broker-ingress       1/1     1            1           37s
    pingsource-mt-adapter   0/0     0            0           43s
    sugar-controller        1/1     1            1           36s
    ```

1. Check the status of Knative Eventing Custom Resource:

    ```bash
    kubectl get KnativeEventing knative-eventing -n knative-eventing
    ```

    If Knative Eventing is successfully installed, you should see:

    ```{.bash .no-copy}
    NAME               VERSION             READY   REASON
    knative-eventing   <version number>    True
    ```

## Uninstalling Knative

Knative Operator prevents unsafe removal of Knative resources. Even if the Knative Serving and Knative Eventing CRs are
successfully removed, all the CRDs in Knative are still kept in the cluster. All your resources relying on Knative CRDs
can still work.

### Removing the Knative Serving component

To remove the Knative Serving CR run the command:

```bash
kubectl delete KnativeServing knative-serving -n knative-serving
```

### Removing Knative Eventing component

To remove the Knative Eventing CR run the command:

```bash
kubectl delete KnativeEventing knative-eventing -n knative-eventing
```

### Removing the Knative Operator:

If you have installed Knative using the release page, remove the operator by running the command:

```bash
kubectl delete -f {{artifact(org="knative",repo="operator",file="operator.yaml")}}
```

If you have installed Knative from source, uninstall it using the following command while in the root directory
for the source:

```bash
ko delete -f config/
```

## Supported versions

The following table describes the supported versions of Serving and Eventing for the Knative Operator:

| Operator | Serving                                                                                                                                                                   | Eventing                                                                                                                                                                  |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| v1.24  | v1.24.0<br/>v1.23.0<br/>v1.22.0 and v1.22.1<br/>v1.21.0, v1.21.1, v1.21.2 and v1.21.3 | v1.24.0<br/>v1.23.0 and v1.23.1<br/>v1.22.0, v1.22.1 and v1.22.2<br/>v1.21.0, v1.21.1, v1.21.2, v1.21.3 and v1.21.4 |

## What's next

- [Configure Knative Serving using Operator](configuring-serving-cr.md)
- [Configure Knative Eventing using Operator](configuring-eventing-cr.md)
