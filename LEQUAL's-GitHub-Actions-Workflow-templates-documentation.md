# Continuous Integration and Continuous Delivery Workflow templates

Coming soon: diagram from issue opening to publication of a new image on Docker Hub.

## CI workflow template

Name: Docker image Continuous Integration Workflow

This workflow builds a docker image each time
commits are pushed to GitHub or a pull request is opened.
It also runs a container of this image to test it.
Moreover, the hadolint linter is run on the Dockerfile and
the yamllint linter is run on the whole project.

### How to use and tailor the template to your project

1. On GitHub click on the "Actions" tab of the home page of your project and click "Set up this workflow" or
copy this workflow template in ".github/workflows/" in your project
2. Tailor it to your project
    1. Give custom values to the environment variables
    2. Modify the job that tests the Docker image
    3. Set the location of the yamllint config file in the "lint-YAML" job or remove this job if it is not necessary
3. Commit and push to GitHub
4. Watch live logs

## CD Workflow template

Name: Docker image Continuous Delivery to Docker Hub Workflow

This workflow builds a docker image each time
a tag with the pattern 'v[0-9]+\.[0-9]+\.[0-9]+'
is pushed to GitHub.
It then pushes the image to DockerHub and create
a new Release on GitHub where it writes an
automatically generated changelog.
The image is tagged both with the tag value and 'latest'.

### How to use and tailor the template to your project

1. Go to: GitHub project's page > Settings tab > Secrets > Add a new secret
2. Add 2 secrets named "DOCKERHUB_USERNAME" and "DOCKERHUB_PASSWORD"
3. On GitHub click on the "Actions" tab of the home page of your project and click "Set up this workflow" or
copy this workflow template in ".github/workflows/" in your project
4. Tailor it to your project
    1. Give custom values to the environment variables
    2. Change the releases titles by changing the value of "release_name" of the job "Create GitHub Release"
5. Commit and push to GitHub
6. Watch live logs

Recommended ".yamllint.yml" (at the root of the project)
```yml
---
extends: default

rules:
  line-length:
    max: 80
    level: warning
  truthy: disable
```
