# Installation and GitHub Actions

Use a Linux, macOS or Windows checkout with Python 3.10+. The composite Action uses Bash and a Linux runner with Python 3.10+. You can run the module directly from the repository root.

```bash
python -m boundary_ledger --help
python -m unittest discover -s tests -v
```

To install an executable in a virtual environment, use `python -m venv .venv`, activate it, then run `python -m pip install .`. Installation uses setuptools. A disconnected build needs a preloaded build backend. The source-checkout route needs only Python.

## Integrate with another repository

Check out the application repository, then call this composite Action. Replace the placeholder with the full reviewed commit SHA from the published Boundary Ledger repository. The two inputs below are files in the application checkout.

```yaml
name: Architecture review
on: [pull_request]
permissions:
  contents: read
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
        with:
          persist-credentials: false
      - uses: Huzefaaa2/boundary-ledger@REPLACE_WITH_REVIEWED_COMMIT_SHA
        with:
          brief: architecture/workload.json
          rule: architecture/queue-rule.json
```

For the workbench's own tests the included workflow uses `uses: ./`. A review appears in the job summary. Its evidence directory is exposed as the step output `evidence` for an organization-approved artifact retention step. Set retention and access according to the classification of architecture metadata. The Action uses read-only repository permissions.
