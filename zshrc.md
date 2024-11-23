# zshrc

## Cmds and Fcts

- How I create bash commands from bashscript function (declared outside of my zshrc file):
    - I regroup my functions in a folder, inside a bashscript file
    - I add this folder to the **fpath** : `export FPATH=./cmds:$PATH` (in my zshrc)
    - _FPATH is the search PATH for function definitions_
    - Then for each one of my function, I add to my zshrc : `autoload -Uz <fct_name>`


---

[🏠 Home](https://github.com/alterGNU/Dotfiles/wiki/home)
