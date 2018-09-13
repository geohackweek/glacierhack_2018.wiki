## Git commands

1. Adding a file in git

    `git add my_file.txt`

   _OR_

   Adding all changed files of a local repository for a commit

    `git add .` _or_ `git add --all`

   The dot ('.') stands for adding every file and folder under the current directory.

2. Commit a change

    `git commit -m "My commit message for the change"`

3. Pull changes from the master branch on github.com

    `git pull`

4. Push changes to the master branch on github.com

    `git push`

5. Adding a named 'upstream' from a forked repository (only need to do this once)

    `git remote add upstream https://github.com/geohackweek/glacierhack_2018`

6. Pull latest changes from 'upstream'

    `git fetch upstream`

7. Adding changes from 'upstream' to your fork

    `git merge upstream/master`

    Quit the `vim` editor by first hitting the 'esc' key and then type: `:wq`

8. Add the change to your fork on GitHub
    
    `git push`

9. From your GitHub fork, click "New Pull Request" and initiate a pull request for upstream repo so others can integrate your change.

**Change default editor**

    `git config --global core.editor vim`

## Links

* [Git cheatsheet from GitHub](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)



