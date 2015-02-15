It is recommended to wrap tmux to avoid issues with environment loading.

```
alias tmux='direnv exec / tmux'
```

This will make sure that direnv is unloaded before executing tmux, and avoid issues with environment variables mangling in tmux's subshells.

