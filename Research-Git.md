# Git
Git is a free and open source distributed version control system.

Version control or revision control is a system that records changes to a file or set of files over time so that we can recall specific versions later.

In computer software engineering, revision control is any kind of practice that tracks and provides control over changes to source code. Software developers sometimes use revision control software to maintain documentation and configuration files as well as source code.

As teams design, develop and deploy software, it is common for multiple versions of the same software to be deployed in different sites and for the software's developers to be working simultaneously on updates. Bugs or features of the software are often only present in certain versions (because of the fixing of some problems and the introduction of others as the program develops). Therefore, for the purposes of locating and fixing bugs, it is vitally important to be able to retrieve and run different versions of the software to determine in which version(s) the problem occurs. It may also be necessary to develop two versions of the software concurrently: for instance, where one version has bugs fixed, but no new features (branch), while the other version is where new features are worked on (trunk).

At the simplest level, developers could simply retain multiple copies of the different versions of the program, and label them appropriately. This simple approach has been used in many large software projects. While this method can work, it is inefficient as many near-identical copies of the program have to be maintained. This requires a lot of self-discipline on the part of developers and often leads to mistakes. Since the code base is the same, it also requires granting read-write-execute permission to a set of developers, and this adds the pressure of someone managing permissions so that the code base is not compromised, which adds more complexity. Consequently, systems to automate some or all of the revision control process have been developed. This ensures that the majority of management of version control steps is hidden behind the scenes.

Moreover, in software development, legal and business practice and other environments, it has become increasingly common for a single document or snippet of code to be edited by a team, the members of which may be geographically dispersed and may pursue different and even contrary interests. Sophisticated revision control that tracks and accounts for ownership of changes to documents and code may be extremely helpful or even indispensable in such situations.

## Frequently used Git Commands
These commands can be used in the terminal after installing Git. For details please refer to [Documentation for Git](https://git-scm.com/doc).

`$ git config --global user.name "[name]"` Sets the name you want atached to your commit transactions

`$ git config --global user.email "[email address]"` Sets the email you want atached to your commit transactions

`$ git config --global color.ui auto` Enables helpful colorization of command line output

`$ git status` Lists all new or modified files to be commited

`$ git add [file]` Snapshots the file in preparation for versioning

`$ git reset [file]` Unstages the file, but preserve its contents

`$ git diff` Shows file differences not yet staged

`$ git diff --staged` Shows file differences between staging and the last file version

`$ git commit -m "[descriptive message]"` Records file snapshots permanently in version history

`$ git branch` Lists all local branches in the current repository

`$ git branch [branch-name]` Creates a new branch

`$ git checkout [branch-name]` Switches to the specified branch and updates the working directory

`$ git merge [branch]` Combines the specified branch’s history into the current branch

`$ git branch -d [branch-name]` Deletes the specified branch

`$ git rm [file]` Deletes the file from the working directory and stages the deletion

`$ git rm --cached [file]` Removes the file from version control but preserves the file locally

`$ git mv [file-original] [file-renamed]` Changes the file name and prepares it for commit

`$ git log` Lists version history for the current branch

`$ git log --follow [file]` Lists version history for a file, including renames

`$ git diff [first-branch]...[second-branch]` Shows content differences between two branches

`$ git show [commit]` Outputs metadata and content changes of the specified commit

`$ git stash` Temporarily stores all modified tracked files

`$ git stash list` Lists all stashed changesets

`$ git stash pop` Restores the most recently stashed files

`$ git stash drop` Discards the most recently stashed changeset

`$ git fetch [bookmark]` Downloads all history from the repository bookmark

`$ git merge [bookmark]/[branch]` Combines bookmark’s branch into current local branch

`$ git push [alias] [branch]` Uploads all local branch commits to GitHub

`$ git pull` Downloads bookmark history and incorporates changes

## Resources
* [Wikipedia Version Control](https://en.wikipedia.org/wiki/Version_control)
* [Wikipedia Git](https://en.wikipedia.org/wiki/Git)
* [Microsoft's github repositories](https://microsoft.github.io/)
* [Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
* [Visual Studio Git Extension Sourcecode](https://github.com/github/VisualStudio)
* [Markdown](https://guides.github.com/features/mastering-markdown/)
* [Github Flow](https://guides.github.com/introduction/flow/)
* [Git online test](https://try.github.io/)
* [Visual Studio Git Integration](https://visualstudio.github.com/)
* [Github issues extension](https://visualstudiogallery.msdn.microsoft.com/e4ba5ebd-bcd5-4e20-8375-bb8cbdd71d7e)
* [Submodules 2](https://chrisjean.com/git-submodules-adding-using-removing-and-updating/)
* [https://git-scm.com/](https://git-scm.com/) 
* [http://staruml.io/](http://staruml.io/)
* [https://git-scm.com/book/en/v1/Git-Branching-Basic-Branching-and-Merging](https://git-scm.com/book/en/v1/Git-Branching-Basic-Branching-and-Merging)
* [https://www.codecademy.com/learn/learn-git](https://www.codecademy.com/learn/learn-git)
* [https://try.github.io/levels/1/challenges/1](https://try.github.io/levels/1/challenges/1)
* [https://guides.github.com/activities/hello-world/](https://guides.github.com/activities/hello-world/)
* [git-posh](https://github.com/dahlbyk/posh-git)
* [ignore lines](http://stackoverflow.com/questions/6557467/can-git-ignore-a-specific-line)
