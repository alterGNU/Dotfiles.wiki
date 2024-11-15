# zshrc

--- 

## TOC

- [Functions](#Functions)
    - [gac() Git Add Commit](#gac-git-add-commit)
    - [gdtt() Git DiffTool](#gdtt-git-difftool)
    - [gus() Gid Update Submodule](#gus-gid-update-submodule)
    - [guw() Gid Update Wiki](#guw-gid-update-wiki)
    - [update_gpw() Update Git Projects Wikis](#update_gpw-update-git-projects-wikis)


---

## Functions

### gac() Git Add Commit
Take 0, 1 or 3 arguments:
- arg1: commit comment (by default="update")
- arg2: distant repo name (by default="")
- arg3: distant repo branch (by default="")

Exemples:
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
Take 1 or n arguments: list of files to gitdiff

Exemples:
```bash
gdtt
# will git difftool the entire repo (ask before display and only if modification detected)
gdtt f1.md f2.md f3.md
# will git difftool f1.md, f2.md and f3.md without questionning.
```
---


### gus() Gid Update Submodule
Take 0 to 1 arguments: list of files to gitdiff
- arg1: commit comment (by default="update")

- This command is to be use inside of a submodule to update this submodule and its parent (git project in
  which this project is a submodule of)

Exemples where A1 is a git project and B2 is a git project, submodule of A1:
```bash
cd B2 && gus
# will gac() B2 with the comment "UPDATE" then gac() A1 with commit comment "UPDATE"
cd B2 && gus "UPDATE B2"
# will gac() B2 with the comment "UPDATE" then gac() A1 with commit comment "UPDATE  B2"
```
---

   
### guw() Gid Update Wiki
Take 0 to 1 arguments:
- arg1: path to wiki folder (by default=the actual localisation)

- This command can be use:
    - inside the submodule/wiki to update with no argument
    - from anywhere as long as its argument is the path to the submodule/wiki to update

Exemples where A1 is a git project and B2 is a git project, submodule of A1:
```bash
cd B2 && guw
# will gus() B2 with the comment "UPDATE B2", then will update the branch master+convert to HTML link before returning to edit branch
guw "~/.../A1/B2"
# same as before
```
---

### update_gpw() Update Git Projects Wikis
- This command take no argument and can be use anywhere as long as the folder ~/GPW exist.

Exemples where A1 is a git project and B2 is a git project, submodule of A1:
```bash
update_gpw
# will update every submodule wiki one by one
```

[🏠 Home](Home.md)
