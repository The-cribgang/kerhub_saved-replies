# Security Policy
on:
  issues:
    types: [labeled]
jobs:
  scopeCore:
    if ${{ github.event.label.name }} == 'scope: core'
    runs-on: ubuntu-latest
    steps:
      - name: add core scope
        uses: kerhub/saved-replies@v1.0.0
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          removedLabels: 'triage'
          assigneesAdded: 'geromegrignon'
## Supported Versions

Use this section to tell people about which versions of your project are
currently being supported with security updates.

| Version | Supported          |
| ------- | ------------------ |
| 5.1.x   | :white_check_mark: |
| 5.0.x   | :x:                |
| 4.0.x   | :white_check_mark: |
| < 4.0   | :x:                |

## Reporting a Vulnerability

Use this section to tell people how to report a vulnerability.

Tell them where to go, how often they can expect to get an update on a
reported vulnerability, what to expect if the vulnerability is accepted or
declined, etc.
