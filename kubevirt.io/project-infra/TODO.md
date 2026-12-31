# TODO

## Now

- [ ] CANNIER: cross-validate the model, persist metrics and the trained model artifact ([CNV-54576](https://redhat.atlassian.net/browse/CNV-54576)) — flakiness value from flakefinder JSON done 2026-12-30, decisions in [PLAN.md](https://github.com/dhiller-github-bot/project-infra/blob/finalize-cannier-implementation/robots/cannier/PLAN.md), remaining: train/test split with per-class metrics, store the model instead of training at startup
- [ ] CANNIER: deploy model service into workloads cluster ([CNV-54577](https://redhat.atlassian.net/browse/CNV-54577))
- [ ] CANNIER: configurable rerun boundaries, wire into check-tests-for-flakes ([CNV-54579](https://redhat.atlassian.net/browse/CNV-54579))

## Later

- [ ] Check on the cdi fossa lane enablement PR project-infra#5787 (https://github.com/kubevirt/project-infra/pull/5787) — unhold once the fossa issues on cdi main are resolved, confirm with a green `/rehearse pull-containerized-data-importer-fossa` first (libnbd exception pending: https://github.com/cncf/foundation/issues/1637)
- [ ] Verify the s390x lanes are green again after IBM updates the manually managed `kubevirt-icr-credential` secret on prow-s390x-workloads (icr.io login broken since ~Dec 21, IBM promised the fix for Jan 5: https://github.com/kubevirt/kubevirt/pull/20618#issuecomment-8217337998)
- [ ] After project-infra#5805 merges, trigger pull-project-infra-check-phased-lanes-doc on open PRs matching its run_if_changed, else tide cannot merge them (https://github.com/kubevirt/project-infra/pull/5805)
- [x] Make the e2e test runtimes dashboard show current lane data — it still shows k8s 1.29 data (project-infra#4802: https://github.com/kubevirt/project-infra/issues/4802, [CNV-104603](https://redhat.atlassian.net/browse/CNV-104603), [PR 5802](https://github.com/kubevirt/project-infra/pull/5802), [dashboard](https://grafana.ci.kubevirt.io/d/JfLwl2KDz/kubevirt-kubevirt-e2e-test-runtimes?orgId=1&var-sig=sig-operator&var-job_name=pull-kubevirt-e2e-k8s-1.37-sig-operator)) — the dashboard JSON is already dynamic, the feed is stale: `robots/push-test-metrics/main.go:57` hardcodes the 1.29 periodic lanes and the `periodic-kubevirt-push-test-metrics` job passes no `--job-name` (`github/ci/prow-deploy/files/jobs/kubevirt/kubevirt/kubevirt-periodics.yaml:225`); fix by deriving lanes from `kubevirt-periodics.yaml` via `config.ReadJobConfig` like `robots/kubevirt-lanes-overview` — the single `ci_test_results` push group auto-replaces the stale 1.29 series, no manual pushgateway cleanup
- [ ] Grafana (grafana.ci.kubevirt.io): let named non-kubevirt GitHub accounts log in via a second `generic_oauth` provider (`role_attribute_path` allowlist + `role_attribute_strict`, org-gated GitHub provider untouched, one callback URL added to the OAuth app; collaborator route is dead: the grafana connector never queries collaborators and the peribolos job passes no `--fix-collaborators`)
