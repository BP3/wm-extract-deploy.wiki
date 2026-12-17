# Pipeline examples for Github
This page shows an example of Github pipelines files (`extract-pipelines.yml` and `deploy-pipelines.yml`) that can be used to execute stages for extraction and deployment for the following installation types:

1. SaaS: Web Modeler and Zeebe Cluster
2. Self-Managed: Web Modeler and Zeebe Cluster
3. docker-compose: Web Modeler and Zeebe Cluster

The example files in this page are for SaaS, Self-Managed and Docker Compose, but follows the same structure,
with adjustments to the environment variables to suit as detailed [here](https://github.com/BP3/wm-extract-deploy/wiki).

## Variables
It's best practice to define most of the settings WMED needs as CI/CD variables, often at organization level so that many repositories can use them. The pipelines below assume the following are defined. Store the ones marked as secrets as GitHub secrets (used as `secrets.<name>`), and the rest as variables (`vars.<name>`).

| Name | Kind | Used by | What it is |
|---|---|---|---|
| `BUILD_ACCOUNT_USER` | Variable | Extract | The username of the build account that commits the extracted models. Typically a dedicated account, not a person's. |
| `BUILD_ACCOUNT_EMAIL` | Variable | Extract | The build account's email address, used for its commits. |
| `BUILD_ACCOUNT_ACCESS_TOKEN` | Secret | Extract | An access token for the build account, which extract uses to push its commits. |
| `CAMUNDA_WM_PROJECT` | Variable | Extract | The name or ID of the Web Modeler project. |
| `CAMUNDA_WM_CLIENT_ID` | Variable | Extract | The ID of the OAuth client that extract uses for the Web Modeler API. |
| `CAMUNDA_WM_CLIENT_SECRET` | Secret | Extract | That client's secret. |
| `CAMUNDA_ZEEBE_CLIENT_ID` | Variable | Deploy | The ID of the OAuth client that deploy uses for the cluster. |
| `CAMUNDA_ZEEBE_CLIENT_SECRET` | Secret | Deploy | That client's secret. |
| `CAMUNDA_CLUSTER_ID` | Variable | Deploy (SaaS) | The ID of the SaaS cluster to deploy to. |
| `CAMUNDA_CLUSTER_REGION` | Variable | Deploy (SaaS) | The SaaS cluster's region, such as `bru-2`. |
| `OAUTH2_TOKEN_URL` | Variable | Extract, deploy | Your identity provider's token URL. For SaaS you can leave it empty, and WMED uses `https://login.cloud.camunda.io/oauth/token` (before 2.4.0, an empty value stopped extract working). |

## Image version
The examples below use release `2.4.0` of the image (`bp3global/wm-extract-deploy:2.4.0`). Pin a release like this
rather than using the image with no version, which is `latest`: otherwise your pipelines change whenever a new release
comes out. The [releases page](https://github.com/BP3/wm-extract-deploy/releases) lists each release and what changed.
The same image is also published as `ghcr.io/bp3/wm-extract-deploy`.

## Pre-requisites
The following items are needed to run the extraction:

* Web Modeler with a project:
    * Make a note of the name and UUID of the project, where the UUID can be extracted from the URL of the Web Modeller project, e.g. `aaaa-bbbb-cccc-dddd-eeee` from https://modeler.camunda.io/projects/aaaa-bbbb-cccc-dddd-eeee--my-project
* A Github repository:
    * Make a note of its full path, for example `/mygroup/myrepository`
    * Optionally, the repository has a file called `config.yml` in the root directory that contains at least the Id of the WM project. If it isn't there, it's created on the first extract. Because the pipelines below also set `CAMUNDA_WM_PROJECT`, the file isn't needed to get started. For example:

```yaml
project:
  id: aaaa-bbbb-cccc-dddd-eeee
  name: My Project
```

## `extract-pipelines.yml` and `deploy-pipelines.yml`
Below is an example on how the Docker image could be used when defining the pipeline configuration. It shows two pipelines files defined, each with `extract` and `deploy` jobs, that are executed when the custom pipeline is selected from the Pipeline Runner. The reason for splitting into two files is due to the `on:workflow_dispatch` requiring only user pipeline inputs for the `deploy` job.

If the `deploy` pipeline is selected, then you will be prompted to enter the `DEPLOY_TAG` value which will cause the resources committed for the tag to be deployed to Zeebe, as shown in the example below:

<img width="358" height="244" alt="image" src="https://github.com/user-attachments/assets/bd130ab4-61d6-48e9-bc32-e43b9d6a9336" />

### `extract-pipelines.yml`
```yaml
name: Extract Pipeline

on:
  workflow_dispatch:

jobs:
  extract:
    runs-on: ubuntu-latest
    container:
      image: bp3global/wm-extract-deploy:2.4.0
      options: --user 1001
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Extract resource files
        env:
          CAMUNDA_WM_PROJECT: ${{ vars.CAMUNDA_WM_PROJECT }}
          CICD_PLATFORM: "github"
          CICD_ACCESS_TOKEN: ${{ secrets.BUILD_ACCOUNT_ACCESS_TOKEN }}
          CICD_REPOSITORY_PATH: ${{ github.repository }}
          CICD_BRANCH: ${{ github.ref_name }}
          GIT_USERNAME: ${{ vars.BUILD_ACCOUNT_USER }}
          GIT_USER_EMAIL: ${{ vars.BUILD_ACCOUNT_EMAIL }}
          OAUTH2_CLIENT_ID: ${{ vars.CAMUNDA_WM_CLIENT_ID }}
          OAUTH2_CLIENT_SECRET: ${{ secrets.CAMUNDA_WM_CLIENT_SECRET }}
          OAUTH2_TOKEN_URL: ${{ vars.OAUTH2_TOKEN_URL }}
          SKIP_CI: "true"
        run:
          /app/scripts/extractDeploy.sh extract

```

### `deploy-pipelines.yml`
```yaml
name: Deploy Pipeline

on:
  workflow_dispatch:
    inputs:
      deploy_tag:
        description: The commit tag that the resources will be deployed from
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest
    container:
      image: bp3global/wm-extract-deploy:2.4.0
      options: --user 1001
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Deploy resource files
        env:
          PROJECT_TAG: ${{ inputs.deploy_tag }}
          OAUTH2_CLIENT_ID: ${{ vars.CAMUNDA_ZEEBE_CLIENT_ID }}
          OAUTH2_CLIENT_SECRET: ${{ secrets.CAMUNDA_ZEEBE_CLIENT_SECRET }}
          OAUTH2_TOKEN_URL: ${{ vars.OAUTH2_TOKEN_URL }}
          CLUSTER_ID: ${{ vars.CAMUNDA_CLUSTER_ID }}
          CLUSTER_REGION: ${{ vars.CAMUNDA_CLUSTER_REGION }}
        run:
          /app/scripts/extractDeploy.sh deploy
```
