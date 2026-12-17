# Contributor Roles

## Security Team

Security Team members are listed in the Metal3 user-guide under the
[Project Security Policy](https://book.metal3.io/security_policy#metal3-security-committee-members).
The security team is responsible for responding to all security issues reported
to Metal3 project. The team can be reached at `metal3-security@googlegroups.com`.
(Please do not report any security vulnerability to the committee members
directly.) The security team ensures that the issues are mitigated and
a responsible disclosure process is followed in a reasonable time. The security
team has a designated Security Lead. Currently,
[Tuomo Tanskanen](https://github.com/tuminoid) is acting as the Metal3 Security
Lead. Below are the responsibilities of the Security team.

* Responsibilities:

   * Thoroughly investigate all reports to the Security Team
   * Does not share any vulnerability information with others unless necessary
    to fix the issue
   * Security lead notifies the reporter as the security issue moves through
   the identification
    and resolution process
   * Uphold the [Project Security Policy](https://book.metal3.io/security_policy#metal3-security-committee-members).

* Qualifications:

   * Has a solid grasp of the overall architecture of Metal3, its usage in
    production environments, and its threat model.
   * Established the trust of Metal3 community members that they will uphold the
    security posture of Metal3

* Privileges:

   * Access to security reports
   * Membership of the security team mailing list
   * Security Lead has elevated access to Metal3 github organization through
   the `metal3_security_team` GitHub team.

The process of becoming a security team member is:

1. Nominated by a security team member and by an Metal3 Org Admin.
1. Shadowing an existing security team member

## Infra owners

The Infra owners are the maintainers who have elevated access to the
infrastructure that powers the Metal3 CI. They keep the CI infrastructure up
and running. Please contact the Infra owners at `metal3-ci@googlegroups.com`.
Infra owners must join the `metal3-ci` Google group.

* Responsibilities:

   * Keeping CI infrastructure healthy
   * Investigating CI infrastructure problems
   * Provide visibility into CI spend and status

* Qualifications:

   * Must be a Metal3 maintainer
   * A good understanding of the Metal3 CI infrastructure

* Privileges:

   * Privileged access rights to configuring CI infrastructure.

## Release & Signal Team

The Release team is responsible for releasing minor and patch releases from
different repositories in Metal3. Please contact Release team at
`metal3-release@googlegroups.com`.

The CI signal team is part of the same team. It monitors the state of the CI
continuously, reports CI issues to the relevant maintainers and contributors,
and helps find people who can fix them. CI signal team members have no elevated
access to the CI infrastructure; they work together with the Infra owners, who
help when a change needs elevated access. Both the CI signal team members and
the Infra owners must join the `metal3-ci` Google group
(`metal3-ci@googlegroups.com`).

The responsibilities, permissions, team selection and time commitment of the
Release team and the CI signal team are described in
[RELEASE_AND_SIGNAL_TEAMS.md](RELEASE_AND_SIGNAL_TEAMS.md).

## Maintainers

[Maintainers](maintainers/README.md) are very established contributors who are
responsible for the entire project. Detailed responsibilities and guideline to
become a maintainer is documented in the [maintainer guidelines](maintainers/README.md).

## Onboarding / Off-boarding team members

* Maintainers with Github org admin access are responsible for managing access
permissions of different teams. They can also add/remove members in
specific teams.
* Maintainers and existing team members can onboard a new team member and onboard
the member regarding the teams duties, rules and responsibilities.
* Maintainers can also off-board a team member. In case a team member is off-boarded,
any related secrets, passwords, keys etc should also be rotated.
* If a team is completely inactive or deemed unnecessary, maintainers can
remove the team based on consensus.
