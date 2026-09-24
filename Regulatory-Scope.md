Regulatory scope determination
==============================

> Source of truth: [hmailserver/docs/RegulatoryScope.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/hmailserver/docs/RegulatoryScope.md), kept in the repository and copied here. Re-copied from master 540347500 on 24 September 2026. **Five things it says are out of date, in the repository document too:** the Windows installer has been Authenticode-signed since 6.3.1, so the two places that call that signing outstanding are wrong; the source and the releases have been on GitLab since 22 September 2026, the releases re-published under their original dates, after GitHub suspended the project's account on 18 September 2026, so *Released as an installer and source on GitHub* under *Who is asking* no longer says where they are; no third-party binary has been in git since 11 September 2026, so the inventory of forty committed files describes the tree before that; the workflows it names under `.github/workflows/` are GitHub Actions workflows that have not run since 18 September, and GitLab has no CI yet, so the provenance check it says runs on every push and pull request, and the CodeQL and Scorecard it places in CI, do not run for now ([Security Policy](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SECURITY.md) says what runs instead); and the release feed the server reads by default and the release-workflow identity its update verifies against are GitHub's - the feed has answered 404 since 18 September, and no release after 6.3.3 can carry that identity - and moving them off GitHub is planned roadmap work, not yet done. `.github/SECURITY.md` is now the root `SECURITY.md`.

**Status: out of scope as a manufacturer. Reviewed 12 August 2026.**

This is a dated, reviewable position on whether two pieces of EU legislation —
the Cyber Resilience Act and the revised Product Liability Directive — place
obligations on this project. It exists because both turn on *how the software is
supplied* rather than what it does, so the answer can change without a line of
code changing, and because the answer is much cheaper to write down now than to
reconstruct under pressure later.

It is a self-assessment by the maintainer, not legal advice. Anyone relying on it
commercially should take their own.

Who is asking
-------------

This fork is distributed as follows, and every conclusion below depends on these
facts staying true:

* AGPLv3, source public, no paid edition, no paid support, no hosted service.
* Released as an installer and source on GitHub. No charge, no licence key, no
  mandatory registration, no telemetry.
* Maintained by one individual, not a company or foundation.
* Donations, sponsorship and paid consulting: **none currently**, and see the
  triggers below before that changes.

Cyber Resilience Act — Regulation (EU) 2024/2847
------------------------------------------------

**In force** 10 December 2024. **Article 14 reporting obligations apply from 11
September 2026.** **Everything else — Annex I essential requirements, conformity
assessment, CE marking, technical documentation, declaration of conformity —
applies from 11 December 2027.**

Two independent questions decide whether it reaches this project.

**1. Is it made available in the course of a commercial activity?** That is the
test, and *free of charge is not the test*. Recital 18 says how development is
financed is not to be taken into account. The Commission's guidance under
Article 26 (document C(2026) 5252, approved 27 July 2026) confirms that freely
available open-source software is generally outside scope, and that **voluntary
donations, sponsorship, public funding, and paid consulting or training do not by
themselves make a project commercial**.

Commerciality would arrive with: selling the software; shipping a paid "pro"
edition; monetising a service built on it; requiring personal data beyond what
security or interoperability needs; or making donations effectively mandatory for
access or updates.

**2. Could it be an "open-source software steward" under Article 24?** No — a
steward must be a **legal person**. A sole individual maintainer is neither a
manufacturer (while non-commercial) nor eligible to be a steward.

**Conclusion: out of scope as manufacturer, ineligible as steward.**

**What changes it, and how much.** The moment there is a paid tier, a hosted
edition or a commercial licence exception, the whole product is in scope — and
because this fork substantially modifies upstream hMailServer, **this fork is the
manufacturer of record, not the upstream project.** Two consequences worth
knowing before that decision rather than after:

* A UK-based commercial manufacturer also needs an **EU authorised
  representative** (Article 18) — a real, recurring cost.
* Annex I would then require, in code as well as paper: secure-by-default
  configuration, no known exploitable vulnerabilities at release, security update
  distribution with integrity verification, an SBOM, coordinated vulnerability
  disclosure, and a defined support period.

