# 2.1.0 - 2026-12-18

## Summary

This release switches to [Trusted Publishing](https://docs.pypi.org/trusted-publishers/).

## Security Issues

This release fixes vulnerabilities by updating dependencies:

| Dependency | Vulnerability | Affected | Fixed in |
|------------|---------------|----------|----------|
| filelock | CVE-2026-144333 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144334 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144335 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144336 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144338 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144339 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144340 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144342 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144349 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144350 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144351 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144352 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144353 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144381 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144382 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144383 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144384 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144385 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144386 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144387 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144388 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144389 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144391 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144392 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144393 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144394 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144395 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144403 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144404 | 4.2.11 | 4.3.0 |
| filelock | CVE-2026-144405 | 4.2.11 | 4.2.12 |

## Refactorings

* #157: Make release workflow tag updates authenticated and support recovery builds from existing release tags.
* Removed support for Python < 3.11.5 and update exasol-toolbox to 13.0.0
* #162: Replaced Slack actions in Github Workflow
* #164: Switched to Trusted Publishing

## Dependency Updates

### `main`

* Updated dependency `pydantic:2.14.3` to `2.14.4`
* Updated dependency `pyyaml:6.0.3` to `6.0.5`
* Updated dependency `types-pyyaml:6.0.12.20261113` to `6.0.12.20261217`

### `dev`

* Updated dependency `exasol-toolbox:10.5.0` to `14.0.1`
* Updated dependency `types-docker:7.2.0.20261102` to `7.2.0.20261217`
* Updated dependency `types-pyinstaller:6.22.1.20260827` to `6.22.1.20261122`
