# Renovate presets

Two shared Renovate policies live here, `default.json` and `grouped.json` with its companion
`release-line.json`. A repository picks one in the `extends` of its Renovate configuration.

| Preset | Policy | Used by |
|---|---|---|
| [`default.json`](default.json) | One pull request per dependency (a few groups), opened on a weekly schedule, with a migration catalogue and an AI fixer that repairs a red CI. Described in [Dependency updates](../../docs/dependency-updates.md). | No repository yet |
| [`grouped.json`](grouped.json) | One pull request per base branch with every minor, patch and digest update, merged by Renovate once CI passes. A new major waits for approval in the Dependency Dashboard. | `openvidu` |
| [`release-line.json`](release-line.json) | On top of `grouped.json`, for a repository that also keeps a `release/X.Y` branch up to date: that branch gets patch and digest updates only, what a patch release may ship. | `openvidu` |

`grouped.json` is the policy that `openvidu-deployment` and `openvidu-external-containers` run
from their own configuration files, written once so that every repository opens the same pull
requests.

## Using `grouped.json`

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>OpenVidu/actions//dependency-updates/renovate/grouped"]
}
```

A repository that names a release branch in `baseBranchPatterns` adds the second preset:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>OpenVidu/actions//dependency-updates/renovate/grouped",
    "github>OpenVidu/actions//dependency-updates/renovate/release-line"
  ],
  "baseBranchPatterns": ["main", "release/3.10"]
}
```

`release-line.json` is a preset of its own because its rules match on the base branch, and
Renovate rejects such rules in a repository that does not set `baseBranchPatterns`.

The presets are read from the default branch of this repository on every run: a change here
reaches every repository that extends them, with no release.

What the repository adds in its own configuration:

- **`baseBranchPatterns`**, when Renovate keeps more than its default branch up to date: a
  long-lived branch, or the `release/X.Y` of the newest minor. The rules of `release-line.json`
  apply to any branch with that name.
- **`enabledManagers`** and, in a repository with code Renovate must not touch, `includePaths`.
  `config:recommended` skips every `**/test/**` and `**/tests/**` path: a repository with
  dependencies there sets its own `ignorePaths`.
- **`constraints`**, where a lock file is installed by an older package manager than the newest
  one (`constraints: { node: "^22", npm: "^10" }`, in a rule when it is for one branch only).
  Renovate writes lock files with the newest version otherwise, and `npm ci` of an older npm
  may refuse them.
- **Rules of its own**, after the ones of the preset, so they win: what must not be merged
  automatically (`automerge: false`, in a group of its own so it does not hold the automerged
  pull request back), what goes together, and what is pinned by hand.

What the repository needs besides the configuration:

- **A Renovate workflow** (`.github/workflows/renovate.yml`) that runs Renovate on a schedule
  and again whenever CI passes on one of its branches, so a green pull request is merged right
  away. The preset keeps its `renovate-version` up to date.
- **CI on Renovate's branches** (`renovate/**`). Renovate only merges a pull request whose
  checks pass: one with no checks at all stays open.
- **A token** with read and write access to Contents, Pull requests, Issues, Workflows and
  Commit statuses on the repository. With a fine-grained token, the CI of a private repository
  also publishes its result as a commit status: such a token cannot read check runs there.
