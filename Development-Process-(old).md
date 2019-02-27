# Development Process

## Meetings

The team meets weekly on a fixed hour. Weekly meetings have the following goals:


- Review, discuss and refine new issues that have been proposed.
- Share retrospective on closed issues.
- Expose development / resolution plans and progresses for ongoing tickets.
- Share updates or news affecting the team (e.g. holidays, trainings).


## Reporting

After each weekly meeting, a snapshot of the current efforts is dumped into:

[weekly reports](https://github.com/input-output-hk/cardano-wallet/tree/weekly-reports)


These collects issues closed and in progress and provides computed time estimates delivery for milestones.


## Software Development 

Software evolutions are recorded in the form of architectural decision records.
Those decisions are discussed with the team and gives an efficient and minimal
way of documenting decisions and organizing the work. They are made of several
sections completed at different stages. Part of the development may also
include bug fixing.

### ADR

> [ADR Template](https://raw.githubusercontent.com/input-output-hk/cardano-wallet/develop/.github/ISSUE_TEMPLATE/adr.md)


```
|************| |**********| |**********| |*************| |********| |**********|
| New Issues | | Proposed | | Accepted | | In Progress | |   QA   | |  Closed  |
|------------| |----------| |----------| |-------------| |--------| |----------|
|            | |          | |          | |             | |        | |          |
|    ...    ---->   ...  ---->   ...  ---->    ...    ---->  ... ---->   ...   |
|____________| |__________| |__________| |_____________| |________| |__________|
```

1. ADR is created, _Context_, _Decision_ and _Acceptance Criterias_ sections are filled-in.
2. **When ready**, ADR is moved to "Proposed", ![][PROPOSED] added.
3. **During weekly meetings**, ADR is reviewed by the team.  
4. **If accepted** 
    1. _Context_, _Decision_ & _Acceptance Criterias_ are adjusted as needed.
    2. _Estimate_ is updated<sup>1</sup> by the team.
    3. ADR is moved to "Accepted", ![][PROPOSED] removed, ![][ACCEPTED] added.
    4. **Once selected**<sup>2</sup>, ADR is moved to "In Progress", _Assignees_ is updated.
    5. **Shortly after**,  _Development Plan_ updated & _Estimate_  adjusted<sup>1</sup> (if necessary) by assignees.
    6. _PR_ & _QA_ sections are updated by assignees during development.
    8. **Once requirements are covered**, ADR is moved to "QA", _Assignees_ is updated.
    10. **If accepted** (by QA)
        1. ADR is closed, ![][RETROSPECTIVE] added.
        2. **Shortly after**, _Retrospective_ is completed by assignees.
        3. **During weekly meetings**, retrospectives are discussed, ![][RETROSPECTIVE] removed.
    11. **If judged necessary** (by QA)
        1. ADR is moved back to "In Progress", assignees are notified, back to `4.v`
5. If rejected
    1. ADR is closed, ![][PROPOSED] removed, ![][REJECTED] added.  


> NOTE<sup>1</sup>  
> If estimate is greater than or equal to 21, the ADR is rejected and should be split across smaller ADRs.
>
> NOTE<sup>2</sup>  
> Only issues figuring in a an ongoing milestone can be selected. Milestones
> are defined and filled according to product needs. 


### Bugs

> [Bugs Template](https://raw.githubusercontent.com/input-output-hk/cardano-wallet/develop/.github/ISSUE_TEMPLATE/bug_report.md)


```
|**********| |*************| |********| |**********|
| Accepted | | In Progress | |   QA   | |  Closed  |
|----------| |-------------| |--------| |----------|
|          | |             | |        | |          |
|    ...  ---->    ...    ---->  ... ---->   ...   |
|__________| |_____________| |________| |__________|
```

1. Bug is created, _Context_ & _Steps to Reproduce_ sections are filled-in.
2. Bug is moved to "Accepted", ![][BUG] added.
3. **Once selected**<sup>1</sup>, bug is moved "In Progress", _Assignees_ is updated.
4. **Shortly after**, _Resolution Plan_ & _Estimate_ are updated.
5. _PR_ & _QA_ sections are updated by assignee during development.
6. **Once fixed**, bug is moved to "QA", _Assignees_ is updated.
7. **If accepted** (by QA)
    1. Bug is closed, ![][RETROSPECTIVE] added.
    2. **Shortly after**, _Retrospective_ is completed by assignees.
    3. **During weekly meetings**, retrospectives are discussed, ![][RETROSPECTIVE] removed.
8. **If judged necessary** (by QA)
    1. Bug is moved back to "In Progress", assignee is notified, back to `4`

> NOTE<sup>1</sup>  
> Only issues figuring in an ongoing milestone can be selected. Milestones
> are defined and filled according to product needs. 


## Note on Estimates

When discussing a proposal, engineers are expected to give an estimate for a
ticket in terms of points. Points aren't equal to days. Instead, they represent
a value upon which the team will build a common understanding. 8 points for a
team might mean 25 days of work; it might mean 2 days for another.

So, instead of giving time estimates that are somewhat hard to come up with,
the team is asked to give an estimate of the task difficulty. ZenHub then gives
us tools to measure the team velocity and to give time estimates according to
the past. Results should become more and more accurate as the team become
better at breaking down tasks and assessing their difficulty.

In addition, the team is invited to use dedicated apps for point assignation to
prevent members from influencing each others, for instance:

https://www.pointingpoker.com/


[PROPOSED]: ./Development-Process/PROPOSED.svg
[ACCEPTED]: ./Development-Process/ACCEPTED.svg
[RETROSPECTIVE]: ./Development-Process/RETROSPECTIVE.svg
[REJECTED]: ./Development-Process/REJECTED.svg
[BUG]: ./Development-Process/BUG.svg