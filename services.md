### services
* Title:	Using Docker images | GitLab
  * Url:	https://docs.gitlab.com/ee/ci/docker/using_docker_images.html#what-is-an-image

The **image** keyword is the name of the Docker image the Docker executor will run to perform the CI tasks.

By default, the **executor will only pull images from Docker Hub**, but this can be configured in the gitlab-runner/config.toml by setting the Docker pull policy to allow using local images.

The **services** keyword defines just another Docker image that is run during your job and is linked to the Docker image that the image keyword defines. This allows you to access the service image during build time.

#### Use MySQL with the Docker executor
If you are using **GitLab Runner with the Docker executor** you basically have everything set up already.

First, in your .gitlab-ci.yml add:

```
services:
  - mysql:latest

variables:
  # Configure mysql environment variables (https://hub.docker.com/r/_/mysql/)
  MYSQL_DATABASE: el_duderino
  MYSQL_ROOT_PASSWORD: mysql_strong_password
```

And then configure your application to use the database, for example:

```
Host: mysql
User: root
Password: mysql_strong_password
Database: el_duderino
```
To summarize, if you add **mysql as service to your application**, the image will then be used to create a container that is linked to the job container.

The service container for **MySQL will be accessible under the hostname mysql**. So, in order to access your database service you have to connect to the host named mysql instead of a socket or localhost. 

Let’s say that you need a **Wordpress instance** to test some API integration with your application.

You can then use for example the tutum/wordpress image in your .gitlab-ci.yml:
```
services:
- tutum/wordpress:latest
```
**If you don’t specify a service alias**, when the job is run, tutum/wordpress will be started and you will have access to it from your build container under two hostnames to choose from:

* tutum-wordpress
* tutum__wordpress

* Title:	Using Docker images | GitLab
  * Url:	https://docs.gitlab.com/ee/ci/docker/using_docker_images.html#define-image-and-services-from-gitlab-ciyml


You can simply define an **image that will be used for all jobs** and a **list of services that you want to use during build time**:

```
image: ruby:2.2

services:
  - postgres:9.3

before_script:
  - bundle install

test:
  script:
  - bundle exec rake spec
```