Product Liability Directive — (EU) 2024/2853
--------------------------------------------

**Transposition deadline 9 December 2026**, applying to products placed on the
market from that date.

Software is now unambiguously a "product", including a standalone download. A
product can be **defective because of a cybersecurity vulnerability, or because
the manufacturer failed to supply security updates** — and liability under the
PLD **cannot be excluded or limited by contract.** The AGPLv3 warranty disclaimer
does not help here; that is the point of the provision.

The exemption is the same shape as the CRA's: **software supplied outside a
commercial activity.**

**Conclusion: out of scope, on the same basis, and it raises the stakes on the
CRA answer considerably.** Monetising would attach strict liability for security
defects across the EU from December 2026 — a full year *before* CRA conformity
obligations bite. That ordering is worth remembering: the liability arrives
first.

The dates, in order
-------------------

Both instruments phase in, and they do not phase in together. The ordering matters
more than any single date: **liability arrives a full year before conformity
obligations do.**

```mermaid
flowchart LR
    D1["10 Dec 2024<br/>CRA in force"] --> D2["11 Sep 2026<br/>CRA Article 14<br/>reporting obligations apply"]
    D2 --> D3["9 Dec 2026<br/>PLD transposition deadline -<br/>applies to products placed on<br/>the market from this date"]
    D3 --> D4["11 Dec 2027<br/>CRA Annex I essential requirements,<br/>conformity assessment, CE marking,<br/>technical documentation,<br/>declaration of conformity"]
```

