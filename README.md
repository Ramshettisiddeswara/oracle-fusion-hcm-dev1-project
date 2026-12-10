# Oracle Fusion HCM DEV1 lifecycle and HDL example

Evidence-based demonstration in **DEV1, Oracle Fusion Cloud Applications 26D (11.13.26.10.0)**, using one fictional employee, `FSCRHCM261210A`.

The hire, email, department, job, manager and HDL preferred-name changes were saved and independently verified. **Termination failed in approval processing, and the employee remains Active – Payroll Eligible.** This repository preserves that actual result.

## Downloads

- [Step-by-step Word guide with reviewed screenshots](HCM_DEV1_Project_Step_by_Step.docx)
- [Silent screenshot-based video](HCM_DEV1_Step_by_Step_Silent.mp4)
- [Complete structured project ZIP, including the guide and video](HCM_DEV1_Project_20261210.zip)
- [Verified execution summary and remaining limitation](execution-summary.json)
- [HDL runbook](hdl-runbook.md)
- [Accepted HDL import ZIP](HCMWorkerPreferredName20261210.zip) and [Worker.dat](Worker.dat)
- [Termination issue, recovery boundaries and retest steps](termination-issue-and-retest.md)
- [Delivery manifest and checksums](delivery-manifest.json)

For the complete folder structure and working links from the Word guide to its source images and load files, download and extract the project ZIP. The direct Word and video downloads provide quick access; all screenshots are embedded in the guide.

The video uses actual reviewed screenshots, with generated presentation cards between chapters. It is silent and is not a continuous screen recording. Privacy-sensitive manager identities, account details and raw captures are excluded.

## Recorded results

| Area | Verified outcome |
|---|---|
| Hire | Saved fictional employee; assignment `EFSCRHCM261210A`, hired 1 December 2026 |
| UI changes | Email saved; Accounting department from 3 December; Auditor / JOB050 from 4 December; manager change from 5 December. Real managers are represented by aliases. |
| HDL | Existing global-name KnownAs changed from blank to `FscrHDL`, effective 6 December. Import/Load Success 100%; one loaded object, zero failed or pending. Content `UCMFA05280042`; requests `5427051`, `5427072`, `5427075`, `5427076` all Succeeded. |
| Termination | Transaction `300000055026413` failed with `BPEL_TASK_30082`: the submitting account has no supervisor in the approval hierarchy. Final saved employment remains Active – Payroll Eligible. |
| Configuration boundary | No real reporting hierarchy, supervisor or approval configuration was changed. |

The accepted HDL example is **already applied**. Do not resubmit it merely to replay the demonstration. Its keys and metadata target this existing synthetic worker; it is not a general-purpose hire template.

Termination requires an authorized administrator to assess the missing submitting-account approval prerequisite. Reconcile the failed transaction and obtain appropriate authorization before any retry. The evidence does not certify termination or automatic security-role grants.

Initial private publication verified at commit [`e365361`](https://github.com/Ramshettisiddeswara/oracle-fusion-hcm-dev1-project/commit/e365361fd0387d7f89e04f6869f9561ccc333753). See [publication receipt](github-publication.json). The refreshed project package includes that receipt; the Word and video are unchanged.
