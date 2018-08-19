### Tell git who you are
    git config --global user.name "name"

### start empty repo
    git init

### start empty repo
    git clone https://github.com/saiparth/MyApi.git

### Create Branch where -b stands for create new branch
    git checkout -b Demo

### Check the changes
    git status

### Add the files you wanna commit
    git add UnitTestProject/UnitTestProject/UnitTest1.cs

### Commit you changes to master
    git commit -m "demo"

### Push to origin
   git push origin Demo
   here Demo is branch name

### Rename your local branch.
    If you are on the branch you want to rename:
    git branch -m new-name

    If you are on a different branch:
    git branch -m old-name new-name
### Delete the old-name remote branch and push the new-name local branch.
    git push origin :old-name new-name
    Reset the upstream branch for the new-name local branch.

### Switch to the branch and then:
    git push origin -u new-name
