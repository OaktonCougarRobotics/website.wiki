# Open a Terminal Window

## Windows

Type 'cmd' in the command bar to open the Command Prompt.  Then you will have to change directories to where you downloaded the 'website' folder. For example, if you put it in Downloads/website, then type 'cd Downloads\website' and hit Enter.

# Git Hints

## Checkout a new branch
```
git checkout -b aNewBranchName
```
## Add all modified files to staging
```
git add -u
```
## Add specific file to staging
```
git add <filename>
```
## Commit files
```
git commit
```
## Push branch 
```
git push origin aNewBranchName
```
## Merge a custom branch to master
```
git checkout master
git pull origin aNewBranchName
git push origin master
```