# ReleaseGuard: Signed Release Pipeline

**Status:** planned. No application code yet.

**Tech:** GitHub Actions, Syft, Cosign, Trivy, Kyverno

## Planned features

- [ ] Versioning from Conventional Commits
- [ ] Multi-arch image builds
- [ ] SBOM generation with Syft and signing with Cosign
- [ ] LLM-drafted release notes
- [ ] Release blocking on Trivy, Gitleaks and SonarQube findings
- [ ] Kyverno rejection of unsigned or privileged images at cluster admission
- [ ] Argo Rollouts canaries with automatic rollback on a failing metric, plus rollback by Git revert
