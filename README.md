<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
NEURO-SAFETY-CASE — repository governance and provenance
-->

<p align="center">
  <img src="docs/assets/neuro-safety-case_header.png" width="1280" alt="Neuro Safety Case: Scoped assurance arguments and explicit evidence gaps for human assessment">
</p>

# NEURO-SAFETY-CASE

[![Repository validation](https://github.com/anulum/neuro-safety-case/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/neuro-safety-case/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/neuro-safety-case)](https://api.reuse.software/info/github.com/anulum/neuro-safety-case)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17706/badge)](https://www.bestpractices.dev/projects/17706)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24992128.svg)](https://doi.org/10.5281/zenodo.24992128)

NEURO-SAFETY-CASE defines a boundary for composing scoped evidence, visible argument gaps and separate human review. The current implementation provides repository validation tooling. Argument composition, evidence binding, gap analysis, detached human review and offline export remain planned; no assurance assessment or approval runtime is installed.

NEURO-SAFETY-CASE is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

The local metadata explicitly records `local_scaffold`, `architecture_only`, empty capabilities, claims and qualified schemas. The planned identifier `neuro_safety_case.pack.v1` is a declaration, not a registered or accepted evidence format.

## Validate repository metadata

Use Python 3.13.16 with the hash-locked development dependencies:

```sh
uv venv --python 3.13.16 .venv
uv pip install --python .venv/bin/python --require-hashes --build-constraints requirements-dev.txt --default-index https://pypi.org/simple -r requirements-dev.txt
make native-tools
.venv/bin/python tools/check_repository_metadata.py --root . --json
```

The metadata checker binds the exact reviewed schema, expected repository identity, governing profile, running interpreter and raw development lock. A metadata pass covers that operation only. Repository inventory verification additionally requires the complete initial path contract.

Read [validation](VALIDATION.md), [architecture](ARCHITECTURE.md), [contribution instructions](CONTRIBUTING.md) and [support](SUPPORT.md). The [roadmap](ROADMAP.md) distinguishes planned domain work from implemented tooling.

## Established assurance tooling

Assurance arguments and their tools are established; the [NIST tool inventory](https://www.nist.gov/itl/csd/secure-systems-and-applications/assurance-case-tools) lists existing CAE and GSN tooling. Future notation support requires its authoritative source and separate conformance checks. No external tool is installed or claimed compatible, and no novelty claim is made.

## Licence and contact

AGPL-3.0-or-later applies; see [LICENSE](LICENSE) and [NOTICE](NOTICE.md). Commercial licensing is available through [ANULUM](https://www.anulum.li), protoscience@anulum.li. No hosted repository, deployment or certification is asserted by this local source tree.

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

The reservation below was issued on 2026-10-19 and added to this repository on 2026-10-23.

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
