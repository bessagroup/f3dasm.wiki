## Why should you use version control?
There are lots of reasons to use version control
1.  Version control allows multiple developers to _work_ on the same codebase simultaneously without conflicts
> Put emphasis on the word _work_, as code is constantly under development, it makes sure that you are using the right version of the code and can develop new things taking into accoun that others are also working on it.
2.  It allows developers to easily roll back to previous versions of the code in case of bugs or mistakes.
> This argument puts some reassurance on quality on your code or the code you are working with.
3.  It facilitates collaboration and communication among team members by keeping track of changes and progress.
> Besides understanding the content of the project you are able to understand and facilitate the low-level facets of your colleague's work.
4.  It enables easy sharing and distribution of code through remote repositories like GitHub.

But I think that one reason is the most important: it provides structure and organization to the development process. With so many lines of code, it can be challenging to understand what everyone is working on, but version control allows for clear tracking of changes and progress.

### Frequently asked questions

#### Q) But I can just copy some code locally and work from there?
A) This is bad practice, as you will create a **new, altered copy** of another codebase, creating two versions that are not linked to each other. This basically doubles the amount of codelines and there is no easy way of checking if things have changed. When you want to merge the two versions , this will take significantly more time than using proper version control. Lastly, you will lose track of the changes that the other person makes, an this reduces the understanding of each others work.

#### Q) But I'm just working on my own, why should I bother?
A) Because if you are stuck on something, chances are that someone came across something similar already and can help you fix things right away. Most people from our group are working with Python and more or less the same packages (`tensorflow`, `pytorch` etc.), so there is a lot of overlap. But this only works of your code is well-maintained, easy to understand and enables easy reviewing. Good version control is in the heart of this.

Think about it from a peer review standpoint: there is a proper way of giving feedback to scientific papers or presentations and this has probably helped you tremendously through your career. Why shouldn't you want to open up the opportunity to have same with code?

#### Q) Okay, but does that mean that we all have to work on one big codebase?
A) No, because we are not all working on the same project. Try to find overlap in your work and work from multiple repositories. The collaborative effort of using code from different remote repositories that are properly version controlled will be most effective.

## What is Git
-   Git is a version control system: it can **record/save snapshots** and track the content of a folder as it changes over time.
-   Every time we **commit** a snapshot, Git records a snapshot of the **entire project**, saves it, and assigns it a version.
-   These snapshots are kept inside a sub-folder called `.git`.
	-   If we remove `.git`, we remove the repository and history (but keep the working directory!).
-   Git doesn’t do anything unless you ask it to (it does not record anything automatically).
-   Multiple interfaces to Git exist (command line, [graphical interfaces](https://desktop.github.com/), [web interfaces](https://github.com/)).

## What is GitHub
[GitHub](https://github.com/) is a online web-interface of git. It stores git repositories in the cloud and provides a graphial interface.

## Basic commands
We will quickly go over some basic commands of git: **add**, **commit**, **push** and **pull**.

### Add
-   Git takes snapshots only if we request it.
-   We will record changes always in two steps: add and commit

Adding files stages the files for the commit. You might want to add only certain changed files to the next snapshot.
```console
$ git add file.txt anotherfile.txt
```

### Commit
Take a snapshot of the entire repository and save it under a 'commit'.

```console
$ git commit -m "Added this functionality or solved this bug"
```

![stage and  commit git](https://coderefinery.github.io/git-intro/_images/git_stage_commit.svg)
_source: [CodeRefinery: recording snapshots](https://coderefinery.github.io/git-intro/basics/#recording-a-snapshot-with-git)_

It is recommended to divide the changes into small commits, instead of committing all the modified files at once. This way, it makes it easier to review and understand the changes made. Grouping the changes in this way also makes the commit history more organized and readable.

### Push
Git can be executed entire offline, but in order to share your commits online you need to 'push' it to a remote repository.

`git push` is a command that is used to upload local commits to a remote repository. It is used to update the remote repository with the commits that have been made locally. The basic syntax of the command is:
```
git push <remote> <branch>
```

Here, "remote" is the name of the remote repository and "branch" is the name of the branch that you want to push.

### Pull
`git pull` is a command that is used to download and merge changes from a remote repository to a local repository. The basic syntax of the command is :
```
git pull <remote> <branch>
``` 

The `git pull` command is useful when you are working on a project with other people and you want to ensure that your local copy of the code is up to date with the latest changes that have been made by other collaborators.

## Branching
Software development is often not linear:

-   We typically need at least one version of the code to “work” (to compile, to give expected results, …).    
-   At the same time we work on new features, often several features concurrently. Often they are unfinished.    
-   We need to be able to separate different lines of work really well.

The strength of version control is that it permits the researcher to **isolate different tracks of work**, which can later be merged to create a composite version that contains all changes.

A group of commits that create a single narrative are called a **branch**. There are different branching strategies, but it is useful to think that a branch tells the story of a feature, e.g. “fast sequence extraction” or “Python interface” or “fixing bug in matrix inversion algorithm”.

![Git branching visualization](https://coderefinery.github.io/git-intro/_images/octopus.jpeg)
_image source: [Twitter](https://coderefinery.github.io/git-intro/_images/octopus.jpeg)_



### Checkout
You can split exisiting branches onto a new branches by creating a new branch with the following command:
```
git branch <branch-name>
```
This will create a copy of the new branch you are currently on and will name it as requested. If you want to switch to the new branch after creating it, you can use the command:
```
git checkout <branch-name>
```

### Merge
You can merge the changes of a branch with another branch by executing the following command:
```
git merge <branch-name>
```
When you run the command, Git will automatically try to merge the changes from the specified branch into the branch that you are currently on. If there are no conflicts, the merge will be successful and the changes from the other branch will be included in the current branch.

### Conflicts
A merge conflict occurs when Git is unable to automatically merge changes from two branches because the same lines of code have been modified in both branches.

When a merge conflict occurs, Git will mark the conflicting lines of code in the affected files with special markers, such as ``<<<<<<<``, ``=======``, and ``>>>>>>>``. These markers indicate which changes are from the current branch, and which are from the branch being merged.

To resolve a merge conflict, you will need to manually edit the files and decide which changes to keep and which to discard. Once you have resolved the conflicts, you will need to commit the changes, and the merge will be completed.

## Pull requests
When working on a collaborative codebase, it's important to ensure that your changes do not accidently negatively impact the work of others. A good way to accomplish this is to submit a pull request (PR) instead of directly merging your feature branch into a main or development branch.

A pull request (PR) is a feature from GitHub that allows users to submit changes to a project that they would like to be considered for inclusion into another branch. It is a way for developers to collaborate and contribute to a project.

When a user creates a pull request, they are proposing changes to the codebase and asking the project maintainers and developers to review and merge the changes into the main branch. The maintainers can then review the changes, discuss them with the contributor, and either merge the changes or request additional changes before merging.

Pull requests can be a useful tool for code review, testing, and collaboration on open-source projects. They can also be used to submit bug fixes, propose new features, or make other changes to the codebase. For `f3dasm`, a PR is required and certain (automatic) [[Pull request checks]] are done before merging. 

## Sources
* A prerequisite to work with `f3dasm` is some knowledge about git. Please read the
* first 3 chapters of [this book](https://git-scm.com/book/en/v2)!
* [CodeRefinery: recording snapshots](https://coderefinery.github.io/git-intro/basics/#recording-a-snapshot-with-git)
* [Coderefinery: branches](https://coderefinery.github.io/git-intro/branches/)