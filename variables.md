### Title:	GitLab CI/CD Variables | GitLab
  * Url:	https://docs.gitlab.com/ee/ci/variables/README.html#variables

![](https://docs.gitlab.com/ee/ci/variables/img/variables.png)

* Title:	Configuration of your jobs with .gitlab-ci.yml | GitLab
  * Url:	https://docs.gitlab.com/ee/ci/yaml/#variables

GitLab CI/CD allows you to define variables inside .gitlab-ci.yml that are **then passed in the job environment**. They can be set **globally and per-job**. When the variables keyword is used on a **job level**, it **overrides the global** YAML variables and predefined ones.

They are stored in the Git repository and are meant to store **non-sensitive project configuration**, for example:

```
variables:
  DATABASE_URL: "postgres://postgres@postgres/my_database"
```

These variables can be later used in all executed commands and scripts. The YAML-defined variables are also set to all created service containers, thus allowing to fine tune them.

Except for the user defined variables, there are also the ones **set up by the Runner itself**. One example would be **CI_COMMIT_REF_NAME** which has the value of the branch or tag name for which project is built. Apart from the variables you can set in .gitlab-ci.yml, there are also the so called Variables which can be set in GitLab’s UI.

### Using the CI variables in your job scripts
* Title:	GitLab CI/CD Variables | GitLab
  * Url:	https://docs.gitlab.com/ee/ci/variables/README.html#using-the-ci-variables-in-your-job-scripts

To access environment variables in bash, prefix the variable name with ($):

```
job_name:
  script:
    - echo $CI_JOB_ID
```

#### Example values

```
export CI_JOB_ID="50"
export CI_COMMIT_SHA="1ecfd275763eff1d6b4844ea3168962458c9f27a"
export CI_COMMIT_SHORT_SHA="1ecfd275"
export CI_COMMIT_REF_NAME="master"
export CI_REPOSITORY_URL="https://gitlab-ci-token:abcde-1234ABCD5678ef@example.com/gitlab-org/gitlab-ce.git"
export CI_COMMIT_TAG="1.0.0"
export CI_JOB_NAME="spec:other"
export CI_JOB_STAGE="test"
export CI_JOB_MANUAL="true"
export CI_JOB_TRIGGERED="true"
export CI_JOB_TOKEN="abcde-1234ABCD5678ef"
export CI_PIPELINE_ID="1000"
export CI_PIPELINE_IID="10"
export CI_PROJECT_ID="34"
export CI_PROJECT_DIR="/builds/gitlab-org/gitlab-ce"
export CI_PROJECT_NAME="gitlab-ce"
export CI_PROJECT_NAMESPACE="gitlab-org"
export CI_PROJECT_PATH="gitlab-org/gitlab-ce"
export CI_PROJECT_URL="https://example.com/gitlab-org/gitlab-ce"
export CI_REGISTRY="registry.example.com"
export CI_REGISTRY_IMAGE="registry.example.com/gitlab-org/gitlab-ce"
export CI_RUNNER_ID="10"
export CI_RUNNER_DESCRIPTION="my runner"
export CI_RUNNER_TAGS="docker, linux"
export CI_SERVER="yes"
export CI_SERVER_NAME="GitLab"
export CI_SERVER_REVISION="70606bf"
export CI_SERVER_VERSION="8.9.0"
export CI_SERVER_VERSION_MAJOR="8"
export CI_SERVER_VERSION_MINOR="9"
export CI_SERVER_VERSION_PATCH="0"
export GITLAB_USER_ID="42"
export GITLAB_USER_EMAIL="user@example.com"
export CI_REGISTRY_USER="gitlab-ci-token"
export CI_REGISTRY_PASSWORD="longalfanumstring"
```