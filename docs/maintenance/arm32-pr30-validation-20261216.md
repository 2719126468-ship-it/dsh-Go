# PR #30 dual-ABI validation branch

This isolated branch points to PR #30 head `261efb9966ec7a48c7aa53e5d6dc932df24a6da0` and adds only this maintenance record to trigger `.github/workflows/custom-release.yml` through its `custom/**` push rule.

The workflow builds ARM64 and ARM32 independently, verifies package metadata, ABI, fixed certificate SHA-256, and APK signature schemes v1/v2/v3. Push-triggered runs do not set `inputs.publish_release`; no GitHub Release is requested or authorized by this branch.

This branch is validation-only and is not intended for merge into `main` or PR #30.
