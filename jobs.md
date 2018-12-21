***
* https://docs.gitlab.com/ee/ci/yaml/README.html#jobs
***
# Reserved Keywords
Each job must have a unique name, but there are a few reserved keywords that cannot be used as job names:

1. image
1. services
1. stages
1. types
1. before_script
1. after_script
1. variables
1. cache

***
A job is defined by a list of parameters that define the job behavior: 

![](https://i.imgur.com/ys55Jy7.png)
***
### Skipping jobs
If your commit message contains `[ci skip]` or `[skip ci]`, using any capitalization, the commit will be created but the pipeline will be **skipped**.

### only and except 
Url:	https://docs.gitlab.com/ee/ci/yaml/README.html#only-and-except-simplified

only and except are two parameters that set a job policy to limit when jobs are created:

1. **only** defines the names of branches and tags for which the job will run.
1. **except** defines the names of branches and tags for which the job will not run.

There are a few rules that apply to the usage of job policy:

* only and except are inclusive. If both only and except are defined in a job specification, **the ref is filtered by only and except**.
* only and except allow the use of **regular expressions** (using Ruby regexp syntax).
* only and except allow to specify a repository path to filter jobs for forks.

In addition, only and except allow the use of special keywords:

![](https://i.imgur.com/MjFwbfD.png)

In the example below, job will run **only for refs that start with issue-**, whereas **all branches will be skipped**:
```
job:
  # use regexp
  only:
    - /^issue-.*$/
  # use special keyword
  except:
    - branches
```
In this example, job will run only for refs that are tagged, or if a build is explicitly requested via an API trigger or a Pipeline Schedule:
```
job:
  # use special keywords
  only:
    - tags
    - triggers
    - schedules
```