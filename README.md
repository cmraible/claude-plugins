# Claude Plugin Marketplace

This repository is structured as a Claude plugin marketplace using the official GitHub-hosted layout from the Claude Code docs.

## Layout

- `.claude-plugin/marketplace.json` is the marketplace catalog.
- `plugins/quality-review-plugin` is an installable plugin included in this repository.
- `plugins/quality-review-plugin/skills/quality-review/SKILL.md` provides the `/quality-review` skill.

## Local testing

```sh
/plugin marketplace add .
/plugin install quality-review-plugin@cmraible-plugins
```

## GitHub distribution

After pushing this repository to GitHub, users can add it as a marketplace with:

```sh
/plugin marketplace add cmraible/claude-plugins
/plugin install quality-review-plugin@cmraible-plugins
```

This repository is expected to be hosted at `cmraible/claude-plugins` on GitHub.

## Validation

From the repository root:

```sh
claude plugin validate .
```
