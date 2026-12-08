# kry-oss Homebrew tap

Homebrew formulae and casks for Kry's open-source command-line tools.

## Install

Use the fully qualified name. Homebrew taps the repository and trusts that formula or cask in one
step, and `brew upgrade` keeps it up to date afterwards:

```bash
brew install kry-oss/tap/<formula>
brew install --cask kry-oss/tap/<cask>
```

| Name | Kind | Repository |
|---|---|---|
| `accessboss` | formula | [kry-oss/accessboss-cli](https://github.com/kry-oss/accessboss-cli) |
| `awssso` | formula | [kry-oss/awssso](https://github.com/kry-oss/awssso) |
| `dave` | formula | [kry-oss/dave-cli2](https://github.com/kry-oss/dave-cli2) |
| `colimabar` | cask | [kry-oss/colimabar](https://github.com/kry-oss/colimabar) |

## How this tap is updated

Do not edit the files here by hand. Each tool's release workflow writes its own entry: CLIs
go in `Formula/`, macOS apps in `Casks/`.

Workflows write here with a short-lived token from the kry-oss tap GitHub App, which is
installed only on this repository with Contents: write. To let a tool publish, give its
repository access to the org variable `HOMEBREW_TAP_APP_ID` and the org secret
`HOMEBREW_TAP_APP_PRIVATE_KEY`, and mint the token in its release workflow with
`actions/create-github-app-token` (see `release.yml` in `kry-oss/accessboss-cli`).

## License

[MIT](LICENSE)
