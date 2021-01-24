Originaly from [Data4Democracy](https://github.com/Data4Democracy/github-playground).

### Give it a try
* [Fork](https://help.github.com/articles/fork-a-repo/) the repo (this step is optional if you have have "contributor" access to the repo).
* [Clone](https://help.github.com/articles/cloning-a-repository/) from your command line `git clone https://github.com/youruserID/github-playground.git`. 
* Move to main directory `cd git-playground`
* Check your status `git status` Should see "On Branch Master" "Your branch is up-to-date with 'origin/master'"
* Create and checkout a branch to work from: `git checkout -b <branch_name>` EX: `git checkout -b training-branch` You can see all branches by typing `git branch`. Note: we are using training-branch in this example but by the time you follow these instructions someone may have already created `training-branch` you should create a unique branch.
* Read about git [branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging).
* Make a change to an existing file or create a new file and save.
* Check status of your change with `git status`. Your file should show up under "Untracked Files".
* Add file to changes `git add <filename>` or `git add .` (adds all untracked files -- CAREFUL use with caution) EX: `git add hello.js`
* See exactly what [changes](https://git-scm.com/docs/git-diff) are staged `git diff --cached` (or `git diff` if files are not yet staged).
* Commit your changes `git commit -m "Hey this is my first commit"` [Read](http://chris.beams.io/posts/git-commit/) about how to write good commit messages.
* Check your [remote](https://help.github.com/articles/adding-a-remote/) `git remote -v` (if you started by cloning a repo from GitHub origin should already be set)
* [Push](https://help.github.com/articles/pushing-to-a-remote/) your changes to the remote server by typing `git push <remote-name> <your-branch>` EX: `git push origin training-branch`
* Open the repo in GitHub and select your [branch](https://help.github.com/articles/viewing-branches-in-your-repository/).
* You should see [compare and pull request](https://help.github.com/articles/about-pull-requests/). This will bring up a summary of your changes and show you what branch you are merging.
* Edit your message and click submit. Now you should see your pull request show up in the pull requests tab!
* In a real project your PR may be discussed and reviewed. Stakeholders may suggest changes or updates and (hopefully) eventually your code will be merged!
  * If you need to make changes to the code in your PR you can make the changes
  * `git diff` to check your changes
  * `git add hello.js` to stage your changes
  * `git commit -m "More formal greeting"`
  * Do another `git push origin <branch>` and changes show automatically show up in the PR (No need to open another PR).

### Maintaining Your Fork Up-to-Date with the Project Branch
After your commit has been merged, you may want to maintain your local fork up to date:

* Add the project branch as an [upstream repository](https://help.github.com/articles/configuring-a-remote-for-a-fork/) i.e. `git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git`
* Fetch the master branch from upstream `git fetch upstream`
* Checkout your fork's local master branch `git checkout master`
* Merge the upstream/master `git merge upstream/master`
* At this point you can always delete your local branch that you created (if you no longer need it) i.e. `git branch -d training-branch`
* To ensure that your fork on GitHub is also up-to-date you can do `git push origin master`

This only scratches the surface of what is possible with git and GitHub. Feel free continue to use this repo when you need to test out (or document for others!) more complicated workflow.

### Additional resources
* Try GitHub [desktop](https://desktop.github.com/) client if you prefer to work with GUI
* Created by Code School: [TryGit](https://try.github.io/levels/1/challenges/1) teaches you how to use Git in 15 minutes
* Lifesaving advice from [ohshitgit](http://ohshitgit.com/)
* Udacity [course](https://www.udacity.com/course/how-to-use-git-and-github--ud775)
* [Learn Version Control with Tower](https://www.git-tower.com/learn/git/videos/) (videos)
* [Comparing Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows) for learning how the Forking Workflow works