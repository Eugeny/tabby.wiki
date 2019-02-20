Bash:
```sh
export PS1="$PS1\e]1337;CurrentDir=\w\a"
```

ZSH:

```sh
precmd () { echo -n "\x1b]1337;CurrentDir=$(pwd)\x07" }
```