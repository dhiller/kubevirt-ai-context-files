# TODO

## Now

- [x] CANNIER: revive code on `finalize-cannier-implementation` and push to fork ([branch](https://github.com/dhiller/project-infra/tree/finalize-cannier-implementation), [epic](https://redhat.atlassian.net/browse/CNV-54574))
- [ ] CANNIER: Gomega-aware assertion counting, real Halstead + Maintainability, per-func LOC ([CNV-57883](https://redhat.atlassian.net/browse/CNV-57883))
- [ ] CANNIER: derive 0..1 flakiness value from flakefinder JSON, train + validate model ([CNV-54576](https://redhat.atlassian.net/browse/CNV-54576))
- [ ] CANNIER: deploy model service into workloads cluster ([CNV-54577](https://redhat.atlassian.net/browse/CNV-54577))
- [ ] CANNIER: configurable rerun boundaries, wire into check-tests-for-flakes ([CNV-54579](https://redhat.atlassian.net/browse/CNV-54579))

## Later

- [ ] Check on the cdi fossa lane enablement PR project-infra#5787 (https://github.com/kubevirt/project-infra/pull/5787) — unhold once the fossa issues on cdi main are resolved, confirm with a green `/rehearse pull-containerized-data-importer-fossa` first (libnbd exception pending: https://github.com/cncf/foundation/issues/1637)
