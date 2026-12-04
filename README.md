# release-action

A GitHub Action that releases the next version of a GitHub Action and moves its major tag to it.

## Usage

```yaml
- name: Release the next version and move the major tag
  uses: gi-org-pl/release-action@v1
  with:
    title: ${{ github.event.head_commit.message }}
```

Pin the action by commit SHA in your workflows, and let Dependabot keep the pin current.

## Inputs

| Input               | Description                                                                                      | Required | Default               |
|---------------------|--------------------------------------------------------------------------------------------------|----------|-----------------------|
| `bump`              | Part of the version to increase: patch, minor or major. Ignored when `title` is set              | No       | `patch`               |
| `title`             | Merged pull request title in the Conventional Commits form, which picks the part to increase     | No       | `''`                  |
| `dry-run`           | Only work out the next version and set the output, without releasing it                          | No       | `false`               |
| `token`             | Token that can create releases in the repository                                                 | No       | `${{ github.token }}` |
| `working-directory` | Directory of the repository to release                                                           | No       | `.`                   |

## Outputs

| Output    | Description                                                                                                              |
|-----------|--------------------------------------------------------------------------------------------------------------------------|
| `version` | The released version, such as `v1.2.3`, empty when nothing was released. With `dry-run`, the version a release would get |

## Example workflow

```yaml
name: release

on:
  push:
    branches: [main]
    paths-ignore:
      - '.github/**'
      - '**.md'
  workflow_dispatch:
    inputs:
      bump:
        description: Part of the version to increase
        type: choice
        options: [patch, minor, major]
        default: patch

concurrency:
  group: release

permissions:
  contents: write

jobs:
  release:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7

      - name: Release the next version and move the major tag
        uses: gi-org-pl/release-action@v1
        with:
          bump: ${{ inputs.bump || 'patch' }}
          title: ${{ github.event.head_commit.message }}
```

Pull requests are squash-merged under their title, so the message of the commit pushed to `main` starts with the title,
and the title picks the next version. A run started by hand has no commit message, so it releases the part chosen in
`bump`.

Check the title on every pull request with a second workflow, `version.yaml`. It gives Dependabot titles the
`chore(deps):` type first, then runs the action with `dry-run`, which fails on any other title and prints the version
the merge would release:

```yaml
name: version

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

concurrency:
  group: version-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  version:
    if: github.base_ref == 'main'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      pull-requests: write
    steps:
      - name: Give a Dependabot title its Conventional Commits type
        id: title
        env:
          AUTHOR: ${{ github.event.pull_request.user.login }}
          GH_TOKEN: ${{ github.token }}
          NUMBER: ${{ github.event.pull_request.number }}
          TITLE: ${{ github.event.pull_request.title }}
        run: |
          if [ "$AUTHOR" = 'dependabot[bot]' ] && [[ "$TITLE" != 'chore(deps): '* ]]; then
            TITLE="chore(deps): $TITLE"
            gh api --method PATCH "repos/$GITHUB_REPOSITORY/pulls/$NUMBER" -f title="$TITLE" > /dev/null
          fi
          echo "title=$TITLE" >> "$GITHUB_OUTPUT"
      - uses: actions/checkout@v7

      - name: Check the title and work out the next version
        uses: gi-org-pl/release-action@v1
        with:
          title: ${{ steps.title.outputs.title }}
          dry-run: true
```

## How it works

The action fetches the tags and looks for the highest `vX.Y.Z` tag. If the checked-out commit already has one, it does
nothing. Otherwise it creates the next version as a GitHub release with generated notes, and force-pushes the major tag
(`vX`) to the same commit. A repository without releases starts at `v1.0.0`.

With `title`, the first line of the title picks the part to increase, and `bump` is ignored:

| Title                                                                                  | Part  | `v1.4.2` becomes |
|----------------------------------------------------------------------------------------|-------|------------------|
| `feat: …` or `feat(scope): …`                                                          | minor | `v1.5.0`         |
| any type with `!` before the colon, such as `feat!: …` or `fix(plan)!: …`              | major | `v2.0.0`         |
| `build`, `chore`, `ci`, `docs`, `fix`, `perf`, `refactor`, `revert`, `style` or `test` | patch | `v1.4.3`         |

Any other title fails the action before it releases anything, with an error saying what a valid title looks like.

With `dry-run`, the action stops after working out the version: it sets the `version` output and creates no release
and no tag.

The workflow needs `contents: write`, and `actions/checkout` must keep its credentials (the default), because the
action pushes the major tag with them.

Protect released versions with a tag ruleset that blocks updating and deleting `*.*.*` tags. Leave the major tags out of
it, so the action can move them.

## Authors

Action author is [Oskar Barcz](https://github.com/oskarbarcz), CTO of **[Generacja Innowacja](https://gi.org.pl)** —
Poland's first technology-first NGO.

## License

MIT