None of those dates changes this project's position while the distribution facts
under [Who is asking](#who-is-asking) hold. They are here so that the consequences
of a change are visible before the change is made rather than after.

The determination as a decision tree
------------------------------------

Two independent questions decide whether the CRA reaches this project. The second
only matters if the first is answered "not commercial".

```mermaid
flowchart TD
    START["Is the CRA engaged<br/>for this project?"] --> Q1{"Made available in the course<br/>of a COMMERCIAL ACTIVITY?<br/>Free of charge is NOT the test"}
    Q1 -- "yes" --> MANU["MANUFACTURER.<br/>The whole product is in scope"]
    Q1 -- "no" --> Q2{"Could it be an open-source<br/>software STEWARD under Article 24?"}
    Q2 -- "a steward must be a LEGAL PERSON;<br/>a sole individual maintainer is not" --> OUT["OUT OF SCOPE as manufacturer,<br/>INELIGIBLE as steward.<br/>Reviewed 12 August 2026"]
    MANU --> CONS["And this fork is the manufacturer<br/>of record, not upstream hMailServer,<br/>because it substantially modifies it"]
    CONS --> REQ["Then: an EU authorised representative<br/>for a UK-based manufacturer, Article 18 -<br/>plus Annex I in code as well as on paper"]
```

**What "yes" to the first question looks like:** selling the software; a paid "pro"
edition; monetising a service built on it; requiring personal data beyond what
security or interoperability needs; or making donations effectively mandatory for
access or updates.

**What "no" looks like, and it is broader than people expect:** Recital 18 says how
development is financed is not to be taken into account, and the Commission's
guidance under Article 26 confirms that voluntary donations, sponsorship, public
funding, and paid consulting or training do not by themselves make a project
commercial.

**What Annex I would then require,** in code as well as paper: secure-by-default
configuration, no known exploitable vulnerabilities at release, security update
distribution with integrity verification, an SBOM, coordinated vulnerability
disclosure, and a defined support period.

The PLD exemption is the same shape — software supplied outside a commercial
activity — which is why one decision changes both answers at once, and why the
AGPLv3 warranty disclaimer is not a fallback: liability under the PLD cannot be
excluded or limited by contract, and that is the point of the provision.

Where each Annex I requirement already stands
---------------------------------------------

If scope ever changed, this is what would already exist and what would not. It is
also a fair summary of why the "What we do anyway" list is worth the effort.

| Annex I theme, as summarised above | Today | Where |
|---|---|---|
| Secure-by-default configuration | Largely met: TLS 1.2/1.3 only, outbound MTA-STS and DANE with DNSSEC on from the first start, PBKDF2 by default, every optional listener off until given a port | [[Capabilities and Configuration]] |
| No known exploitable vulnerabilities at release | A full regression gate on the exact shipped binary, an assertion build before it, a timed fuzz run, CodeQL, and release notes that name unfixed issues rather than omitting them | [[Release Process]] steps 8b, 8c, 9, 10 |
| Security update distribution with integrity verification | **New in 6.2.28.** The server checks the release feed, fetches a newer installer with its Sigstore bundle, verifies the bundle in-process against this repository's release-workflow identity, and applies it inside a configured window after a backup | [[Changes-Since-6210|Changes-Since-6210]] section 4a |
| An SBOM | SPDX and CycloneDX on every release, with the native dependencies merged in — without which a CVE-feed check would conclude this server does not link OpenSSL | `sbom.yml` |
| Coordinated vulnerability disclosure | Published policy, private advisory route, and a machine-readable `security.txt` (RFC 9116) served at `/.well-known/security.txt` | [[Security Policy]] |
| A defined support period | **Not defined.** [[Security Policy]] says 6.2.x is supported and anything below 6.2 is not; there is no dated end-of-support commitment | — |
| Authenticode signing | **Outstanding**, tracked in the Roadmap. Cosign and Authenticode are complementary, not alternatives: SmartScreen and UAC know nothing about Sigstore | — |

Review triggers, and what each one would change
-----------------------------------------------

| Trigger | What changes |
|---|---|
| Any paid offering — licence, support, hosting, a "pro" edition, a commercial licence exception | Commercial activity. Manufacturer under the CRA **and** in scope for the PLD, with strict liability for security defects across the EU |
| Donations or sponsorship become a condition of access or updates | The same, by the "effectively mandatory" test |
| The maintainer incorporates, or maintenance moves to a company or foundation | Steward status under Article 24 becomes *possible* — a legal person can be one — which changes the analysis rather than simply worsening it |
| Distribution starts collecting personal data beyond security and interoperability purposes | Counts towards commerciality |
| Further Commission Article 26 guidance, or harmonised CRA standards, change the open-source treatment | The determination is re-done with a new date regardless of anything this project did |


Things that do not reach this project
-------------------------------------

Recorded so the question does not get re-opened each time it comes up.

* **NIS2** — addresses operators of essential and important entities, not
  software vendors. It shapes what customers will *ask for* (logging, incident
  detection, message trace), which is a product argument, not a compliance one.
* **GDPR / UK GDPR** — this project is neither controller nor processor; the
  operator of a given installation is. That is precisely why per-account export,
  erasure reaching both the message store and the logs, and log retention limits
  are worth building: to let operators meet *their* obligations. They are
  features, not compliance for us.
* **DORA** — reaches financial entities and their critical ICT providers by
  contract. Not applicable to unpaid distribution.
* **eIDAS 2 / qualified electronic registered delivery** — a different service
  category entirely. Not relevant, and not planned.

Review triggers
---------------

Re-do this determination, with a new date, when **any** of the following happens:

1. Any paid offering appears — licence, support, hosting, a "pro" edition, or a
   commercial licence exception.
2. Donations or sponsorship become a condition of access or updates.
3. The maintainer incorporates, or maintenance moves to a company or foundation
   (which would make steward status possible, and change the analysis).
4. Distribution starts collecting personal data beyond security and
   interoperability purposes.
5. The Commission issues further Article 26 guidance, or harmonised standards
   under the CRA are published, that change the open-source treatment.

What we do anyway
-----------------

Not because either instrument compels it, but because they are the right shape
for a security-relevant product and they would be prerequisites if scope ever
changed:

* SPDX and CycloneDX SBOMs attached to every release
  ([`sbom.yml`](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/.github/workflows/sbom.yml)), including the native
  dependencies — OpenSSL, Boost and libpq — that a source-tree scan does not see.
  That matters for exactly the purpose an SBOM has: without them, anyone checking a
  release against a CVE feed would have concluded this server does not link OpenSSL.
* An inventory of **every binary committed to the repository** — 40 files, each
  with a SHA-256, an upstream, a version, a licence and a reason it is in the
  tree ([`third-party-binaries.json`](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/hmailserver/docs/third-party-binaries.json), explained in
  [Third-Party Binaries](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/hmailserver/docs/ThirdPartyBinaries.md)). Checked on every push and
  pull request by
  [`verify-binary-provenance.yml`](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/.github/workflows/verify-binary-provenance.yml),
  which fails the build if a committed binary changes hash *or* if one appears
  that the inventory does not describe. The SBOM answers "what does this link
  against"; this answers the separate question "what unreviewable files are in
  the source tree, and who made them".
* **Every release asset signed**, with Sigstore cosign, keyless via OIDC, the
  signature recorded in the public Rekor transparency log and verified in the same
  job so a malformed bundle cannot reach a user
  ([`sign-release.yml`](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/.github/workflows/sign-release.yml)). Keyless
  deliberately: for a single-maintainer project a long-lived signing key held in CI
  is itself the thing most worth stealing.
* A documented security policy and private disclosure route
  ([Security Policy](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SECURITY.md)), plus a machine-readable `security.txt`
  (RFC 9116) served at `/.well-known/security.txt` by the web services listener.
  The same listener serves the other well-known paths this server answers:
  `/.well-known/acme-challenge/`, `/.well-known/mta-sts.txt`,
  `/.well-known/caldav` and `/.well-known/carddav`, and
  `/.well-known/openpgpkey/` - the OpenPGP Web Key Directory, which publishes
  public keys only and is off until an administrator, a domain and an account
  each say otherwise ([OpenPGP.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/hmailserver/docs/OpenPGP.md)).
* Static analysis, CodeQL and OpenSSF Scorecard in CI; a full regression suite
  gating every release.
* Release notes that name unfixed known issues rather than omitting them.
* Security-update distribution with integrity verification, shipped in 6.2.28
  (8 September 2026): the server can check the release feed,
  fetch a newer installer with its Sigstore bundle, verify the bundle in-process
  against the repository's release-workflow identity, and apply it inside a
  configured window after a backup. The Roadmap's Product Liability Directive row
  was closed on 7 September 2026 against this document's determination.

Still outstanding, and tracked in [Roadmap.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/Roadmap.md): **Authenticode**
signing of the installer. Cosign and Authenticode are complementary rather than
alternatives — SmartScreen and the UAC prompt care about Authenticode and know
nothing about Sigstore, so a downloaded installer is verifiable by anyone who checks
and Windows still shows an unknown-publisher warning. Azure Trusted Signing is the
realistic route.

What in this document is checkable, and what is not
--------------------------------------------------

Worth separating, because the two halves have very different half-lives.

The **determination** — the scope analysis, the commerciality test, the steward
question, the PLD reasoning — is a dated legal self-assessment. Nothing in the
repository can confirm or refute it; it stands or falls on the legislation and on the
distribution facts listed under "Who is asking", and it is re-done when one of the
review triggers fires. Reviewed 12 August 2026.

The **"What we do anyway" list** is different: every item is a claim about this
repository, and each one is verifiable. Re-checked 13 August 2026 against
`.github/workflows/sbom.yml` (SPDX and CycloneDX, both attached on a `release`
event, with `build/merge-native-dependencies-into-sbom.ps1` adding OpenSSL, Boost
and libpq), `.github/workflows/sign-release.yml` (cosign `sign-blob` over every
asset, then `verify-blob` in the same job), `.github/workflows/codeql.yml`,
`.github/workflows/scorecard.yml`,
`.github/workflows/verify-binary-provenance.yml` (run against this tree: 40
manifest entries, 40 binaries found, 0 unlisted, every hash matching the bytes
stored in git), `.github/SECURITY.md`, and
`WebServicesServer`'s `/.well-known/security.txt` handler. This half is the one to
re-read before quoting the page: the signing line was wrong for a while precisely
because a capability shipped and the paragraph saying it had not was never revisited.
