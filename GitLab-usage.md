# Pipeline examples for GitLab
This page shows an example GitLab pipeline `gitlab-ci.yml` file that can be used to execute stages for extraction and deployment for the following installation types:

1. SaaS: Web Modeler and Zeebe Cluster
2. Self-Managed: Web Modeler and Zeebe Cluster
3. docker-compose: Web Modeler and Zeebe Cluster

The example `gitlab-ci.yml` file in this page is for SaaS, Self-Managed and Docker Compose, but follows the same structure, 
with adjustments to the environment variables to suit as detailed [here](https://github.com/BP3/wm-extract-deploy/wiki).

## Variables
It's best practice to define most of the settings WMED needs as CI/CD variables, often at group level so that many repositories can use them. The pipelines below assume the following are defined. Mark the ones listed as masked so that GitLab hides them in job logs.

| Name | Masked | Used by | What it is |
|---|---|---|---|
| `BUILD_ACCOUNT_USER` | No | Extract | The username of the build account that commits the extracted models. Typically a dedicated account, not a person's. |
| `BUILD_ACCOUNT_EMAIL` | No | Extract | The build account's email address, used for its commits. |
| `BUILD_ACCOUNT_ACCESS_TOKEN` | Yes | Extract | An access token for the build account, which extract uses to push its commits. |
| `CAMUNDA_WM_PROJECT` | No | Extract | The name or ID of the Web Modeler project. |
| `CAMUNDA_WM_CLIENT_ID` | No | Extract | The ID of the OAuth client that extract uses for the Web Modeler API. |
| `CAMUNDA_WM_CLIENT_SECRET` | Yes | Extract | That client's secret. |
| `CAMUNDA_ZEEBE_CLIENT_ID` | No | Deploy | The ID of the OAuth client that deploy uses for the cluster. |
| `CAMUNDA_ZEEBE_CLIENT_SECRET` | Yes | Deploy | That client's secret. |
| `CAMUNDA_CLUSTER_ID` | No | Deploy (SaaS) | The ID of the SaaS cluster to deploy to. |
| `CAMUNDA_CLUSTER_REGION` | No | Deploy (SaaS) | The SaaS cluster's region, such as `bru-2`. |
| `CAMUNDA_CLUSTER_HOST` | No | Deploy (Self-Managed) | The hostname of the cluster's gateway. |
| `CAMUNDA_CLUSTER_PORT` | No | Deploy (Self-Managed) | The gateway's gRPC port, usually `26500`. |
| `OAUTH2_TOKEN_URL` | No | Extract, deploy | Your identity provider's token URL. For SaaS you can leave it empty, and WMED uses `https://login.cloud.camunda.io/oauth/token` (before 2.4.0, an empty value stopped extract working). |

## Image version
The examples below use release `2.4.0` of the image (`bp3global/wm-extract-deploy:2.4.0`). Pin a release like this
rather than using the image with no version, which is `latest`: otherwise your pipelines change whenever a new release
comes out. The [releases page](https://github.com/BP3/wm-extract-deploy/releases) lists each release and what changed.
The same image is also published as `ghcr.io/bp3/wm-extract-deploy`.

## Pre-requisites
The following items are needed to run the extraction:

* Web Modeler with a project:
  * Make a note of the name and UUID of the project, where the UUID can be extracted from the URL of the Web Modeller project, e.g. `aaaa-bbbb-cccc-dddd-eeee` from https://modeler.camunda.io/projects/aaaa-bbbb-cccc-dddd-eeee--my-project
* A GitLab repository:
  * Make a note of its full path, for example `/mygroup/myrepository`
  * Optionally, the repository has a file called `config.yml` in the root directory that contains at least the Id of the WM project. If it isn't there, it's created on the first extract. Because the pipelines below also set `CAMUNDA_WM_PROJECT`, the file isn't needed to get started. For example:

```yaml
project:
  id: aaaa-bbbb-cccc-dddd-eeee
  name: My Project
```

## `gitlab-ci.yml`
Below is an example on how the Docker image could be used when defining the pipeline configuration. It shows two stages, 'extract' and 'deploy', that are executed based on the state of the `MODE` and `DEPLOY_TAG` environment variables.

```yaml
image: bp3global/wm-extract-deploy:2.4.0

variables:
  CICD_PLATFORM: gitlab
  CICD_SERVER_HOST: $CI_SERVER_HOST
  CICD_ACCESS_TOKEN: $BUILD_ACCOUNT_ACCESS_TOKEN
  CICD_REPOSITORY_PATH: $CI_PROJECT_PATH
  OAUTH2_TOKEN_URL: $OAUTH2_TOKEN_URL

stages:
  - extract
  - deploy

extract-artifacts-from-modeler:
  stage: extract
  rules:
    - if: $MODE == "extract"
      when: always
  variables:
    CAMUNDA_WM_PROJECT: $CAMUNDA_WM_PROJECT
    GIT_USERNAME: $BUILD_ACCOUNT_USER
    GIT_USER_EMAIL: $BUILD_ACCOUNT_EMAIL
    OAUTH2_CLIENT_ID: $CAMUNDA_WM_CLIENT_ID
    OAUTH2_CLIENT_SECRET: $CAMUNDA_WM_CLIENT_SECRET
    OAUTH2_TOKEN_URL: $OAUTH2_TOKEN_URL
    SKIP_CI: true
  script:
    /app/scripts/extractDeploy.sh extract

# Example of deploying to a SaaS cluster
deploy-modeler-artifacts-to-saas-zeebe:
  stage: deploy
  rules:
    - if: $MODE == "deploy" && $DEPLOY_TAG != null && $DEPLOY_TAG != ""
      when: always
  variables:
    OAUTH2_CLIENT_ID: $CAMUNDA_ZEEBE_CLIENT_ID
    OAUTH2_CLIENT_SECRET: $CAMUNDA_ZEEBE_CLIENT_SECRET
    PROJECT_TAG: $DEPLOY_TAG
    CLUSTER_ID: $CAMUNDA_CLUSTER_ID
    CLUSTER_REGION: $CAMUNDA_CLUSTER_REGION
  script:
    /app/scripts/extractDeploy.sh deploy

# Example of deploying to a Self-Managed or Docker Compose cluster
deploy-modeler-artifacts-to-sm-dc-zeebe:
  stage: deploy
  rules:
    - if: $MODE == "deploy" && $DEPLOY_TAG != null && $DEPLOY_TAG != ""
      when: always
  variables:
    OAUTH2_CLIENT_ID: $CAMUNDA_ZEEBE_CLIENT_ID
    OAUTH2_CLIENT_SECRET: $CAMUNDA_ZEEBE_CLIENT_SECRET
    OAUTH2_TOKEN_URL: $OAUTH2_TOKEN_URL
    PROJECT_TAG: $DEPLOY_TAG
    CLUSTER_HOST: $CAMUNDA_CLUSTER_HOST # This differs from SaaS
    CLUSTER_PORT: $CAMUNDA_CLUSTER_PORT # This differs from SaaS
  script:
    /app/scripts/extractDeploy.sh deploy
```
