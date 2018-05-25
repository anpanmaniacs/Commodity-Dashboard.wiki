Review [git featrue-branch-workflow.](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

First fork the Commodity-Dashboard repo.

***
Clone  the repo from your github

`git clone https://github.com/<your_username>/Commodity-Dashboard.git`

***
Make a new branch for the feature you're working on

`git checkout -b <feature_name>`

***

Add remote upstream so that you can pull the Development branch from upstream

`git remote add upstream https://github.com/anpanmaniacs/Commodity-Dashboard.git`

***
To pull our project into your workspace

`git pull upstream Development`