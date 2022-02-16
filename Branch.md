# Branch hierarchy and cie

## Our choice

We choose to use git with a mix of GitFlow workflow and Github pull request. 

We take the the feature, bugfix, hotfix utilization idea of git flow to merge it will pull request.

![workflow](./pictures/beautiful-gitflow-workflow-diagram.png)

We don't implement yet the release part but, we will certainly integrate it later during the project.

## Why we choose this ?

GitFlow is know by the members of our teams and start to be correctly uses by everyone. 

This was only the first one coming in our mind and a tool we already know well.

We just add to this a specifics feature of github, the Pull Request. 

It will help to maintain a good quality of code, execute CI and share code with others team members with the help of reviews.

To enforce the utilization of pull request the branches `main` and `develop` are secured with a condition who will let merge code only from reviewed pull request.

We choose theses solutions mainly because it's already pretty well pack into Github.

## Others existing solutions

### Github Flow

More simple everything on master in deployable, new branch = new something with a descriptive name and when you well your code can go in prod BAM pull request with a review. And when the review in accepted BIM merge into master.

![github_flow](./pictures/GitHub-Flow.png)

#### Pros

- Simple
- friendly for CI / CD
- Work well when only 1 version online

#### Cons

- Master can be a piece of junk really fast
- Not good for multi-versions deployment


### Gitlab Workflow

Based on [Feature-driven development (FDD)](https://en.wikipedia.org/wiki/Feature-driven_development)

Similar to Github Flow but with staging and production 

#### Pros

- Define how to do CI/CD
  ![gitlab-flow](/pictures/gitlab_workflow_example_11_9.png)
- Git history cleaner
- Adapt for single version project

#### Cons

- Complexity
- Same complexity with multiple version has git flow

### One Flow

Like GitFlow without develop

![one_flow](pictures/OneFlow_Example.png)

#### Pros

- Clean git history
- Flexible
- Single version only

#### Cons

- Not recommended with CI / CD
- Not adapted for single version

## Wiki

YoLo ? i guess.

## Sources

[4 branching workflows for Git](https://medium.com/@patrickporto/4-branching-workflows-for-git-30d0aaee7bf)

