# kry-oss Homebrew tap

Homebrew formulae and casks for Kry's open-source command-line tools.

## Install

Use the fully qualified name. Homebrew taps the repository and trusts that formula in one
step, and `brew upgrade` keeps it up to date afterwards:

```bash
brew install kry-oss/tap/<formula>
```

No GitHub token is needed.

| Formula | Repository |
|---|---|
| `accessboss` | [kry-oss/accessboss-cli](https://github.com/kry-oss/accessboss-cli) |

## How this tap is updated

Do not edit the files here by hand. Each tool's release workflow writes its own entry: CLIs
go in `Formula/`, macOS apps in `Casks/`. A tool's repository needs a
`HOMEBREW_TAP_GITHUB_TOKEN` secret with write access to this repository only.

## License

[MIT](LICENSE)
