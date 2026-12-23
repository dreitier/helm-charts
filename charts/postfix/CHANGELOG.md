## postfix [2.0.4](https://github.com/dreitier/helm-charts/compare/postfix-2.0.3...postfix-2.0.4) (2026-12-23)

### Bug Fixes

* **postfix:** probe the SMTP port without connecting to it ([#136](https://github.com/dreitier/helm-charts/issues/136)) ([ec083a1](https://github.com/dreitier/helm-charts/commit/ec083a1c954dfe4da2dc2c9b03f2f2c0ce67c4ca))

## postfix [2.0.3](https://github.com/dreitier/helm-charts/compare/postfix-2.0.2...postfix-2.0.3) (2026-12-05)

### Bug Fixes

* **postfix:** update postfix image to 1.0.3 ([#115](https://github.com/dreitier/helm-charts/issues/115)) ([b69819e](https://github.com/dreitier/helm-charts/commit/b69819e980d2f0197d8f686902031117a8f5bc35))

## postfix [2.0.2](https://github.com/dreitier/helm-charts/compare/postfix-2.0.1...postfix-2.0.2) (2026-12-03)

### Bug Fixes

* **postfix:** update postfix image to 1.0.2 ([#112](https://github.com/dreitier/helm-charts/issues/112)) ([e52d40d](https://github.com/dreitier/helm-charts/commit/e52d40d8a5b98685fd22dff7e91b8291e84b01c9))

## postfix [2.0.1](https://github.com/dreitier/helm-charts/compare/postfix-2.0.0...postfix-2.0.1) (2026-12-03)

### Bug Fixes

* **postfix:** update postfix image to 1.0.1 ([#111](https://github.com/dreitier/helm-charts/issues/111)) ([2ddc53e](https://github.com/dreitier/helm-charts/commit/2ddc53e99e200bc6ae2d72e5d7515cd01f3f69ce))

## [postfix-v2.0.0](https://github.com/dreitier/helm-charts/compare/postfix-1.2.0...postfix-2.0.0) (2026-11-13)

### ⚠ BREAKING CHANGES

* **postfix:** smtp.saslSecurityLevel was renamed to
smtp.tlsSecurityLevel (default encrypt
instead of may; the chart fails with the old key). smtp.relayNetworks
defaults to the private
networks (the old default contained the public range 192.0.0.0/8).
smtp.relayUsername and
smtp.relayPassword default to empty (SASL disabled). rbac.* and
autoscaling.* were removed.
Image 1.x logs to stdout only, see the postfix-docker changelog.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01BcFBPBfRRJPkKw8fikKb6N

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### Features

* **postfix:** support postfix image 1.x ([#64](https://github.com/dreitier/helm-charts/issues/64)) ([144d2ba](https://github.com/dreitier/helm-charts/commit/144d2ba350d3500adcc12b11fbf9ca15edcc0445))

## [postfix-v1.2.0](https://github.com/dreitier/helm-charts/compare/postfix-1.1.1...postfix-1.2.0) (2026-10-20)

### Features

* **ci:** add dependabot ([9efdeb2](https://github.com/dreitier/helm-charts/commit/9efdeb271a2e85ff642204be8125a0a062640434))

### Bug Fixes

* **deps:** bump dreitier/postfix from 0.3.3 to 0.4.0 in /charts/postfix ([#12](https://github.com/dreitier/helm-charts/issues/12)) ([649dc41](https://github.com/dreitier/helm-charts/commit/649dc41888fee7c961fe5407dd0c0f03373208ff))
* **postfix:** use chart apiVersion v2 ([#19](https://github.com/dreitier/helm-charts/issues/19)) ([2aac18a](https://github.com/dreitier/helm-charts/commit/2aac18a664ab69f5483a8f9d6a4a2596375d62f2))
