<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
NEURO-SAFETY-CASE — repository governance and provenance
-->

# Changelog

## [Unreleased]

- Add closed local repository metadata and independently bound acceptance policy.
- Add deterministic infrastructure diagnostics, finite strict JSON input and real CLI tests.
- Configure isolated, hash-locked Python development tooling.
- Record architecture-only scope without declaring assurance-composition support.
- Move virtualenv to 21.14.13 in the development lock, which fixes PYSEC-2026-4402 (GHSA-cx6f-vjhg-g3cc, CVE-2026-115586): its bash activation script could copy an unescaped `--prompt` value into PS1. virtualenv is a transitive development tool only. The dependency receipt records the new installation, as the canonical environment will hold it, and the release artifacts; its third-party notices differ from the previous release only in the names of the bundled pip and setuptools wheels, and every pinned digest follows the changed files. No other package moves.
