# Development Process

## Motivation

With `cardano-sl`, we experienced a rather heavy development process with
systemic issues. This partly (and mainly) motivated the wallet team to detach
its work stream from `cardano-sl` and to exist as an independent repository 
and structure. This document ought to be brief and to describe in a few words 
the new development process of `cardano-wallet`.

Beside, the development process exposed in this document is somewhat flexible.
It includes retrospective sessions where it is possible for developers and PMs
to look back on the process and make it evolve as the project progresses.

## Organization

#### ZenHub / GitHub

The team (and anyone who wants to keep track of the team's progress) is asked
to install [ZenHub](https://www.zenhub.com/). All the development,
documentation, decisions and project management will happen on GitHub (put on
steroïds) with ZenHub.

- Latest code is versioned and maintained on the [develop branch](https://github.com/input-output-hk/cardano-wallet/tree/develop) 
- CI is hosted on [Travis](https://travis-ci.org/) and defined from [.travis.yml](https://github.com/input-output-hk/cardano-wallet/blob/develop/.travis.yml)
- The project tasks, milestones and progresses are tracked on the [ZenHub board](https://github.com/input-output-hk/cardano-wallet/milestone/1#workspaces/cardano-wallet-5bcecc704b5806bc2bee55ac/boards?repos=154148239)
- Documentation and guides are maintained on the [Wiki](https://github.com/input-output-hk/cardano-wallet/wiki)


#### Meetings

The team meets weekly on a fixed hour. For now, meetings will be split in two:

- A first half an hour dedicated to Wallet Decoupling
- Another half an hour dedicated to Address Derivation à la BIP-44

With those meetings, we aim for achieving the following things:

- Review, discuss and refine new issues that have been "PROPOSED"
- Review, discuss and refine closed issues that are labelled "RETROSPECTIVE"

The retrospective could possibly give birth to new issues which will be defined
outside of the meeting. If an issue is judged too complex it will be skipped
and moved to another meeting in order to keep the weekly meetings efficient.

Ultimately, we may collect retrospectives of each week into dedicated markdown
documents. To help project managers keeping track of progresses. 

This is also the right time to communicate on sporadic events such as leaves.

## Issues

First of all, tickets opened on `cardano-wallet` can be of two flavours:

- An Architectural Decision Report (a.k.a ADR)
- A Bug Report

ADR gives us an efficient and minimal way of documenting architectural
decisions and, at the same time, a clear way to expose requirements to
developers. In the long run, it help understanding and following the technical
decisions taken throughout the project's life.

### ADR Structure

The [default GitHub's issue
template](https://github.com/input-output-hk/cardano-wallet/blob/develop/.github/ISSUE_TEMPLATE/adr.md)
defines the structure for an ADR. This outlines the following sections:

##### Context

> What is the issue that we are seeing that is motivating this decision or
> change. Give any elements that help understanding where this issue comes from.
> Leave no room for suggestions or implicit deduction.


##### Decision

> Give details about the architectural decision and what it is doing. Be
> extensive: use schemas and references when possible. Do not hesitate to use
> schemas and references when possible.


##### Acceptance Criteria

> Use standard vocabulary to describe requirement levels RFC-2119:
> Must-Should-May.  e.g.: The API _must_ support creation of wallets through a
> dedicated endpoint. In brief:
> 
> - _MUST_ is a synonym for **required**
> - _SHOULD_ is a synonym for **recommended**
> - _MAY_ is a synonym for **appreciated**
> 
> We want acceptance criteria to be numbered such that we can refer to them in the future.
> For example:
> 
> 1. - [ ] We _MUST_ deliver well-crafted softwares.
> 2. - [ ] We _SHOULD_ enjoy our work and be proud of our efforts.
> 3. - [ ] We _MAY_ drink coffee or tea while working.

##### PR 

> List of all PRs related to this ticket.

##### QA

> How are we covering acceptance criteria. Developers are expected to
> give details here about how the above acceptance criteria are covered.
> This could be through automated unit, nightly or integration tests or, 
> via a list of manual steps to accomplish. 

##### Retrospective

> What becomes easier or more difficult to do because of this change. What
> direct or indirect consequences this change had on the project.

Do not underestimate the importance of having well-written context, decisions
and acceptance criteria. Beside documentation, this also serves a design
purpose and ultimately help developers getting to work efficiently on the right
problems.

### ADR States 

An ADR can be in either of the following states:

- PROPOSED: When a ticket is opened and have to be discussed with the team.
- ACCEPTED: When a ticket have been accepted after discussion and possible refinements.
- REJECTED: When a ticket is rejected, superseded or become obsolete.

These states are assigned using Github labels:

![](Development-Process/labels.png)

### Lifecycle

[ZenHub's board](https://github.com/input-output-hk/cardano-wallet#workspaces/cardano-wallet-5bcecc704b5806bc2bee55ac/boards) gives us the ability to track progresses on ADR via a Kanban board.

```
|************| |**********| |**********| |*************| |********|
| New Issues | | Proposed | | Accepted | | In Progress | | Closed | 
|------------| |----------| |----------| |-------------| |--------|
|            | |          | |          | |             | |        |
|    ...    ---->   ...  ---->   ...  ---->    ...    ---->  ...  |
|____________| |__________| |__________| |_____________| |________|
```

1. **(New Issues)** New ADR or Bugs appears here until they're completed and ready
   to move to other sections.

2. **(Proposed)** When an ADR is created and a proposal is made (PROPOSED state).
   At this stage, we have defined the first three sections of an ADR (Context,
   Decision, Acceptance Criteria) and the ADR is ready to be proposed. 

3. **(Accepted)** Once ACCEPTED but not yet assigned, tickets move into the backlog. 
   At this point, the content of the first three sections becomes immutable. 

4. **(In Progress)** Here lies ADR that are being worked on and that has been selected
   from the _Accepted_ section. Note that ZenHub allows us to define dependencies
   between tasks and this is observable from the board view. Tasks that are blocked 
   are identified with a "forbidden sign" symbol (🚫), whereas tasks that are blocking
   others are identified with a "warning sign" (⚠). 
   
   > Note: there's no reason why a given ticket would be tackled by a single PR.
   > It is preferable for developers to make PRs often (e.g. once a day) and review
   > their work often. As they do so however, they're expected to update the "PR"
   > section of the underlying ADR.

5. **(Closed)** Once tickets are closed, they land in this section. Note that
   this is different from _Done_ as a retrospective on the ticket still has to
   occur. Hence, when moving from *In Progress* to *Closed*, developers are
   expected to also attach a label "RESTROSPECTIVE" which will be removed later
   when the "retrospective" section if discussed and filled in.  Developers are
   expected to add a few items in retrospective prior to retrospective meetings to
   help the discussion.

![](Development-Process/board.png)


### Estimation

When discussing a proposal, developers are expected to give an estimate for a
ticket in terms of points. Points aren't equal to days. Instead, they represent a
value upon which the team will build a common understanding. 8 points for a
team might mean 25 days of work; it might mean 2 days for another. 

So, instead of giving time estimates that are somewhat hard to come up with
from a developer perspective, the team is asked to give an estimate of the task
difficulty. ZenHub then gives us tools to measure the team velocity and give
time estimates according to the past. Results should become more and more
accurate as the team become better at breaking down tasks and assessing
difficulty.

In addition, the team is invited to use dedicated apps for point assignation to
prevent members from influencing each others, for instance:

https://www.pointingpoker.com/


### Bug Report 

TODO
