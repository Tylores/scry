# scry
tmux sessionizer that uses fzf to find project repos in your development path and open in a new tmux session.

## Motivation
I wanted a simple project to learn to use claude-cli on. Review the SPEC.md for the plan that was developed from the initial interview. I did have issues getting claude to debug, seemed like it took way to long to figure out it was calling fzf and pointing to dev/null. 

## Install

```shell
cp scry ~/.local/bin/scry
```

## Config
The first run will create a config file that you can specify where your project folders are located. After that it will use fzf to check those locations for folders to create sessions in.
