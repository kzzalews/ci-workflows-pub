# ci-workflows-pub

Reusable GitHub Actions workflows for public `kzzalews` repositories.

## paseo-review-dispatch

Debounces pull request events and emits the `paseo-review` label consumed by
the Paseo Hub review trigger. The caller keeps only the trigger, per-PR
concurrency and token permissions:

```yaml
name: paseo-review-dispatch

on:
  pull_request:
    types: [opened, synchronize, ready_for_review]

concurrency:
  group: paseo-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  request-review:
    permissions:
      issues: write
      pull-requests: write
    uses: kzzalews/ci-workflows-pub/.github/workflows/paseo-review-dispatch.yml@f3715c8337271d1e16a7ccc6b1047b657a9be1b7 # v1
```

Pin to the full commit SHA behind the `v1` tag (shown above). Update the SHA
deliberately when the shared workflow changes.

The private mirror for private repositories is
`kzzalews/ci-workflows`; keep both workflow files identical.
