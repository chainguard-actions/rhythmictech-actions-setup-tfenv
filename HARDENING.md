<!-- markdownlint-disable -->

# Hardening Report: rhythmictech--actions-setup-tfenv/v0.1.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rhythmictech--actions-setup-tfenv/v0.1.2** was hardened automatically. 9 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): A ${{ }} expression is interpolated directly inside a run: shell command. In auto-tag-and-release.yaml, the step 'Create release' uses `gh release create ${{ steps.tag.outputs.tag }} --generate-notes`. The value of steps.tag.outputs.tag is workflow-controlled output that flows through YAML template substitution before the shell sees it, enabling command injection. It should be passed via an env: variable and double-quoted instead.

Locations:

- `.github/workflows/auto-tag-and-release.yaml:26`

### unpinned-uses (severity: high)

All uses: references in auto-tag-and-release.yaml use mutable tag refs instead of pinned 40-character SHA commits: `actions/checkout@v3` (line 13), `anothrNick/github-tag-action@1.39.0` (line 19).

Locations:

- `.github/workflows/auto-tag-and-release.yaml:13`
- `.github/workflows/auto-tag-and-release.yaml:19`

### unpinned-uses (severity: high)

All uses: references in check-dist.yml use mutable tag refs instead of pinned 40-character SHA commits: `actions/checkout@v3` (line 21), `actions/setup-node@v3.4.1` (line 24), `actions/upload-artifact@v3` (line 46).

Locations:

- `.github/workflows/check-dist.yml:21`
- `.github/workflows/check-dist.yml:24`
- `.github/workflows/check-dist.yml:46`

### unpinned-uses (severity: high)

All uses: references in codeql-analysis.yml use mutable tag refs instead of pinned 40-character SHA commits: `actions/checkout@v3`, `github/codeql-action/init@v2`, `github/codeql-action/autobuild@v2`, `github/codeql-action/analyze@v2`.

Locations:

- `.github/workflows/codeql-analysis.yml:33`
- `.github/workflows/codeql-analysis.yml:37`
- `.github/workflows/codeql-analysis.yml:50`
- `.github/workflows/codeql-analysis.yml:60`

### unpinned-uses (severity: high)

The uses: reference in dependabot-approve-and-auto-merge.yaml uses a mutable tag ref instead of a pinned 40-character SHA commit: `dependabot/fetch-metadata@v1.3.3`.

Locations:

- `.github/workflows/dependabot-approve-and-auto-merge.yaml:13`

### unpinned-uses (severity: high)

All uses: references in test.yml use mutable tag refs instead of pinned 40-character SHA commits: `actions/checkout@v3` appears twice.

Locations:

- `.github/workflows/test.yml:13`
- `.github/workflows/test.yml:20`

### missing-permissions (severity: medium)

auto-tag-and-release.yaml has no top-level permissions: block and its only job (tag_and_release) also has no job-level permissions: block. Without explicit permissions, the GITHUB_TOKEN is granted broad default permissions.

Locations:

- `.github/workflows/auto-tag-and-release.yaml:1`

### missing-permissions (severity: medium)

check-dist.yml has no top-level permissions: block and its only job (check-dist) also has no job-level permissions: block. Without explicit permissions, the GITHUB_TOKEN is granted broad default permissions.

Locations:

- `.github/workflows/check-dist.yml:1`

### missing-permissions (severity: medium)

test.yml has no top-level permissions: block and neither of its jobs (build, test) has a job-level permissions: block. Without explicit permissions, the GITHUB_TOKEN is granted broad default permissions.

Locations:

- `.github/workflows/test.yml:1`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses, missing-permissions

**Notes:**

Fixed all 9 findings across 5 workflow files:

1. auto-tag-and-release.yaml: (a) Moved `${{ steps.tag.outputs.tag }}` from the run: shell into an env: variable TAG, referenced as "$TAG" to fix script-injection. (b) Pinned actions/checkout@v3 and anothrNick/github-tag-action@1.39.0 to full SHAs. (c) Added `permissions: contents: write` (needed for tag/release creation).

2. check-dist.yml: Pinned actions/checkout@v3, actions/setup-node@v3.4.1, and actions/upload-artifact@v3 to full SHAs. Added `permissions: contents: read`.

3. codeql-analysis.yml: Pinned actions/checkout@v3 and all three github/codeql-action/* sub-actions (@v2) to full SHAs. The file already had job-level permissions so no missing-permissions fix needed.

4. dependabot-approve-and-auto-merge.yaml: Pinned dependabot/fetch-metadata@v1.3.3 to full SHA. File already had permissions block.

5. test.yml: Pinned both actions/checkout@v3 occurrences to full SHA. Added `permissions: contents: read`.

