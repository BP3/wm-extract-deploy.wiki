# Extract and Deploy process models from Web Modeler
## Background
Camunda's Web Modeler (part of Camunda Hub from 8.10, where process applications are called projects) can, for users with the right roles:
* deploy a project's resources (BPMN, DMN and forms) directly to a cluster
* sync a project with a Git repository ([Git sync](https://docs.camunda.io/docs/components/modeler/web-modeler/git-sync/)), on GitHub, GitLab, Azure, Bitbucket Cloud or Bitbucket Data Center

What it doesn't do is deploy from source control. Once the models are in a repository, deploying them from a CI/CD
pipeline to each environment's cluster is left to you. That is WMED's main purpose.

WMED can also extract models from Web Modeler, through the [Web Modeler API](https://docs.camunda.io/docs/apis-tools/web-modeler-api/overview/).
Most teams with source control will use Git sync for that instead. WMED's extract is for teams that can't: those with
no source control at all (set `NO_GIT` and extract writes the files without committing them), or whose Git provider
Git sync doesn't support.

## Solution
This project provides solutions to:
* Extract models from Web Modeler using the Web Modeler API, and
* Update a git repo with the extracted model
* Deploy a tagged version of the model to a target Zeebe cluster (environment)

To facilitate that, a Docker image is provided that is capable of 
those operations and is suited for use in a DevOps pipeline. 
The operations work with any CI/CD platform and have so far been tested with:
* [GitLab](https://github.com/BP3/wm-extract-deploy/wiki/GitLab-usage)
* [GitHub](https://github.com/BP3/wm-extract-deploy/wiki/GitHub-usage)
* [BitBucket](https://github.com/BP3/wm-extract-deploy/wiki/BitBucket-usage)

Use the links above to understand how to integrate the extract and deploy operations into your
DevOps pipelines.

# Running the Docker container
The container can be run in the following modes, as described below:

## Extract
To extract process models from a Web Modeler project and commit to a local git repository:

For SaaS environments:
```shell
docker run -it --rm \
    --mount type=bind,src=${PWD},dst=/local --workdir /local \
      -e OAUTH2_CLIENT_ID="<Client Id>" \
      -e OAUTH2_CLIENT_SECRET="<Client secret>" \
      -e CAMUNDA_WM_PROJECT="<The WM project to extract from>" \
      -e GIT_USERNAME="<Git Username>" \
      -e GIT_USER_EMAIL="<Git Email address>" \
      -e SKIP_CI="<Indicate (\"true\" | \"false\") if you want to run any pipelines or not on the commit>" \
      -e CICD_PLATFORM="Indicate which SCM platform is being used, such as \"gitlab\", \"github\" or \"bitbucket\"" \
      -e CICD_SERVER_HOST="<The host of the GIT server. Only needed if using GitLab>" \
      -e CICD_ACCESS_TOKEN="<CI platform access token>" \
      -e CICD_REPOSITORY_PATH="<The path of the repository>" \
          bp3global/wm-extract-deploy extract
```

For Self-Managed environments:
```shell
docker run -it --rm \
    --mount type=bind,src=${PWD},dst=/local --workdir /local \
      -e OAUTH2_CLIENT_ID="<Client Id>" \
      -e OAUTH2_CLIENT_SECRET="<Client secret>" \
      -e OAUTH2_TOKEN_URL="<The OAuth2 Token URL>" \
      -e CAMUNDA_WM_PROJECT="<The WM project to extract from>" \
      -e CAMUNDA_WM_HOST="<Web Modeller hostname>" \
      -e GIT_USERNAME="<Git Username>" \
      -e GIT_USER_EMAIL="<Git Email address>" \
      -e SKIP_CI="<Indicate (\"true\" | \"false\") if you want to run any pipelines or not on the commit>" \
      -e CICD_PLATFORM="Indicate which SCM platform is being used, such as \"gitlab\", \"github\" or \"bitbucket\"" \
      -e CICD_SERVER_HOST="<The host of the GIT server. Only needed if using GitLab>" \
      -e CICD_ACCESS_TOKEN="<CI platform access token>" \
      -e CICD_REPOSITORY_PATH="<The path of the repository>" \
          bp3global/wm-extract-deploy extract
```

# Deploy
This will deploy the tagged commit to the target Zeebe cluster:

For SaaS deployments:
```shell
docker run -it --rm \
    --mount type=bind,src=${PWD},dst=/local --workdir /local \
      -e OAUTH2_CLIENT_ID="<Zeebe client Id>" \
      -e OAUTH2_CLIENT_SECRET="<Zeebe client secret>" \
      -e CLUSTER_ID="<Zeebe cluster Id>" \
      -e CLUSTER_REGION="<Zeebe region>" \
      -e ZEEBE_TENANT_IDS="<Optional - comma separated list of tenant IDs for multi-tenant>" \
      -e PROJECT_TAG="<Optional - Code Repository Tag to Checkout.>" \
      -e CICD_BRANCH="<Optional - Code Branch to Checkout.>" \
      -e GIT_USERNAME="<Git Username>" \
      -e GIT_USER_EMAIL="<Git Email address>" \
          bp3global/wm-extract-deploy deploy
```

For Self-Managed deployments:
```shell
docker run -it --rm \
    --mount type=bind,src=${PWD},dst=/local --workdir /local \
      -e OAUTH2_CLIENT_ID="<OAuth2 client Id>" \
      -e OAUTH2_CLIENT_SECRET="<OAuth2 client secret>" \
      -e OAUTH2_TOKEN_URL="<OAuth2 Token URL>" \
      -e CLUSTER_HOST="<Zeebe gateway hostname>" \
      -e CLUSTER_PORT="<Zeebe gateway port>" \
      -e ZEEBE_TENANT_IDS="<Optional - comma separated list of tenant IDs for multi-tenant>" \
      -e PROJECT_TAG="<Optional - Code Repository Tag to Checkout.>" \
      -e CICD_BRANCH="<Optional - Code Branch to Checkout.>" \
      -e GIT_USERNAME="<Git Username>" \
      -e GIT_USER_EMAIL="<Git Email address>" \
          bp3global/wm-extract-deploy deploy
```

# Deploy Templates
This will deploy connector templates from the current repo/directory and its subdirectories into the Web Modeler instance and then commit the configuration file to the repository.

For SaaS environments:
```shell
docker run -it --rm \
    --mount type=bind,src=${PWD},dst=/local --workdir /local \
      -e OAUTH2_CLIENT_ID="<Client Id>" \
      -e OAUTH2_CLIENT_SECRET="<Client secret>" \
      -e CAMUNDA_WM_PROJECT="<The WM project to deploy the templates to>" \
      -e GIT_USERNAME="<Git Username>" \
      -e GIT_USER_EMAIL="<Git Email address>" \
      -e SKIP_CI="<Indicate (\"true\" | \"false\") if you want to run any pipelines or not on the commit>" \
      -e CICD_PLATFORM="Indicate which SCM platform is being used, such as \"gitlab\", \"github\" or \"bitbucket\"" \
      -e CICD_SERVER_HOST="<The host of the GIT server. Only needed if using GitLab>" \
      -e CICD_ACCESS_TOKEN="<CI platform access token>" \
      -e CICD_REPOSITORY_PATH="<The path of the repository>" \
          bp3global/wm-extract-deploy deploy templates
```

For Self-Managed environments:
```shell
docker run -it --rm \
    --mount type=bind,src=${PWD},dst=/local --workdir /local \
      -e OAUTH2_CLIENT_ID="<Client Id>" \
      -e OAUTH2_CLIENT_SECRET="<Client secret>" \
      -e OAUTH2_TOKEN_URL="<The OAuth2 Token URL>" \
      -e CAMUNDA_WM_PROJECT="<The WM project to deploy the templates to>" \
      -e CAMUNDA_WM_HOST="<Web Modeller hostname>" \
      -e GIT_USERNAME="<Git Username>" \
      -e GIT_USER_EMAIL="<Git Email address>" \
      -e SKIP_CI="<Indicate (\"true\" | \"false\") if you want to run any pipelines or not on the commit>" \
      -e CICD_PLATFORM="Indicate which SCM platform is being used, such as \"gitlab\", \"github\" or \"bitbucket\"" \
      -e CICD_SERVER_HOST="<The host of the GIT server. Only needed if using GitLab>" \
      -e CICD_ACCESS_TOKEN="<CI platform access token>" \
      -e CICD_REPOSITORY_PATH="<The path of the repository>" \
          bp3global/wm-extract-deploy deploy templates
```

# How deploy and extract work
This describes release 2.4.0.

## Deploy
* **What it checks out:** unless `NO_GIT` or `NO_GIT_FETCH` is set, deploy first fetches and checks out the tag in
  `PROJECT_TAG`, or if that isn't set, the branch in `CICD_BRANCH` (default `main`). Set `NO_GIT` to deploy the files
  that are already there, such as the commit your CI job checked out.
* **What it deploys:** every `.bpmn`, `.dmn` and `.form` file under `MODEL_PATH` (default: the current directory),
  in subfolders too. Other files are ignored. If there are none, deploy logs a warning and exits successfully (the
  warning only shows with `LOG_LEVEL=WARNING` or lower; see [Logging](#logging)).
* **One deployment, all or nothing:** the files go to the cluster as a single deployment. If any of them is invalid,
  the cluster rejects the whole deployment, nothing is deployed, and WMED logs the errors for every invalid file and
  exits with code 3.
* **Versions:** the cluster compares each deployment with what it already has.
  * If nothing has changed, it creates no new versions.
  * If any file has changed, *every* process, decision and form in the deployment gets a new version, including the
    ones that didn't change.
  * Files are compared byte for byte, along with their file name, so a whitespace change or a renamed file counts as a
    change. Deploying older content again also creates a new version, which becomes the latest.
* **Tenants:** with `ZEEBE_TENANT_IDS`, the same files are deployed separately to each tenant.
* **`CONTINUE_ON_ERROR`:** deploys the files one at a time instead.
  * A file that fails is logged and skipped, and WMED still exits successfully, so a CI job can pass when only some
    files were deployed. Check the log.
  * Each file gets its own new version only if it changed.
  * On Camunda 8.10, a call activity, business rule task or linked form whose binding type is `deployment` must be
    deployed together with its target, so those files fail in this mode.
  * `true`, `1` or `yes` turn it on; `false`, `0`, `no` or empty leave it off. Before 2.4.0 any value turned it on,
    even `false`.

## Extract
* **What it extracts:** every file in the Web Modeler project (named by `CAMUNDA_WM_PROJECT` or the
  [configuration file](#web-modeler-project-configuration)) is written to `MODEL_PATH` (default: the current
  directory), in the same folders as in Web Modeler. Files already there are overwritten. Any file or folder whose
  name matches `EXCLUDE` (default `wmedIgnore`) is skipped.
* **With git (the default):** extract checks out `CICD_BRANCH` (default `main`) and removes the `.bpmn`, `.dmn` and
  `.form` files under `MODEL_PATH`, subfolders included, so models deleted in Web Modeler are deleted from the
  repository too. It then extracts, and commits and pushes the `.bpmn`, `.dmn` and `.form` files under `MODEL_PATH`
  and the configuration file. Other files, such as Web Modeler's README files, are extracted but not committed, and
  files outside `MODEL_PATH` are left alone.
  * Set `MODEL_PATH` to a folder of its own for the extracted files. If it's the root of the repository, which is
    the default, extract warns and replaces every `.bpmn`, `.dmn` and `.form` file in the repository with what's in
    Web Modeler. A future release (3.0.0) will make this an error.
  * Fixed in 2.4.0: in 2.3.3, if `MODEL_PATH` had models directly in it as well as in subfolders, changes to the
    models in the subfolders weren't committed, including new and deleted models.
* **With `NO_GIT`:** extract only writes the files. It doesn't remove files for models that were deleted in Web
  Modeler, so to get an exact copy of the project, extract into an empty folder.

## Logging
* WMED logs to standard output. Each message starts with its level and source, for example `ERROR:Deployment:…`.
* `LOG_LEVEL` sets how much it logs: `CRITICAL`, `ERROR` (the default), `WARNING`, `INFO` or `DEBUG`. At `INFO`,
  deploy logs each file it deploys, with its size.
* Secrets are masked as `****` at every level: the OAuth client secret, `CLUSTER_PASSWORD`, bearer and basic
  credentials, and access, refresh and ID tokens. `DEBUG` still logs a lot, including the requests WMED makes, so use
  it only while investigating a problem.

## Empty settings
Some CI systems set a variable that isn't defined to an empty string. Since 2.4.0, WMED treats these settings as not
set when they're empty: `OAUTH2_TOKEN_URL` (for SaaS, WMED then uses Camunda's token URL), `OAUTH2_AUDIENCE`,
`OAUTH2_SCOPE`, `ZEEBE_TENANT_IDS` and `MODEL_PATH`. Empty on/off settings, such as `CONTINUE_ON_ERROR`, are off.
`ZEEBE_TENANT_IDS` also ignores empty entries and spaces around each tenant ID.

# Web Modeler project configuration

We support a couple of methods of specifying which Web Modeler project to interact with, either via the `CAMUNDA_WM_PROJECT` environment variable, or by providing a configuration file in the working directory/repository.

By default we look for a file named `config.yml` in the working directory. To use a different name, set it in the `WM_PROJECT_METADATA_FILE` environment variable. The file can be YAML or JSON, chosen by its extension (`.yml`, `.yaml` or `.json`), so for example `WM_PROJECT_METADATA_FILE=config.json` reads a JSON file. Only that one file is read: a `config.yaml` or `config.json` is ignored unless `WM_PROJECT_METADATA_FILE` names it. If the config file doesn't exist, it will be created after the first successful execution.

The config file should contain a project element with a child id element where the value is the id of the project in Web Modeler (the guid in the URL when accessing the project), and optionally a name property.

e.g. in YAML:
```yaml
project:
  id: 571c8e5d-dcdf-41b5-bb42-e5f3ae593db9
  name: Connector Templates
```

# Supported Environment Variables

| EnvVar                     | Description                                                                                                                                                                                                        | Optional?                                                                                                                                               |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `CAMUNDA_WM_CLIENT_ID`     | _Deprecated:_ see `OAUTH2_CLIENT_ID`                                                                                                                                                                               |                                                                                                                                                         |
| `CAMUNDA_WM_CLIENT_SECRET` | _Deprecated:_ see `OAUTH2_CLIENT_SECRET`                                                                                                                                                                           |                                                                                                                                                         |
| `CAMUNDA_WM_HOST`          | The hostname of the Web Modeler installation                                                                                                                                                                       | Optional (default = `cloud.camunda.io`)                                                                                                                 |
| `CAMUNDA_WM_PROJECT`       | The name given to the Web Modeler Project that is to be extracted                                                                                                                                                  | Optional for "extract" operation. If not provided then the project Id from `wm-project-id` file in the repository will be used                          |
| `CAMUNDA_WM_SSL`           | Whether to use an SSL connection or not: `true`, `1` or `yes`; or `false`, `0` or `no`                                                                                                                             | Optional (default = `true`)                                                                                                                             |
| `CICD_ACCESS_TOKEN`        | The access token issued that provides permissions for remote Git operations                                                                                                                                        | Required for "extract" operation                                                                                                                        |
| `CICD_BRANCH`              | The branch that the extracted model should be committed to                                                                                                                                                         | Optional (default = `main`)                                                                                                                             |
| `CICD_PLATFORM`            | Indicates which CI/CD platform is being used, with the supported options of "gitlab", "github" or "bitbucket"                                                                                                      | Required for "extract" operation                                                                                                                        |
| `CICD_REPOSITORY_PATH`     | The project namespace with the project name included                                                                                                                                                               | Required for "extract" operation                                                                                                                        |
| `CICD_SERVER_HOST`         | The GitLab server host                                                                                                                                                                                             | Optional for "extract" operation. For on-premise GitLab, otherwise defaults to "gitlab.com"                                                             |
| `CLUSTER_HOST`             | The hostname or IP of the Camunda cluster gateway                                                                                                                                                                  | Required for "deploy" operation in Self managed environments                                                                                            |
| `CLUSTER_ID`               | The Id of the Camunda SaaS cluster                                                                                                                                                                                 | Required for "deploy" operation in SaaS environments                                                                                                    |
| `CLUSTER_PASSWORD`         | The password for basic authentication to a Self-Managed Camunda 8.8+ cluster that uses its own identity. Needs TLS on the gateway, and `CLUSTER_USERNAME`                                                          | Optional for "deploy" operation. Not with `CLUSTER_ID` or `OAUTH2_CLIENT_ID`                                                                            |
| `CLUSTER_PORT`             | The port number of the Camunda cluster gateway                                                                                                                                                                     | Optional for "deploy" operation in Self managed environments (default = `26500`)                                                                        |
| `CLUSTER_REGION`           | The region code the cluster is running in                                                                                                                                                                          | Required for "deploy" operation in SaaS environments                                                                                                    |
| `CLUSTER_USERNAME`         | The user name for basic authentication to a Self-Managed Camunda 8.8+ cluster that uses its own identity. Needs `CLUSTER_PASSWORD`                                                                                 | Optional for "deploy" operation. Not with `CLUSTER_ID` or `OAUTH2_CLIENT_ID`                                                                            |
| `COMMIT_MSG`               | The message applied to the extract commit                                                                                                                                                                          | Optional (default = `Updated by Camunda extract-deploy pipeline`)                                                                                       |
| `CONTINUE_ON_ERROR`        | Deploy the files one at a time, so that a file with errors doesn't stop the others: `true`, `1` or `yes` turn it on (see [Deploy](#deploy))                                                                        | Optional for "deploy" operation (default = off)                                                                                                         |
| `EXCLUDE`                  | [RegEx pattern](https://docs.python.org/3/howto/regex.html) of path segments to exclude from extraction (Default: `wmedIgnore`)                                                                                    | Optional for "extract" operation                                                                                                                        |
| `GIT_USER_EMAIL`           | The Git email address used for committing extracted Web Modeler files                                                                                                                                              | Required for "extract" operation                                                                                                                        |
| `GIT_USERNAME`             | The Git user name used for committing extracted Web Modeler files                                                                                                                                                  | Required for "extract" operation                                                                                                                        |
| `LOG_LEVEL`                | How much WMED logs: `CRITICAL`, `ERROR`, `WARNING`, `INFO` or `DEBUG` (see [Logging](#logging))                                                                                                                    | Optional (default = `ERROR`)                                                                                                                            |
| `NO_GIT_FETCH`             | Specify `TRUE` to skip git fetch when deploying                                                                                                                                                                    | Required when running deploy.sh in AWS CodeDeploy                                                                                                       |
| `MODEL_PATH`               | The directory that "extract" writes the extracted files to, and that "deploy" deploys from. With git, set it to a folder of its own (see [Extract](#extract))                                                      | Optional (default = `.`)                                                                                                                                |
| `PROJECT_TAG`              | The label given to the tags created and also the tag that is checked out and deployed                                                                                                                              | Required for "deploy" operation                                                                                                                         |
| `OAUTH2_AUDIENCE`          | The OAuth2 Audience                                                                                                                                                                                                | Optional, use if needed for your identity/authentication provider                                                                                       |
| `OAUTH2_CLIENT_ID`         | The OAuth2 Client Id                                                                                                                                                                                               | Required for "extract" (Web modeler read access) and "deploy" (Zeebe write access), and "deployTemplates" (Web Modeler write/update access)             |
| `OAUTH2_CLIENT_SECRET`     | The OAuth2 Client Secret                                                                                                                                                                                           | Required for "extract"  (Web modeler read access), "deploy" (Zeebe write access), and "deployTemplates" (Web Modeler write/update access)               |
| `OAUTH2_GRANT_TYPE`        | The OAuth2 Grant type                                                                                                                                                                                              | Optional, defaults to `client_credentials`, change if needed for your identity/authentication provider                                                  |
| `OAUTH2_SCOPE`             | The OAuth2 Scope                                                                                                                                                                                                   | Optional, use if needed for your identity/authentication provider                                                                                       |
| `OAUTH2_TOKEN_URL`         | The authentication endpoint URL for retrieving the OAuth2 token                                                                                                                                                    | Required for Self managed web modeler and Zeebe operations                                                                                              |
| `OAUTH_PLATFORM`           | _Deprecated:_ The OAuth2 platform in use                                                                                                                                                                           | Optional (default = KEYCLOAK, supported values: KEYCLOAK, ENTRA)                                                                                        |
| `SKIP_CI`                  | Indicates if upon commit, we do or do not want any pipelines to be executed. The options are "true" or "false"                                                                                                     | Required for "extract" operation                                                                                                                        |
| `WM_PROJECT_METADATA_FILE` | The name of the web modeller project configuration file                                                                                                                                                            | Optional for operations involving web modeler (default = `config.yml`)                                                                                  |
| `ZEEBE_CLIENT_ID`          | Deprecated: see `OAUTH2_CLIENT_ID`                                                                                                                                                                                 |                                                                                                                                                         |
| `ZEEBE_CLIENT_SECRET`      | Deprecated: see `OAUTH2_CLIENT_SECRET`                                                                                                                                                                             |                                                                                                                                                         |
| `ZEEBE_TENANT_IDS`         | A comma seperated list of the tenant id(s) to deploy to for multi-tenant environments                                                                                                                              | Optional for "deploy" operations (default no tenants)                                                                                                   |

# Using a local Zeebe docker stack for development
## Docker and hostnames
If you are running the extract/deploy app on the same host as the Zeebe docker stack (i.e. on a developer's computer)
you need to make some changes to the Docker compose file for the Zeebe stack in order for the authentication to work
between the local containers, or you will get `An error occurred while attempting to decode the Jwt: The iss claim is not valid`

Assuming that you are using the docker compose files from [this repo](https://github.com/camunda/camunda-platform); In the directory with the Camunda 8
docker-compose file you should edit the `.env` file and change the `HOST` variable from `localhost` to your hosts IP address.

The Web Modeler docker compose does not use these environment variables, so we need to update them individually.
Open the `docker-compose-web-modeler.yaml` file in a text editor and update the following environment
variable lines, replacing `localhost` in the URLs with `${HOST}` while leaving the port number intact:

- RESTAPI_OAUTH2_TOKEN_ISSUER
- RESTAPI_SERVER_URL
- SERVER_URL
- OAUTH2_TOKEN_ISSUER

Save the changes and then create the docker container as usual. You will need to use your IP address rather than
`localhost` when accessing any of the exposed services (i.e. Operate, Web Modeler etc.) but otherwise they should function as normal.

## Authentication setup

### Extraction from and Connector Template Deployment to Web Modeler
You need to create a client app and secret for the extract-deploy app to use for accessing Web Modeler.
1. Open Identity in your browser https://localhost:8084 and log in.
2. Click **Add Application**, enter a name, like `wm-extract-deploy` (use this as the Client ID), select the **M2M** radio button, and click **Add**.
3. Click on the new Application you created and make a note of the Client Secret as you will need this for the extract script.
4. Open the **Access to APIs** tab, click the **Assign Permissions** button and then select **Web Modeler API** from the dropdown. Select the read, write, and create permission checkboxes and then click the **Add** button.

### Deployment to Zeebe
You can use the standard client id: `zeebe` and client secret: `zecret`, or add 

## Building locally

`docker build -t bp3global/wm-extract-deploy .`

See [TESTING.md](https://github.com/BP3/wm-extract-deploy/wiki/Testing)

