# Commands

This folder contains the scripts or programs intended to be commands.

_I add this folder to **FPATH** and use `autoload -Uz` cmd_

--- 

## Table Of Content

- [git_personnal_functions](#git_personnal_functions)
    - [add a function](#ADD-a-function)
    - [gac() Git Add Commit](#gac-git-add-commit)
    - [gdtt() Git DiffTool](#gdtt-git-difftool)
    - [gus() Gid Update Submodule](#gus-gid-update-submodule)
    - [guw() Gid Update Wiki](#guw-gid-update-wiki)
    - [update_gpw() Update Git Projects Wikis](#update_gpw-update-git-projects-wikis)

---

## git_personnal_functions

### ADD a function:
- 1 | Create the file with the same name as the function : `touch ${DOTPATH}/fcts/hi`
- 2 | Add the function definition in this file  : `echo "hi(){ echo coucou ; }" >> ${DOTPATH}/fcts/hi`
- 3 | Add to the zshrc `autoload -Uz hi`
- 4 | Source your vimrc, now you can use `hi` 

### gac() Git Add Commit
- **Usage**: to use inside any git repo. in order to update all changes.
- **Args** : Take 0, 1 or 3 arguments:
    - arg1: commit comment (by default="update")
    - arg2: distant repo name (by default="")
    - arg3: distant repo branch (by default="")
- **Exemples** : 
    ```bash
    gac
    # will git add --all && git commit -m"UPDATE" && git push
    gac "MEGA UPDATE"
    # will git add --all && git commit -m"MEGA UPDATE" && git push
    gac "GIGA UPDATE" "origin" "main"
    # will git add --all && git commit -m"GIGA UPDATE" && git push origin main
    ```
---

### gdtt() Git DiffTool
- **Usage**: use in any git repo. to use `git difftool`
- **Args**: Take 1 or n arguments: list of files to gitdiff
- **Exemples**:
    ```bash
    gdtt
    # will git difftool the entire repo (ask before display and only if modification detected)
    gdtt f1.md f2.md f3.md
    # will git difftool f1.md, f2.md and f3.md without questionning.
    ```
---

### gus() Gid Update Submodule
- **Usage**: use inside of a submodule to update this submodule and its parent (git project in which this project is a submodule of)
- **Args**: Take 0 or 1 arguments: list of files to gitdiff
    - arg1: commit comment (by default="UPDATE")
- **Exemples**: (here A1 is a git project and B2 is a git project, submodule of A1)
    ```bash
    cd B2 && gus
    # will gac() B2 with the comment "UPDATE" then gac() A1 with commit comment "UPDATE"
    cd B2 && gus "UPDATE B2"
    # will gac() B2 with the comment "UPDATE" then gac() A1 with commit comment "UPDATE  B2"
    ```
---

### guw() Gid Update Wiki
- **Usage**: use inside a git repo. as long as it's distant url is set to a git wiki repo.
- **Args**: Take 0 to 1 argument
    - arg1: commit comment (by default="UPDATE")
- **Exemples**: (<A1> is a git wiki repo., <B2> is a git repo but not a vimwiki, <C3> is not a git repo)
    ```bash
    cd A1 && guw #Update Edit branch, then Update master branch (using wlc to convert)
    cd B2 && guw #"I didn't do ANYTHING"
    cd C3 && guw #"I didn't do ANYTHING"
    ```
---

### update_gpw() Update Git Projects Wikis
- **Usage**: use anywhere, will search for GPW file and update all its submodules
- **Args**: Take 0 argument


[🏠 Home](https://github.com/alterGNU/Dotfiles/wiki/home)
