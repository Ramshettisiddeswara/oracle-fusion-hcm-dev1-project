# Termination approval failure and retest plan

**The termination did not complete.** Transaction `300000055026413` was submitted for fictional employee `FSCRHCM261210A`, then the Transaction Console displayed **Failed**. A fresh exact-person search, including terminated workers and using 10 December 2026 as the effective date, still showed **Active - Payroll Eligible**, Accounting and Auditor. The overall business lifecycle therefore remains incomplete.

## Observed facts

| Checkpoint | Result |
|---|---|
| Target | Synthetic employee `FSCRHCM261210A`, assignment `EFSCRHCM261210A` |
| Submission | HCM065 confirms the request was submitted. Submission was not treated as a completed termination. |
| Transaction | `300000055026413` |
| Final workflow state | HCM068 displays **Failed** in Transaction Console. |
| Reported error | `BPEL_TASK_30082` |
| Reported routing context | `TerminationsRuleSet`, task `TerminationsApproval`, rule `TerminationsApprovalRules` |
| Reported dependency | The UI error describes a missing supervisor for the **submitting account** while evaluating the line-manager rule. Account identity is withheld. |
| Final employee check | HCM069/HCM070 show the exact employee still Active - Payroll Eligible after a fresh search. |
| Changes made to address failure | None. No hierarchy or approval-rule edit, approval bypass, recovery or retry was performed. |

The configured replacement manager on the synthetic employee had been verified earlier. That does not establish the submitting account's supervisor relationship or resolve the dependency reported by this approval rule. No broader cause is asserted beyond the actual UI error.

## Diagnostic state boundary

The downloaded diagnostic contains both pending and failed labels in different serialized sections. Those labels are not promoted to the final transaction state. The actual Transaction Console **Failed** state and independently checked active employee state govern this report.

The raw HTML remains private. This document contains only the synthetic transaction identifiers, status and sanitized error facts. It contains no account email, submitting-account identifier, real manager identity or raw diagnostic markup.

## Owner review and retest

1. An authorized HCM approvals owner should open **Navigator → Tools → Transaction Console**, locate this exact transaction and inspect its issue details, task and rule. Keep the diagnostic in the approved private support channel. Oracle describes these views in [Manage Workflow Transactions](https://docs.oracle.com/en/cloud/saas/human-resources/faucf/manage-workflow-transactions.html).
2. Confirm which supervisor reference the configured rule expects and whether the submitting account has the legitimate relationship required by the intended business design. Determine the correct resolution with the functional owner. An arbitrary manager assignment or approval bypass is not an established fix.
3. Obtain approval for any required configuration or hierarchy correction. No such correction was performed in this project.
4. Reconcile transaction `300000055026413` and the employee's current work relationship before recovery. The owner should use only a supported action available for this transaction and access level. Do not blindly submit another termination or confuse cancellation of a failed workflow process with termination of employment.
5. Record any authorized correction and recovery/resubmission as a **new retest**, with its actual request reference, approval outcome and effective date. Preserve the original failure evidence.
6. After the workflow completes, close and independently reopen the exact employee. Verify the actual termination date, work-relationship/assignment state and relevant approval history. Refresh the search with an appropriate effective date and include-terminated setting.

**Retest passes only when** the authorized transaction reaches its appropriate completed outcome and the same employee's saved employment state confirms the intended termination. Another submission message, a pending approval, or a workflow recovery action alone is insufficient. Until then, `worker_terminated` remains `false` and the termination stage remains blocked.

If further diagnosis is needed, Oracle documents how to collect the exact transaction report in [Run Diagnostics Test for a Failed Transaction](https://docs.oracle.com/en/cloud/saas/human-resources/faucf/run-diagnostics-test-for-a-failed-transaction.html). That is a possible owner action, not an additional diagnostic process executed during this project.
