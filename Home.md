### stages

* Title:	Configuration of your jobs with .gitlab-ci.yml | GitLab
  * Url:	https://docs.gitlab.com/ee/ci/yaml/README.html#stages

stages is used to define stages that can be used by jobs and is defined globally.

The specification of stages allows for having flexible multi stage pipelines. The ordering of elements in stages defines the ordering of jobs’ execution:

* Jobs of the same stage are run in parallel.
* Jobs of the next stage are run after the jobs from the previous stage complete successfully.

Let’s consider the following example, which defines 3 stages:
```
stages:
  - build
  - test
  - deploy
```

1. First, all jobs of **build are executed in parallel**.
1. If all jobs of build succeed, the **test jobs are executed in parallel**.
1. If all jobs of test succeed, the **deploy jobs are executed in parallel**.
1. If all jobs of deploy succeed, the commit is marked as passed.
1. If any of the previous jobs fails, the commit is marked as failed and no jobs of further stage are executed.


***
* https://about.gitlab.com/
* https://docs.gitlab.com/ee/README.html
***
![](https://i.imgur.com/DxNmJWw.png)
***
