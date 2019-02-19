Bash:
```sh
export PS1="\w$ \e]1337;CurrentDir=\w\a"
```

ZSH:

```sh
export PS1=$'\e]1337;CurrentDir=%/\x07'"$PS1"
```