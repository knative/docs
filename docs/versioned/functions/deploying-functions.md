---
audience: developer
components:
  - functions
function: how-to
hide_prev: true
hide_next: true
---

# Deploy a function

Build, push, and deploy a function project to Kubernetes as a Knative Service
(or as a raw Kubernetes Deployment). For a guided first deployment, see
[Try Functions — Deploy to Knative](../getting-started/about-knative-functions.md#deploy-to-knative-optional).

## Requirements

- An initialized function project containing `func.yaml`
  ([create a project](running-functions.md#create-a-project) if needed).
- A Kubernetes cluster with Knative Serving installed, with your `kubectl`
  context selecting the target cluster and namespace.
- Push access to a container registry that your cluster can pull from (use a
  public repository or configure image pull secrets for private registries).
- For local builds: a running [Docker](https://docs.docker.com/get-started/get-docker/)
  engine. For remote builds: Tekton Pipelines configured on the cluster.

## Deploy from your machine

Run `func deploy` from inside the project directory and pass your registry: the
registry host and your account namespace, for example `ghcr.io/alice` or
`docker.io/alice`. There is no need to run `func build` first. If you previously
passed `--image` (an exact image name), `func.yaml` keeps that name in an `image:`
line, which takes precedence over `--registry` until you delete the line.

=== "func"

    ```bash
    func deploy --registry <registry>
    ```

=== "kn func"

    ```bash
    kn func deploy --registry <registry>
    ```

`func` builds the image, pushes it to `<registry>/<project-name>:latest`, and
creates or updates a Knative Service with the project name.

- **Namespace:** By default, `func deploy` uses the previously deployed
  namespace recorded in the project, or your current `kubectl` namespace on
  first deploy. Pass `-n <namespace>` to target a specific namespace.
- **Private registries:** Set `FUNC_USERNAME` and `FUNC_PASSWORD` environment
  variables for registry push credentials (avoid passing `--password` on the
  command line), and ensure the target cluster namespace has pull credentials.
- **Raw Kubernetes deployer:** Add `--deployer raw` to deploy as a standard
  Kubernetes Deployment and Service instead of a Knative Service.

## Build and deploy remotely

Use `--remote` to run the build and deployment on the cluster with Tekton
Pipelines instead of a local Docker engine. Configure Tekton and pipeline RBAC
first using the
[on-cluster build guide](https://github.com/knative/func/blob/main/docs/building-functions/on_cluster_build.md){target=_blank}.

The following commands use the source flags introduced in `func` v1.24.0.
Before v1.24.0, `--source`, `--revision`, and `--source-dir` were named
`--git-url`, `--git-branch`, and `--git-dir`, respectively.

Choose one source method (replace `REGISTRY-USER` with your registry account
namespace):

=== "Direct upload"

    Upload the current local project directory directly:

    ```bash
    func deploy --remote \
      --registry docker.io/REGISTRY-USER
    ```

=== "Git-backed source"

    Commit your project to a Git repository the cluster pipeline can read. For
    private repositories, have your platform administrator provision pipeline
    Git access first (see the
    [Tekton authentication guide](https://tekton.dev/docs/pipelines/auth/){target=_blank}).
    If the project is in a subdirectory, add `--source-dir <subdirectory>`.
    To select a branch, tag, or commit, add `--revision <revision>`.

    ```bash
    func deploy --remote \
      --registry docker.io/REGISTRY-USER \
      --source https://github.com/GIT-OWNER/GIT-REPO
    ```

    With an explicit `--source`, `func` deploys the function by reference from
    the repository and does not write to the local `func.yaml`. Do not combine
    `--source` with `--image`; use `--registry` instead. Re-run the same command
    with `--source` for subsequent Git-backed deployments.

    !!! note "Switch to direct upload"

        Omit the Git source flags to upload your local project instead. To clear
        Git settings saved in `func.yaml`, add `--source="" --source-dir=""` to
        `func deploy --remote`.

(`kn func deploy` accepts the same flags.)

## Verify

Invoke the deployed function with an explicit `--target remote` so you do not
accidentally hit a locally running instance:

=== "func"

    ```bash
    func invoke --target remote
    ```

=== "kn func"

    ```bash
    kn func invoke --target remote
    ```

Confirm the response body matches your function's expected output. You can also
check status on the cluster:

- **Knative deployer (default):** `kn service describe <function-name> -n <namespace>`
- **Raw deployer (`--deployer raw`):** `kubectl get deployment/<function-name> service/<function-name> -n <namespace>`

## Update and remove

- **Update:**
    - Local builds and direct-upload remote builds: edit your code and re-run
      `func deploy` (or `func deploy --remote` for direct upload).
    - Git-backed remote builds: commit and push your changes to the Git
      repository first, then re-run the same `func deploy --remote --source ...`
      command, including any `--revision` and `--source-dir` flags.
    - With the default Knative deployer, each deploy rolls out a new Revision;
      with `--deployer raw`, it updates the Kubernetes Deployment.
- **Remove:** Run `func delete` from inside the project directory (works for
  both Knative and raw deployers). You can also delete directly with
  `kn service delete <function-name> -n <namespace>` (Knative deployer) or
  `kubectl delete deployment/<function-name> service/<function-name> -n <namespace>` (raw
  deployer). Deleting the workload does not delete the pushed image from your
  container registry.
