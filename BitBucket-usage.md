# Pipeline examples for Bitbucket
This page shows an example Bitbucket pipeline `bitbucket-pipelines.yml` file that can be used to execute stages for extraction and deployment for the following installation types:

1. SaaS: Web Modeler and Zeebe Cluster
2. Self-Managed: Web Modeler and Zeebe Cluster
3. docker-compose: Web Modeler and Zeebe Cluster

The example `bitbucket-pipelines.yml` file in this page is for SaaS, Self-Managed and Docker Compose, but follows the same structure,
with adjustments to the environment variables to suit as detailed [here](https://github.com/BP3/wm-extract-deploy/wiki).

## Variables
It's best practice to define most of the settings WMED needs as CI/CD variables, often at workspace level so that many repositories can use them. The pipelines below assume the following are defined. Mark the ones listed as secured so that Bitbucket hides them in logs.

| Name | Secured | Used by | What it is |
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
* A Bitbucket repository:
    * Make a note of its full path, for example `/mygroup/myrepository`
    * Optionally, the repository has a file called `config.yml` in the root directory that contains at least the Id of the WM project. If it isn't there, it's created on the first extract. Because the pipelines below also set `CAMUNDA_WM_PROJECT`, the file isn't needed to get started. For example:

```yaml
project:
  id: aaaa-bbbb-cccc-dddd-eeee
  name: My Project
```

## `bitbucket-pipelines.yml`
Below is an example on how the Docker image could be used when defining the pipeline configuration. It shows two pipelines defined, `extract` and `deploy`, that are executed when the custom pipeline is selected from the Pipeline Runner.

If the `deploy` pipeline is selected, then you will be promoted to enter the `DEPLOY_TAG` value which will cause the resources committed for the tag to be deployed to Zeebe, as shown in the example below:

<img width="609" height="443" alt="image" src="https://github.com/user-attachments/assets/9300ffe4-e0ac-4c6f-aa76-8d1a599102b4" />

```yaml
pipelines:
  custom:
    extract:
      - step:
          image: bp3global/wm-extract-deploy:2.4.0
          name: Extract Artifacts from Web Modeler
          services:
            - docker
          script:
            - |
              export CAMUNDA_WM_PROJECT=$CAMUNDA_WM_PROJECT
              export CICD_PLATFORM="bitbucket"
              export CICD_SERVER_HOST="bitbucket.org"
              export CICD_ACCESS_TOKEN=$BUILD_ACCOUNT_ACCESS_TOKEN
              export CICD_REPOSITORY_PATH=$BITBUCKET_REPO_FULL_NAME
              export CICD_BRANCH=$BITBUCKET_BRANCH
              export GIT_USERNAME=$BUILD_ACCOUNT_USER
              export GIT_USER_EMAIL=$BUILD_ACCOUNT_EMAIL
              export OAUTH2_CLIENT_ID=$CAMUNDA_WM_CLIENT_ID
              export OAUTH2_CLIENT_SECRET=$CAMUNDA_WM_CLIENT_SECRET
              export OAUTH2_TOKEN_URL=$OAUTH2_TOKEN_URL
              export SKIP_CI="true"
              /app/scripts/extractDeploy.sh extract
    deploy-saas:
      - variables:
          - name: DEPLOY_TAG
      - step:
          image: bp3global/wm-extract-deploy:2.4.0
          name: Deploy Web Modeler Artifacts to Zeebe
          services:
            - docker
          script:
            - |
              export OAUTH2_CLIENT_ID=$CAMUNDA_ZEEBE_CLIENT_ID
              export OAUTH2_CLIENT_SECRET=$CAMUNDA_ZEEBE_CLIENT_SECRET
              export PROJECT_TAG=$DEPLOY_TAG
              export CLUSTER_ID=$CAMUNDA_CLUSTER_ID
              export CLUSTER_REGION=$CAMUNDA_CLUSTER_REGION
              /app/scripts/extractDeploy.sh deploy
              
    deploy-sm-dc:
      - variables:
          - name: DEPLOY_TAG
      - step:
          image: bp3global/wm-extract-deploy:2.4.0
          name: Deploy Web Modeler Artifacts to Zeebe
          services:
            - docker
          script:
            - |
              export OAUTH2_CLIENT_ID=$CAMUNDA_ZEEBE_CLIENT_ID
              export OAUTH2_CLIENT_SECRET=$CAMUNDA_ZEEBE_CLIENT_SECRET
              export OAUTH2_TOKEN_URL=$OAUTH2_TOKEN_URL
              export PROJECT_TAG=$DEPLOY_TAG
              export CLUSTER_HOST=$CAMUNDA_CLUSTER_HOST
              export CLUSTER_PORT=$CAMUNDA_CLUSTER_PORT
              /app/scripts/extractDeploy.sh deploy
```

## Sharing Pipelines
Or even better define these pipelines for the entire workspace

* Create a repo called `camunda-pipelines`
  * Add file `bitbucket-pipelines.yml` as below
* Import these as required - see further below (see [Share pipelines configurations](https://support.atlassian.com/bitbucket-cloud/docs/share-pipelines-configurations/]))

```yaml
export: true

definitions:
  pipelines:
    extract:
      - step:
          image: bp3global/wm-extract-deploy:2.4.0
          name: Extract Artifacts from Web Modeler
          services:
            - docker
          script:
            - |
              export CAMUNDA_WM_PROJECT=$CAMUNDA_WM_PROJECT
              export CICD_PLATFORM="bitbucket"
              export CICD_SERVER_HOST="bitbucket.org"
              export CICD_ACCESS_TOKEN=$BUILD_ACCOUNT_ACCESS_TOKEN
              export CICD_REPOSITORY_PATH=$BITBUCKET_REPO_FULL_NAME
              export CICD_BRANCH=$BITBUCKET_BRANCH
              export GIT_USERNAME=$BUILD_ACCOUNT_USER
              export GIT_USER_EMAIL=$BUILD_ACCOUNT_EMAIL
              export OAUTH2_CLIENT_ID=$CAMUNDA_WM_CLIENT_ID
              export OAUTH2_CLIENT_SECRET=$CAMUNDA_WM_CLIENT_SECRET
              export OAUTH2_TOKEN_URL=$OAUTH2_TOKEN_URL
              export SKIP_CI="true"
              export CLUSTER_ID=$CAMUNDA_CLUSTER_ID
              export CLUSTER_REGION=$CAMUNDA_CLUSTER_REGION
              /app/scripts/extractDeploy.sh extract
    deploy-saas:
      - variables:
          - name: DEPLOY_TAG
      - step:
          image: bp3global/wm-extract-deploy:2.4.0
          name: Deploy Web Modeler Artifacts to Zeebe
          services:
            - docker
          script:
            - |
              export OAUTH2_CLIENT_ID=$CAMUNDA_ZEEBE_CLIENT_ID
              export OAUTH2_CLIENT_SECRET=$CAMUNDA_ZEEBE_CLIENT_SECRET
              export PROJECT_TAG=$DEPLOY_TAG
              export CLUSTER_ID=$CAMUNDA_CLUSTER_ID
              export CLUSTER_REGION=$CAMUNDA_CLUSTER_REGION
              /app/scripts/extractDeploy.sh deploy
              
    deploy-sm-dc:
      - variables:
          - name: DEPLOY_TAG
      - step:
          image: bp3global/wm-extract-deploy:2.4.0
          name: Deploy Web Modeler Artifacts to Zeebe
          services:
            - docker
          script:
            - |
              export OAUTH2_CLIENT_ID=$CAMUNDA_ZEEBE_CLIENT_ID
              export OAUTH2_CLIENT_SECRET=$CAMUNDA_ZEEBE_CLIENT_SECRET
              export OAUTH2_TOKEN_URL=$OAUTH2_TOKEN_URL
              export PROJECT_TAG=$DEPLOY_TAG
              export CLUSTER_HOST=$CAMUNDA_CLUSTER_HOST
              export CLUSTER_PORT=$CAMUNDA_CLUSTER_PORT
              /app/scripts/extractDeploy.sh deploy
```

The following `bitbucket-pipelines.yml` file then becomes part of the "template" that is applied
to every new Bitbucket repo that is created to track a Web Modeler project. In this way any changes
that need to be made to the pipeline(s) can be made in one place, and immediately rolled out
to all the projects.

```yaml
pipelines:
  custom:
    extract:
      import: camunda-pipelines:master:extract

    deploy-saas:
      import: camunda-pipelines:master:deploy-saas

```
