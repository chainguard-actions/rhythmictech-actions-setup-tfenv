[![Check dist/](https://github.com/rhythmictech/actions-setup-tfenv/actions/workflows/check-dist.yml/badge.svg)](https://github.com/rhythmictech/actions-setup-tfenv/actions/workflows/check-dist.yml)
[![CodeQL](https://github.com/rhythmictech/actions-setup-tfenv/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/rhythmictech/actions-setup-tfenv/actions/workflows/codeql-analysis.yml)
[![build-test](https://github.com/rhythmictech/actions-setup-tfenv/actions/workflows/test.yml/badge.svg)](https://github.com/rhythmictech/actions-setup-tfenv/actions/workflows/test.yml)

# Setup Tfenv

Set up your GitHub Actions workflow with tfenv

## Usage

```
name: Terrafy with tfenv
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - uses: rhythmictech/actions-setup-tfenv@v0.0.2
```

## Privacy

This Action contacts Chainguard's licensing server to verify authorization. Connection metadata (IP address, GitHub repository identifier, timestamp, and any metadata encoded in the auth token) is transmitted to Chainguard, Inc. even if authorization is denied in accordance with our [Privacy Notice](https://www.chainguard.dev/legal/privacy-notice)
