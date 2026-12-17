# Metal3 Release & Signal Team

## Overview

This document introduces the concept of Metal3 release team.
The release team serves the following purposes:

- Share information about how the release team is organized, assembled, and how
  one can become a member of the release team.
- Define the release team responsibilities.
- Provide a guide to the community members on how to engage with the release
  activities
- Spreads the workload from few maintainers to bigger task organized group.

**Note**: this document is intended to explain the release team. For information
about the release process, refer to [Releasing in Metal3](https://github.com/metal3-io/metal3-docs/blob/main/processes/releasing.md).

## Duration of Term

The term in release team will last approximately four months and aligns with one
minor release cycle. A cycle starts from previous minor release and ends after
creating a new minor release.

There is no limit to the number of terms a release team member can serve. It is
possible to be a release team member for multiple consecutive terms or re-join
the team again after a period of absence from the team.

## Team Roles

The team has following roles:

- Release lead (only one person per cycle, short form RL)
- Release coordinator(s) (short form: coordinator)
- CI signal lead (only one person per cycle, short form CIL)
- CI signal tracker(s) (short form: tracker)

## Specific Responsibilities

The Release lead is also a Release coordinator. The CI signal lead is also
a CI signal tracker.

The Release lead is responsible for making sure
all the responsibilities of the Release coordinators are being fulfilled and
also acts as a coordinator.

The CI signal lead is responsible for making sure
all the responsibilities of the CI signal trackers are being fulfilled and
also acts as a tracker.

The Release lead and the CI signal lead are also responsible for keeping this
document up to date.

All the roles are responsible to coordinate with all other roles in a timely
manner to ensure the success of the release.

As a rule of thumb, the release & signal team ensures that the CI is ready for
a release at all times, so that a release can be cut whenever it is needed.

### Release coordinators

- Publish patch releases as often as needed. Usually, but not limited to, a week
  after CAPI and/or Ironic release.
- Release a minor version every 4 months by default, usually following CAPI
  release cycle, or as often as needed.
- Create and publish beta and release candidates.
- Communicate the published releases to the community.
- Create the release branch before the release is finalized.
- Make sure the CI signal is green or yellow before a release, and confirm it
  with the CI signal trackers.
- Set up and verify the automation for the release branches.
- Manage and communicate the feature freeze periods leading up to the releases.
- Ensure that only eligible pull requests are cherry picked to release branches.
- Maintain and improve release related documentation, issue tracking etc...
- Maintain and improve release automation, tooling & related developer docs.
- Track tasks needed to ensure compatibility with upstream components for
  the upcoming release(es) e.g. K8s, CAPI, Ironic etc...
- Make sure milestones contain only Issues/PRs relevant for the given release.
- Coordinate with code owners & authors who have pending issues/PRs
  under a milestone that is relevant for the particular release.
  The goal is to reach a compromise where the release can progress on schedule
  but as much of the goals of the milestone are reached as possible.
- Make sure that at least 2 maintainers are available to lgtm and approve PRs
  during the release days, so the release timeline is not disturbed by delayed
  approvals. Confirm their availability beforehand.
- Assemble the release & signal team for the next cycle, so that it is in place
  by the beginning of the next cycle or shortly after its start (Release lead
  responsibility, together with the CIL; see [Team Selection](#team-selection)).
- Provide written public and transparent post-cycle retrospective report on
  the release activities done during the cycle with improvement suggestions for
  the next cycle if there are any. (what went well, what went wrong, what should
  be improved)

### CI Signal trackers

- The responsibility of the trackers is to monitor the CI continuously.
- The goal is to report CI issues in time and to the relevant maintainers and
  contributors so that the CI issues affecting development and release workflows
  would be mitigated as much as possible.
- Setup CI&CD jobs, jobs for new releases, cleanup of old jobs etc.
- If determined that the issue originates from the infrastructure platform
  which hosts the Metal3 CI ecosystem, the trackers report it to the
  lead who has access to further investigate.
- The trackers are not required to have, and won't be granted elevated
  permissions to the infrastructure platform when taking on the tracker role.
- Trackers are not responsible to solve all the CI issues, trackers are
  encouraged to try but their main task is to find people who can fix or
  mitigate the issue and inform them.
- Trackers are expected to monitor the progress of the CI fixes/mitigations
  and keep the CI signal green.

#### How to determine the CI signal

- **Flaky:** A job fails intermittently, there is a chance that it succeeds.
  A job that fails more than 3 times in its last 10 runs is flaky.
- **Failing:** A job fails consistently.

The overall CI signal is one of:

- **Green:** No monitored job is flaky or failing.
- **Yellow:** There are flaky and/or failing jobs, but the release activities
  are not blocked.
- **Red:** There are flaky and/or failing jobs that block the release
  activities.
- **Purple:** Development on main is blocked, as PR tests and/or other CI
  automation are not running.
- **Outage:** The CI is totally unresponsive.

Signals can be combined, for example Red+Purple is valid when neither the
release work nor the development work on main can continue.

For any flaky or failing job, contact the maintainers and contributors to
determine whether it blocks the release activities. Once the issue is fixed or
deemed acceptable, the job is removed from the list of failing jobs in the
next report.

#### Report the CI signal to the release team

- Trackers report the current CI signal to the release team (coordinators and
  the RL).

## Team Repository Permissions

### RL & Coordinators

- Coordinators are members of the `metal3_release_team` GitHub team, which
  grants the permissions below.
- Cherry pick commits to release branches.
- Run tests
- Create and publish draft releases.

### Trackers

- No elevated permissions, all contributors should be able to push changes
  to CI pipelines, if some changes require e.g. introduction of new
  credentials or testing in a staging environment, then the CIL will help
  with that.
- Tracker(s) might be granted a limited set of elevated permissions for a
  temporary period in a scenario that is deemed emergency by the CIL
  or other infrastructure owning maintainers (based on who is available).

### CIL

- CIL is a maintainer with elevated privileges to the Metal3 infra, i.e. one of
  the Infra owners (see [Contributor Roles](CONTRIBUTOR-ROLE.md)).
- CI signal team members and the Infra owners must join the `metal3-ci` Google
  group (`metal3-ci@googlegroups.com`).

## Team Selection

- RL selection happens when the current RL is unable or unwilling to continue
  the role, or when the Maintainers decide to replace the RL, for example
  because the RL is unresponsive or does not follow the
  [Code of Conduct](CODE_OF_CONDUCT.md).
- The RL is selected from coordinators of the last two release cycle who
  nominated themselves for the role.
  The new RL is selected by the prior RL, the current CIL or the Maintainers,
  in this descending priority order based on who is available to make the
  decision. If the RL is replaced by the Maintainers, the outgoing RL is
  skipped.
- CIL selection happens when the current CIL is unable or unwilling to continue
  the role, or when the Maintainers decide to replace the CIL for the same
  reasons as for the RL.
- The new CIL is selected by the prior CIL, the current RL or the Maintainers,
  in this descending priority order based on who is available to make the
  decision. If the CIL is replaced by the Maintainers, the outgoing CIL is
  skipped.
- The CIL role can be fulfilled only by a maintainer who has elevated
  access rights and understanding of the Metal3 infra. (One of the Infra owners)
- The release & signal team is assembled by the RL and the CIL from volunteers.
  The team is assembled by the beginning of the next release cycle or shortly
  after the start of the cycle. A call for
  volunteers will be made through the usual communication channels
  (community meeting, Slack, mailing list, etc.).

The team is looking for volunteers who meet the following criteria:

- Are Metal3 Org members.
- Can commit to the amount of time required across the release cycle.
- Are enthusiastic about being on the release & signal team.
- Prior experience contributing to Metal3 or other CNCF project
  releases is an advantage, but not mandatory.

There is no upper limit on the amount of coordinators or trackers that can
participate, but the RL and CIL is allowed to limit the team size in case the
number of volunteers exceed the number of participants that either
the RL or CIL is comfortable working with.

The goal of the RL and the CIL is to make a capable release & signal team
and give the opportunity for a diverse group of people to participate
in each release cycle. In order to give a chance to participate for the
widest possible group of people, the RL and CIL reassemble the
team for each cycle, by the beginning of the cycle or shortly after its start.
As part of the reassembly the RL and CIL
may not re-select trackers and/or coordinators in order to give a chance to
new first time participants or to provide opportunity for contributors to re-join
after a considerable period of absence.

- Only human beings are allowed to join the release & signal team, non-human
  intelligence is not welcome.

## Time Commitment

As coordinator you should expect to spend approximately 4-8 hours during patch
release weeks and during the last four weeks of the cycle (when doing
work related to minor release).

As tracker the time commitment is based on the state of the CI, but you
are expected to check the state of the CI every week during the cycle if
possible multiple times and keep track of the issues and make sure the
relevant community members are alerted and kept informed.

Members are not expected to be available every week, but we expect members to
communicate their availability, so the release team can plan accordingly.

Before you volunteer to be part of a Metal3 release & signal team, please make
certain that your other personal or professional obligations don't interfere
with your commitment to the release team. Unexpected scenarios can happen
but the RL and CIL has the authority to remove members from the team
if the member is not responsive or unreliable. This decision is up to the
individual RL and CIL as ultimately they are responsible for the success of
the release.

## Why Should I Volunteer

- This is a great way to contribute to the project without having deep technical
  knowledge of the internals.
- Create relationships with other members of the community.
- Contribute to the project health.
- If your goal is to become a reviewer, this is a good gateway.
