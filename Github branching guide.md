really good resource: [CodeRefinery git-intro](https://coderefinery.github.io/git-intro/)

## What is Git
-   Git is a version control system: it can **record/save snapshots** and track the content of a folder as it changes over time.
-   Every time we **commit** a snapshot, Git records a snapshot of the **entire project**, saves it, and assigns it a version.
-   These snapshots are kept inside a sub-folder called `.git`.
	-   If we remove `.git`, we remove the repository and history (but keep the working directory!).
-   `.git` uses relative paths - you can move the whole thing somewhere else and it will still work
-   Git doesn’t do anything unless you ask it to (it does not record anything automatically).
-   Multiple interfaces to Git exist (command line, [graphical interfaces](https://desktop.github.com/), [web interfaces](https://github.com/)).

## What is GitHub
GitHub is a online web-interface of git. It stores git repositories in the cloud and provides a graphial interface.

## Recording a snapshot with Git (add and commit)

-   Git takes snapshots only if we request it.
-   We will record changes always in two steps:

#### Add
Adding files stages the files for the commit. You might want to add only certain changed files to the next snapshot
```console
$ git add file.txt anotherfile.txt
```
#### Commit
Take a snapshot of the entire repository and save it under a 'commit'.

```console
$ git commit -m "Added this functionality or solved this bug"
```

![stage and  commit git](https://coderefinery.github.io/git-intro/_images/git_stage_commit.svg)
_source: [CodeRefinery: recording snapshots](https://coderefinery.github.io/git-intro/basics/#recording-a-snapshot-with-git)_

## Branching
Software development is often not linear:

-   We typically need at least one version of the code to “work” (to compile, to give expected results, …).    
-   At the same time we work on new features, often several features concurrently. Often they are unfinished.    
-   We need to be able to separate different lines of work really well.

The strength of version control is that it permits the researcher to **isolate different tracks of work**, which can later be merged to create a composite version that contains all changes.

A group of commits that create a single narrative are called a **branch**. There are different branching strategies, but it is useful to think that a branch tells the story of a feature, e.g. “fast sequence extraction” or “Python interface” or “fixing bug in matrix inversion algorithm”.

![Git branching visualization](https://coderefinery.github.io/git-intro/_images/octopus.jpeg)
_image source: [Twitter](https://coderefinery.github.io/git-intro/_images/octopus.jpeg)_

_source: [Coderefinery: branches](https://coderefinery.github.io/git-intro/branches/)_

## Recommended branching strategy

![[img/gitbranching.png]]
Each of the open circles is a commit.

In the above image, there are 3 type of branches:  
* the main branch (`main`); the stable version of the software. Each commit is labeled with a version  (e.g. `v1.0`)
* pull-request branches (  `pr/v2.0` and `pr/v3.0`); the development branch for the target version
* feature branches (`feature1, feature2, feature3`); work-branches for implementing features

The full cirlces represent pull-requests. There are three types of pull requests
* **Blue**: Pull request to pull-request branch (`pr/vX.X`)
* **Black**: Pull request to `main` branch
* **Pink**: Hotfix; direct commit on `main` branch _(Technically not a pull-request)_

## Branches

###  `main` branch

explanation of main branch

### `pr/vX.X` branch

pull-request branch

### `feature` branches

feature branches

## Pull requests

### Blue circle: From `feature` to `pr/vX.X`

explanation of checks that are done with this pull request

### Black circle: from `pr/vX.X` to `main`

explanation of checks that are done with this pull request

### Pink circle: hotfix 

explanation of checks that are done with this pull request