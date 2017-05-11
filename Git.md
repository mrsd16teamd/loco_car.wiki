Git is source code control that allows us to back up our software on remote repositories. Take the time to learn and master Git, you won't regret it!

_Helpful references_
* Learn git in 20 minutes: https://www.youtube.com/watch?v=Y9XZQO1n_7c 
* Tutorial: https://www.atlassian.com/git/tutorials/comparing-workflows/ 
* In-depth explanation: https://codewords.recurse.com/issues/two/git-from-the-inside-out 
* List of commands: https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html 
* Guidelines for writing useful commit messages: http://chris.beams.io/posts/git-commit/
* Setting up git: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup
* Starting a new repo: http://kbroman.org/github_tutorial/pages/init.html

_Troubleshooting_
* Broken .git objects: http://stackoverflow.com/questions/11706215/how-to-fix-git-error-object-file-is-empty
* SSH authentication (so you don't have to type in username, password each time): 
     * https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/
     * http://stackoverflow.com/questions/11200237/how-do-i-get-git-to-default-to-ssh-and-not-https-for-new-repositories

_General workflow (w/ git cola)_
Git cola is a GUI that lets you see diffs, status of files, and enter commit messages. It's useful if you're new to git and/or want to read through diffs quickly. 'sudo apt-get git-cola' to install. 
* Make some changes in repo directory
* `git cola` to see all changes, review and double click changes that you want to commit
* Enter commit message (should reflect main idea of changes that were made), hit commit
* `git push` to push to remote repo

_Workflow with only terminal: replace steps 3 and 4 with:_

`git status` to check changed/added files, `git add [filename]` or `git add .`  to stage files, `git commit -m ‘[commit message’` to commit


**Commonly used commands**  
* `git clone [repo url]` : download repo contents to local machine
* `git checkout -b [branch name]` : Make new branch (usually for testing features)
* `git checkout [branch name]` : Ex. git checkout master 
     * Switch branches. Usually git doesn’t let you do this if you have uncommitted changes 
* `git status` : check status of current repo
* `git branch -d [branch name]` : delete branch locally
* `git merge [branch1]` : merges branch1 into current branch
* `gitk` : show history of commits, branches (if you don't have this, sudo apt-get install gitk)

-------
There is a loco-car repo for all the source code on our onboard computers. 
To clone loco-car: git clone [loco-car.git] src 
