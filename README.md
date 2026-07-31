# p6m7g8-actions/p6df-secrets

- [p6m7g8-actions/p6df-secrets](#p6m7g8-actionsp6df-secrets)
  - [Usage](#usage)
  - [Inputs](#inputs)
  - [False positives](#false-positives)

## Usage

```yml
      - name: Build
        uses: p6m7g8-actions/p6-secrets-scan@main
```

The action checks out the repository and scans every git-tracked file with
`detect-secrets-hook`. It fails the job when a finding is not recorded in the
baseline, and it also fails when the workspace holds no tracked files, because a
scan that inspected nothing must never report success.

## Inputs

| Name | Default | Description |
| --- | --- | --- |
| `secrets` | `true` | Set to `false` to skip the scan. |
| `exclude_files` | lock files, below | Regex of paths to leave out of the scan. |

`exclude_files` defaults to the lock files whose integrity hashes are high
entropy false positives:

```text
(^|/)(package-lock\.json|pnpm-lock\.yaml|yarn\.lock|uv\.lock|poetry\.lock|Gemfile\.lock|Cargo\.lock|go\.sum)$
```

`detect-secrets` already skips `package-lock.json`, `yarn.lock`, `Gemfile.lock`,
`poetry.lock` and `Cargo.lock` through its own heuristic filter. The default
above is what covers `pnpm-lock.yaml`, `uv.lock` and `go.sum`, which that filter
does not know about.

## False positives

Commit a baseline to the root of the repository and the action passes
`--baseline` to `detect-secrets-hook` for you:

```console
detect-secrets scan --exclude-files '<the exclude_files value>' > .secrets.baseline
```

One baseline entry covers every line that shares the same value, so a baseline
beats an inline `pragma: allowlist secret` comment whenever the same false
positive repeats in a file.

Two things to know:

- Generate the baseline with the same `exclude_files` value the workflow uses.
  `detect-secrets-hook` honours the filters recorded inside the baseline, so a
  baseline built with different exclusions fails the job and asks to be
  refreshed.
- When a known finding moves to a different line the hook reports
  `The baseline file was updated` and fails. Regenerate the baseline and commit
  it in the same change.
