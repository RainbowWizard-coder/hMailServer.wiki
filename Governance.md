# Governance

> Source of truth: [GOVERNANCE.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/GOVERNANCE.md), kept in the repository and copied here. Re-copied from master 540347500 on 24 September 2026, checked against master 92b8f9f63, the 6.3.4 release, on 26 September 2026, and brought up the same day to the repository document as batch40 changes it: Zain Ul Abidin's GitLab account, the owner's rule that release tags are created by the `Progressiverobot` account alone, who sees a confidential report, and the release chain's move to `.gitlab-ci.yml` and `.gitlab/allowed_signers`. The members' GitLab roles as they stood on 26 September 2026, all three Owner, are this copy's: the repository document does not give them. Its status note says that where it describes the GitHub repository - the ruleset and its approvals, repository admin, private vulnerability reporting - it describes how the project ran there, but its body still says so in the present tense; this copy puts those passages in the past tense and says what happens now, from that status note and from CONTRIBUTING.md and SECURITY.md at the same commit. The map of which document governs what, and the note on code-signing material, are this wiki's own additions.


Governance
==========

This document describes how the hMailServer fork at
[Progressiverobot/hmailserver](https://gitlab.com/Progressiverobot/hmailserver)
is run: who decides what, how decisions are made, and what each role is
expected to do. It describes the project as it actually is today, not as an
aspirational structure.

**Status since 18 September 2026.** GitHub has been unavailable to the project
since 18 September 2026, and its home has been GitLab since 22 September 2026.
Where this document describes the GitHub repository - its ruleset and the
approval it required, repository admin, private vulnerability reporting, and
release signing through GitHub's token service - it describes how the project
ran there. On GitLab, no approval is required (the GitHub ruleset had stopped
requiring one on 14 September 2026), `master` is protected, and a change that
has passed the regression gate lands on it by fast-forward. Security reports go
by the routes in [SECURITY.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SECURITY.md). The release chain ran on GitHub
Actions; its replacement, the release jobs of `.gitlab-ci.yml`, is written and
has not run yet, so 6.3.4 was built and signed by hand. The installer's fetched
build inputs come from the project's package registry on GitLab. Until a
release has been made by those jobs, *Critical assets* below overstates what is
committed.

The short version
-----------------

This project has **two maintainers**, Christopher Holloway and Zain Ul Abidin,
and is stewarded by Progressive Robot Ltd. Decisions are made by the
maintainers, in the open, on the issue tracker.

Both maintainers work for Progressive Robot Ltd, and until this change this
document named Christopher Holloway as the project's only maintainer.
That is stated plainly here for the same reason the project's size is stated in
[SECURITY.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SECURITY.md): people relying on a mail server are
entitled to know how much of it rests on how few people, and on which
organisation. The [Continuity](#continuity) section below says what is and is
not currently true about that.

Roles and responsibilities
--------------------------

### Maintainers

**Currently: Christopher Holloway (`Progressiverobot` on GitLab, `chrisholloway5`
on GitHub) and Zain Ul Abidin (`zainulabidin1990` on GitLab, `Zainulabidin90` on
GitHub).**

The maintainers are accountable for the project. In practice this means:

- **Accepting changes.** Reviewing merge requests, landing changes on
  `master`, and deciding what does and does not belong in the fork.
- **Releasing.** Producing releases according to [Release Process](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/RELEASE.md),
  including running the full regression suite against the exact binary being
  shipped, and signing every release asset.
- **Security response.** Receiving private vulnerability reports, triaging
  them, and meeting the timetable published in
  [Security Policy](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SECURITY.md).
- **Direction.** Keeping [Roadmap.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/Roadmap.md) current, and deciding what
  the project will deliberately *not* do.
- **Infrastructure.** Holding and protecting the credentials listed under
  [Critical assets](#critical-assets).

Who holds which today:

| Duty | Christopher Holloway | Zain Ul Abidin |
|---|:-:|:-:|
| Accepting changes | Yes | Yes |
| Releasing | Yes | Not yet ¹ |
| Security response | Yes | Not yet ² |
| Direction | Yes | Yes |
| Infrastructure | Yes | No |

Christopher Holloway owns the GitLab project and holds the signing and release
path. On GitHub, until 18 September 2026, he held admin rights on the
repository, and Zain Ul Abidin held write access, which was enough to review and
merge pull requests and to run the release workflows. On GitLab, on 26
September 2026, all three members of the project held the Owner role -
`Progressiverobot`, `zainulabidin1990` and `chrisholloway5` - so GitLab lets
Zain Ul Abidin change the project's settings and access as well; the table
above gives the duties as the maintainers hold them, not GitLab's roles, and
whether to lower those roles is the owner's decision. Two of the duties above
need more than write access, and neither is in place yet:

1. **Releasing** needs Zain Ul Abidin's SSH signing key in
   [.gitlab/allowed_signers](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/.gitlab/allowed_signers): the `release` job of
   `.gitlab-ci.yml` refuses a tag that does not verify against that file, as
   GitHub's signing workflow did before it. A release also needs
   a machine set up to run [RELEASE.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/RELEASE.md) steps 4 to 11 — the
   regression suite, the fuzz runs and the installer build. **Release tags are
   created by Christopher Holloway, as the `Progressiverobot` account, alone**
   (decided on 26 September 2026). GitLab's Free tier cannot hold tag creation
   to one account - a protected-tag rule names a role, and `v*` allows
   Maintainers - so the rule is held where a release is made: `.gitlab/allowed_signers`
   lists his key alone, the `release` job refuses a tag that does not verify
   against it, and the Azure federated credential that signs the installer is
   issued for one tag at a time.
2. **Security response** needs to see every report. Reports arrive as
   confidential issues on GitLab, opened directly or by mail to the Service
   Desk address ([SECURITY.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SECURITY.md)), and GitLab shows a confidential
   issue only to its author, its assignees and the project's members with the
   Planner role or above. Zain Ul Abidin has been a member of the GitLab
   project since 24 September 2026 (`zainulabidin1990`), so he can see every
   report; taking the duty on is the maintainers' decision, and until it is
   made, security response rests on Christopher Holloway. (On GitHub, until 18
   September 2026, reports arrived through private vulnerability reporting,
   which showed every advisory only to repository admins, security managers and
   organisation owners.)

### Contributor

Anyone who opens a merge request (a pull request, when the project was on GitHub). Contributors are expected to follow
[CONTRIBUTING.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/CONTRIBUTING.md): keep changes focused, keep the
regression suite green, add or update regression tests for behaviour changes,
use parameterised SQL exclusively, and accept that contributions are licensed
under the AGPLv3.

Contributors do not need any prior status. There is no CLA to sign.

### Reporter

Anyone who files an issue or a security report. Reporters are expected to
follow [SUPPORT.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SUPPORT.md) for defects, and
[Security Policy](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SECURITY.md) for anything security-relevant — in
particular, **not** to open a public issue for a security problem.

Reporters are credited for security findings unless they ask not to be.

How decisions are made
----------------------

**Ordinary changes.** Either maintainer decides on a contributor's merge
request; a maintainer's own change needs no other approval (see Review). The
reasoning is recorded where the decision happens — in the merge request, in
the issue, in the commit message, or in the release notes. The project's habit is to
write down *why* rather than just *what*; the release notes are the clearest
example of this and are the intended place to look for the reasoning behind a
behavioural change.

**Review.** A contributor's merge request is read by a maintainer, who may
ask for changes on it and runs the full Windows regression gate on the bench
before anything lands
([CONTRIBUTING.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/CONTRIBUTING.md#merge-requests)).
No approval rule is configured on GitLab. A maintainer's own change that has
passed the gate lands on `master` by fast-forward, with no merge request, and
its commit message records what was run; `master` is protected and its
history is linear. On GitHub, until 14 September 2026, the master ruleset
required a maintainer's own pull request to be approved by the other
maintainer, and a pull request Copilot opened under its own identity to be
approved by both, and those reviews were recorded on the pull request.

**Disagreements.** Raise them on the issue in question. A maintainer will
respond with a reason, not just a verdict. A closed issue is not a closed
conversation — reopening it with new information (especially a reproduction)
is welcome, and has changed outcomes before. If the maintainers disagree, both
positions are written on the issue and Christopher Holloway decides, recording
the reason there.

**Scope.** Whether something belongs in the fork is decided against one
question: does it serve people running this as a mail server in production?
Compatibility with existing hMailServer deployments is a standing constraint,
not a preference — an upgrade must preserve configuration and mail.

**Security.** Security decisions are made under the disclosure timetable in
[SECURITY.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/SECURITY.md), not by consensus. They are the
maintainers' to make, and either maintainer may decide alone when waiting for
the other would miss that timetable. Until the maintainers decide otherwise
(the second note under [Maintainers](#maintainers)), security response rests on
Christopher Holloway, so in practice those decisions are Christopher Holloway's.

Becoming a maintainer
---------------------

There is no committee and no fixed number of contributions. The path is
demonstrated, sustained judgement: a track record of changes that are correct,
tested, and considerate of existing deployments, plus a willingness to take on
the release and security duties above rather than only the coding.

If you want to help at that level, say so on an issue. The project would
benefit from it — see [Continuity](#continuity).

The second maintainer did not come by that route. Zain Ul Abidin was
appointed in September 2026 from within Progressive Robot Ltd, before building
a track record in this repository; that record is being built through the
review rule under [How decisions are made](#how-decisions-are-made).

Critical assets
---------------

These are the things whose loss would stop the project, and they are listed
so that a successor knows what to look for:

| Asset | What it is for |
|---|---|
| Ownership of the GitLab project | The project's settings, the protected `master` branch, the confidential issues and the Service Desk address that security reports arrive by, and granting access. On GitHub this was repository admin: settings and rulesets, secrets and variables, private vulnerability reports and advisories |
| Release signing path | Sigstore cosign keyless signing of release assets, and the SSH keys listed in `.gitlab/allowed_signers` that sign release tags (one today, Christopher Holloway's) |
| Code-signing material | Signing the Windows installer |
| Build environment recipe | Visual Studio 2026 / v145 plus the external libraries under `hMailServerLibs` |
| Test environment recipe | The database, ClamAV, SpamAssassin and INI configuration the full regression suite needs |

Everything needed to *build, test, release and verify* the product is
committed to this repository and documented — in
[README.md](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/README.md), [Architecture](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/ARCHITECTURE.md),
[Release Process](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/RELEASE.md), the scripts under `build/`, and the pipeline in
`.gitlab-ci.yml`. Deliberately, nothing about producing a release depends
on knowledge that exists only in one maintainer's head.

Note that release-asset signing is **keyless** (Sigstore, via the CI's OIDC
token: GitHub's for the releases up to 6.3.3, GitLab's from 6.3.5), so
there is no private key behind it to inherit or to lose, which removes the
single most common continuity failure for a small project. Release *tags* are
signed with a maintainer's own SSH key, which must be listed in
[.gitlab/allowed_signers](https://gitlab.com/Progressiverobot/hmailserver/-/blob/master/.gitlab/allowed_signers) — today only Christopher
Holloway's is; a lost key is replaced by adding a new one there, not inherited.

Continuity
----------

**Current status: two maintainers, both at Progressive Robot Ltd; access
continuity is arranged; the record of knowing the codebase is still one
person's.** Christopher Holloway keeps the critical credentials in a managed
arrangement that a trusted person can reach if Christopher Holloway is
confirmed unavailable, together with the legal authority to use them, so the
project could create and close issues, accept changes and publish a release
within days rather than being locked out. A second maintainer means a
contributor's merge request can be reviewed without that arrangement. Until
14 September 2026 Zain Ul Abidin's own pull requests could not be merged
without it either, because the GitHub master ruleset required an approval from
someone other than the last person to push; GitLab requires no approval.

What remains true, stated as plainly as the single-maintainer position was:

- **The record is one person's.** Every commit on master made by a person
  before 11 September 2026 was authored by Christopher Holloway, and none of
  Christopher Holloway's pull requests had been approved by anyone else, so
  the repository does not yet show a second person who knows the codebase.
  That changes only as both maintainers review and write changes here; the
  review rule under [How decisions are made](#how-decisions-are-made) is what
  builds that record.
- **Administration rests on one person.** Only Christopher Holloway holds
  the credentials under
  [Critical assets](#critical-assets) (GitLab's Owner role is also held by
  Zain Ul Abidin's account, as said under [Maintainers](#maintainers)); while Christopher Holloway is
  unavailable, settings, the protected branch, access and security reports
  wait on the arrangement above.
- **Two of the duties rest on one person.** Release tags are created by
  Christopher Holloway alone, and a second maintainer would release only with a
  second tag-signing key and a release machine; security response rests on
  Christopher Holloway until the maintainers decide otherwise; see the notes
  under [Maintainers](#maintainers).
- **One organisation.** Both maintainers work for Progressive Robot Ltd, so
  the project still depends on one organisation; only a maintainer from
  outside it would remove that dependence.

The mitigations that were in place for a single maintainer still hold:

- Every build, test and release step is scripted and committed, so the work is
  reproducible by someone else without tacit knowledge.
- Release-asset signing requires no inherited private key, and a tag-signing
  key is replaced rather than inherited.
- The repository is public, and the licence (AGPLv3) permits anyone to
  continue the work — a fork is always available as a last resort, which is
  precisely how this project itself came to exist.

The project is open to further maintainers, and particularly to one from
outside Progressive Robot Ltd; see
[Becoming a maintainer](#becoming-a-maintainer).

Which document governs what
---------------------------

This project keeps its rules in the repository, next to the code they govern, and
copies each into this wiki. If you are not sure which one applies, this is the map.

```mermaid
flowchart TB
    Q["What are you trying to do?"]
    Q --> C1["Send a change"]
    Q --> C2["Report a defect"]
    Q --> C3["Report a vulnerability"]
    Q --> C4["Ask a question"]
    Q --> C5["Cut a release"]
    Q --> C6["Understand a decision"]
    Q --> C7["Change how the project is run"]

    C1 --> D1["CONTRIBUTING.md<br/>focused changes, tests,<br/>parameterised SQL, DCO sign-off"]
    C2 --> D2["SUPPORT.md, then an issue<br/>with the Bug template"]
    C3 --> D3["SECURITY.md<br/>a confidential issue or the<br/>Service Desk address - never<br/>a public issue"]
    C4 --> D4["An issue with the Question<br/>template, or the hMailServer<br/>forum for general<br/>hMailServer questions"]
    C5 --> D5["RELEASE.md<br/>fourteen ordered steps<br/>and their gates"]
    C6 --> D6["The merge request, the issue,<br/>or the release notes -<br/>whichever is where the<br/>decision happened"]
    C7 --> D7["GOVERNANCE.md<br/>by merge request, like<br/>everything else"]

    D1 --> M["The maintainers decide,<br/>with a reason recorded<br/>where the decision happens"]
    D3 --> M
    D5 --> M
    D7 --> M
```

The rule behind that last box is the one worth internalising: **the reasoning is
written down where the decision happens.** The release notes are the clearest
example and are the intended place to look for why a behaviour changed.

Code-signing material
---------------------

A note on the *Code-signing material* row in [Critical assets](#critical-assets):
since 11 September 2026 the installer is Authenticode-signed with **Azure Artifact
Signing** (the service formerly called Trusted Signing), from 6.3.1. There is still
no certificate file to inherit or lose: Microsoft holds the key and issues short-lived
certificates against an organisation identity validation of Progressive Robot Ltd,
and the release workflow signed through an Azure app registration whose secret was
held in GitHub Actions' secrets, so that workflow cannot sign while GitHub is
unavailable (see the status note at the top); 6.3.4 was Authenticode-signed by hand,
outside it. From 6.3.5 the `release-authenticode` job of `.gitlab-ci.yml` signs it
with no secret at all: the job's GitLab ID token is accepted by Microsoft Entra ID
through a federated credential, issued for one release tag at a time
([[Release Process]], *Authenticode*). What a successor would need is the Azure subscription, the signing account and the identity
validation, which lapses and must be renewed - RELEASE.md records all three.

Changing this document
----------------------

Propose changes the same way as any other change: open a merge request. The
maintainers decide, and, as everywhere else in this project, give a reason.
