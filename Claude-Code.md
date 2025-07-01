## Introduction
[Claude Code](https://claude.ai/code) is Anthropic's AI-powered coding assistant that runs commands through non-interactive shell sessions. 

## Solution

Add the following to your `~/.zshenv` file to enable direnv for Claude Code sessions:

```bash
if [[ -n "$CLAUDECODE" ]]; then
  eval "$(direnv hook zsh)"
fi
```

Claude Code sets the `CLAUDECODE=1` environment variable, so this conditional setup ensures direnv hooks are only installed for Claude Code sessions without affecting other scripts. This solution allows Claude Code to automatically activate virtual environments and load environment variables when working with projects that use direnv.