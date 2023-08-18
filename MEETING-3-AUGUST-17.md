## Useful Links
https://www.mockaroo.com/
* creates mock data
https://www.varonis.com/blog/git-branching#:~:text=To%20merge%20branches%20locally%2C%20use,branch%20into%20the%20main%20branch.
* git branching
https://www.digitalocean.com/community/tutorials/how-to-create-a-pull-request-on-github
* git pull requests and further git commands
https://stackoverflow.com/questions/19085807/please-enter-a-commit-message-to-explain-why-this-merge-is-necessary-especially
*how to get out of VI (that scary screen that pops up and you can't get out of)


## Naming Convention Decision
* Going forward we will be using underscore rather than camelcase 

#### MERGING A BRANCH IN GITHUB
1) git push --set-upstream origin <branch name> (sets remote origin branch to upstream)
2) git checkout <branch name> (checkout the master branch if wanting to merge into it)
3) git merge main (put the name of the branch you want to merge into master branch)
4) git commit -m "..." (put a helpful message)
5) git push (, should push remote repo to github)
6) check github to see if it worked
7) message people to let them know they need to update their copy of the repo

#### HOW TO PULL A BRANCH FROM GITHUB TO REMOTE LOCAL REPO
1) git pull upstream master (update local repo from Github)
2) Make edits, save, git add, and git commit all in your local repo
3) git push origin master (push changes from local repo)
4) pull request ( update the local repo from your fork)

