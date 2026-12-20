# Nievah

<!-- sources: src/draventis/defectdojo.py, src/draventis/model.py -->

[Nievah](https://github.com/MagmaMoose/nievah) is the suite's review and issue-to-merge bot: it
plans and fixes assigned issues and opens the pull requests. It never talks to draventis. A
DAST finding reaches it in two hops: draventis writes the finding to DefectDojo,
[Ponvara](ponvara.md) files it as a GitHub issue and assigns it, and Nievah takes the issue
like any other assigned issue. Nievah needs no DefectDojo access for this.

Nievah's side of this page:
[Nievah and draventis](https://docs.magmamoose.com/nievah/integrations/draventis/).

## What crosses the boundary

All of it travels on the GitHub issue Ponvara files. Nievah reads (from its code):

| Item | Contract |
| --- | --- |
| Trigger | the `issues.assigned` webhook, for an assignee in Nievah's `ISSUE_ASSIGNEE_LOGINS`, on a repository it's allowed to work in |
| Label | `ponvara`. Nievah reads the SLA marker only from issues carrying it. |
| SLA marker | `<!-- ponvara:sla=YYYY-MM-DD -->` in the issue body |
| Link back | `Closes #<n>` (or `fixes`, `resolves`) in the fix pull request's body |

When a pull request Nievah opened closes a Ponvara issue, Nievah holds its review deadline to
the issue's SLA date: if the finding is due before the usual review window, the reminder and
escalation come earlier. That date is DefectDojo's SLA for the finding, which draventis's
upload doesn't set; DefectDojo sets it from its own SLA configuration.

Separately, Nievah keeps a catalogue of the house tools for its planner. The draventis entry
says what it owns (scheduled DAST of deployed URLs, ZAP policies, Nuclei, CronJobs, reimport
into DefectDojo) and what it doesn't (pull-request gating, source scanning, a per-PR scan,
authenticated scanning, any check against active scans on production). When a project's plan needs
something only draventis could own, Nievah's planner can file it as an issue in
`MagmaMoose/draventis`.

## Wire them together

1. Route DAST findings to repositories through [Ponvara](ponvara.md#wire-them-together).
2. Set Ponvara's `ISSUES_ASSIGNEES` to the login Nievah watches (one listed in its
   `ISSUE_ASSIGNEE_LOGINS`), and make sure issue watching is on for the target repository.

## Verify

Assignment of a Ponvara issue produces a plan from Nievah on that issue. Its fix pull request
says `Closes #<n>`, and the finding closes in DefectDojo after the next draventis scan no
longer sees it (`close_old_findings`).

## When one side is missing or fails

| Situation | Result |
| --- | --- |
| No Nievah | Ponvara's issues wait for a person. draventis is unaffected. |
| Issue assigned to a login Nievah doesn't watch | Nievah ignores it. |
| No SLA date on the finding | No marker; Nievah uses its normal review deadline. |
| The fix is merged but the scanner still finds it | The next draventis run keeps the finding active in DefectDojo. Ponvara doesn't refile a finding it already filed, so reopen the issue by hand. |

## Related

- [Integrations overview](index.md)
- [DefectDojo upload](../reference/defectdojo-upload.md)
