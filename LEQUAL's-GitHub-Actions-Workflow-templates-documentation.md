# Docker Continuous Integration and Continuous Delivery Workflow templates

These templates were made to be used in projects managed with Gitflow
with the little difference that the release branches are not used
since the releases are automated.

It is also advised to select the "develop" branch as the default branch
so that issues merged into "develop" are closed automatically.
It may also be interesting to protect the master branch so that
only GitHub Actions can commit on it and tag it.

![](img/diagram.svg)

_Blue blocks are automated tasks._

At the top of this diagram, we see all the steps from the creation of an
issue to the merge of a pull request.
When someone finds a bug or thinks of a new feature, (s)he opens an issue.
The contributors of the projects then discuss on the newly created issue.
If the bug is really a bug or if the feature is interesting, a branch
to fix the bug or implement the feature is created.
A pull request of this branch is also created.
Commits are pushed to GitHub and contributors get to see the modifications.
As soon as the code is pushed to GitHub, the CI workflow is triggered.
It automatically builds, lints and tests the image.
At the same time, contributors can review the code and see the results
of the CI (directly on the PR page).
After some iterations of the commit/review loop, contributors agree
on the completeness of the PR and, if the CI workflow pass, they can
merge the branch into "develop".

Using the CI workflow enables the docker image to be tested each time
some code is published on GitHub to detect problems as early as possible.
Moreover, the Dockerfile and the workflows themselves are linted with
hadolint and yamllint to improve their quality.

At the bottom, of the diagram, we see the steps to release a new version
of the image.
It starts by the creation of a milestone followed by the selection of the
issues to treat and their labellisation.
The milestone title must match the regex '^v\[0-9\]+.\[0-9\]+.\[0-9\]+$'.
Putting the right label on the issues is important for changelog generation.
A closed issue labeled "bug" will appear under the "Fixed bugs" section.
A closed issue labeled "enhancement" will appear under the "Implemented
enhancements" section.
Contributors implement the issues (see the first diagram).
Once the last issue of the milestone is closed, the CD workflow is triggered.
This workflow starts by merging the "develop" branch that contains all
the newly implemented features and bug fixes, into master.
It then tags master with the name of the milestone (the new version).
The docker image is built and pushed to Docker Hub.
A changelog is generated with [this tool](https://github.com/github-changelog-generator/github-changelog-generator)
and used as the body of the GitHub Release that is then created for the release.
Finally, the milestone is closed and the CD workflow ends.

## Docker CI workflow template

Name: Docker image Continuous Integration Workflow

This workflow builds a docker image each time
commits are pushed to GitHub or a pull request is opened.
It also runs a container of this image to test it.
Moreover, the hadolint linter is run on the Dockerfile and
the yamllint linter is run on the whole project.

### How to use and tailor the template to your project

1. On GitHub click on the "Actions" tab of the home page of your project
and click "Set up this workflow" or copy this workflow template in
".github/workflows/" in your project
2. Tailor it to your project
    1. Give custom values to the environment variables
    2. Modify the job that tests the Docker image
    3. Set the location of the yamllint config file in the "lint-YAML"
    job or remove this job if it is not necessary
3. Commit and push to GitHub
4. Watch live logs

## Docker CD Workflow template

Name: Docker image Continuous Delivery to Docker Hub Workflow

This workflow is triggered each time all issues
linked to a milestone which title matches
the pattern 'v\[0-9\]+.\[0-9\]+.\[0-9\]+' are closed.
It then merges the develop branch into the master branch
and tags the master branch with the title of the milestone.
After, it builds a docker image and pushes the image
to DockerHub.
The image is tagged both with 'latest' and the milestone title.
Finally, it creates a new Release on GitHub where it writes an
automatically generated changelog.
It also close the milestone (which is 100% completed).

### How to use and tailor the template to your project

1. Go to: GitHub project's page > Settings tab > Secrets > Add a new secret
2. Add 2 secrets named "DOCKERHUB_USERNAME" and "DOCKERHUB_PASSWORD"
3. On GitHub click on the "Actions" tab of the home page of your project
and click "Set up this workflow" or copy this workflow template in
".github/workflows/" in your project
4. Tailor it to your project
    1. Give custom values to the environment variables
    2. Change the releases titles by changing the value of "release_name"
    of the job "Create GitHub Release"
5. Commit and push to GitHub
6. Watch live logs

Recommended YAML lint configuration
```yml
---
extends: default

rules:
  line-length:
    max: 80
    level: warning
  truthy: disable
```
To use it, create a file named ".yamllint.yml" at the root of the project
and paste the above content in it.
