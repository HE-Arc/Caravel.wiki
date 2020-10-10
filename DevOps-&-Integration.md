# Caravel DevOps
One of the student of this project has an active devops P3 project, and is using this project as a test of his (in)capacity in all forms of github automation.\
All the automation scripts are done using github actions. Although it runs on linux, wich is not as superior as windows OS-wise, github actions are a very effective and efficient ways of automating the boring tasks.

## Create Issue Branch (CIB)
Although GitHub is dominating in the open source software paradigm, gitlab has a lot to offer. Especially, it has a lot of project management and gestion features that are sometimes lacking in github.\
One of these well-liked gitlab features is related to the git workflow that we employ in this repository.\
This workflow is very simple : 

[[image/gitflow]]

Where feature is a branch corresponding to an issue in the git. This workflow is very convenient because it fits very well with a good work package schema defining in detail the jobs to do as issues to create at the start of the project.\
Each feature is a branch that directly corresponds to its issue in github, said issue describing a unit of work to be done by the dev team.\
To use this workflow at its full capacity, the work units should be as atomic and coherent as possible.\
\
But in gitHub, there is no way to easily create and link a branch from an issue. Thath's where [Create Issue Branch (CIB)](https://github.com/marketplace/actions/create-issue-branch) comes into place !\
CIB is a module to add to a repository, via app or via an action (.yml). We took the second option, as we like to have our actions as close to the code as possible.\
CIB offers the possibility of simply commenting an issue with "/cib". It then creates the branch corresponding to the issue.
\

## Continus Integration (CI)
Talk about CaravelCI

## Continuous Delivery (CD)
To be done once the servers are assigned