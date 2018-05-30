Review [git featrue-branch-workflow.](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

First fork the Commodity-Dashboard repo.

***
Clone  the repo from your github

`git clone https://github.com/<your_username>/Commodity-Dashboard.git`

**MAKE A COPY AND WORK ON THAT**

***
Make a new branch for the feature you're working on

`git checkout -b <feature_name>`

***

Add remote upstream so that you can pull the Development branch from upstream

`git remote add upstream https://github.com/anpanmaniacs/Commodity-Dashboard.git`

***
**PULL THE LATEST VERSION BEFORE MAKING CHANGES IN YOUR LOCAL REPOSITORY**

`git pull upstream Development`

***

**COPY YOUR CHANGES FROM YOUR WORKSPACE INTO YOUR LOCAL REPOSITORY**

Push your changes to your github
_note: the first time you will have to set upstream for push, it'll give you directions_
```
git add .
git commit -m "<DESCRIPTION_OF_UPDATE>"
git push   
```

*** 
**Make a pull request**