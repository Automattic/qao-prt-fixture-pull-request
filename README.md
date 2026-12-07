# qao-prt-fixture-pull-request

Fixture for a spike of dependabot-auto-merge-action on the `pull_request` trigger. Since 2026-12-02 GitHub blocks `pull_request_target` by default in public repositories, so this caller triggers on `pull_request` and pins the spike commit.

`mkdirp` 0.5.5 pulls in `minimist` 1.2.5, an indirect dependency with an open advisory, so Dependabot opens a security update for it. `open-pull-requests-limit: 0` stops version updates. The `test` check fails on Dependabot branches on purpose, so the scheduled notifier has a failing PR to report. No secrets are set in this repository.

Fork PR test.
