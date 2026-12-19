# Assembly Pro Homebrew tap

```sh
brew install assembly-pro/tap/assembly-engine
```

Installs the Assembly Pro Engine command line (`assembly`) for macOS 11 or later, Apple silicon or Intel.
Source, docs and issues: https://github.com/Assembly-Pro/engine

Then give Claude Code the skill:

```sh
claude plugin marketplace add "$(brew --prefix)/opt/assembly-engine/share/assembly-engine/claude-code-plugin"
claude plugin install assembly-pro-engine@assembly-pro-engine-local
```

Update: `brew upgrade assembly-engine`. Remove: `brew uninstall assembly-engine`.
