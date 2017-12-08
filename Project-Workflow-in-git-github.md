## Initial setup

1. Fork this repository onto your own GitHub account.
2. Open Git Bash.
3. Change the current working directory to your local project. 
2. Clone the repository you have forked. 
3. Add the original repo as upstream with the following command in the terminal. 
`git remote add upstream https://github.com/chingu-voyage3/toucans-20.git`

## Workflow
The origin will have a `master` branch and a `development `branch

Run `git status` regularly to see if your local `master `is up to date. If not, follow the below steps to keep local `master` always up to date with `origin/master`. 
1.  Check out master.    
    `git checkout master`
2.  Pull the master branch from the upstream repository. 
    `git pull https://github.com/chingu-voyage3/toucans-20.gi master`
3.  Commit the merge.

Work on your feature one personal branch. You can name this anything you want. Do not work on your local master branch, because it will make it more difficult to keep your local in sync with the remote. 

To create a branch run `git checkout -b YOUR-CHOSEN-BRANCH-NAME`

When you're ready with your feature and it works on your local:
1.fetch the development branch from the origin master, 
2.Merge it into your feature branch locally. If there are conflicts, [resolve them](https://help.github.com/articles/addressing-merge-conflicts/).
3. Make sure your master is up to date, (one of the regular checks you should do it here)
4. Push local `master `and `local` feature branch into your fork
5. create a pull requst to pull onto the dev branch on the dev branch. fix issues - there whouldnt be any
6. merge into origin master. 
<<to be continued>>





 




Work in `feature` branch. When ready to merge, fetch `development` branch, merge into `feature` locally, fix conflicts locally. then pusk to the fork, and then pull request into `origin/development`

