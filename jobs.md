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

![](https://i.imgur.com/MjFwbfD.png)