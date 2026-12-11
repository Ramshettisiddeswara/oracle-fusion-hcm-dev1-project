# Oracle Fusion HCM: Core HR Lifecycle & HDL Project

A practical Core HR and HCM Data Loader demonstration using one fictional employee in Oracle Fusion Cloud **26D**. English narration explains **65 captured steps**, organized into eight chapters.

**Recorded outcome:** the hire, personal and employment changes, and same-worker HDL update were saved and verified. **Termination failed in approval processing and remains unresolved.**

## Full 4K video with voice and captions

**[Download the full 4K narrated MP4](https://github.com/Ramshettisiddeswara/oracle-fusion-hcm-dev1-project/releases/download/v2026.12.11-4k/HCM_DEV1_Project_Full_4K_Narrated_Captions.mp4)** — **17 minutes 37 seconds**, English voice, burned-in English captions, **65 captured steps** and **8 chapter bookmarks**.

Download the MP4 and open it in a media player, then use full screen for detail. The existing lower-resolution Oracle UI captures are upscaled; the project titles, layout and captions are rendered at 3840 × 2160. This is a narrated screenshot presentation, not a new native-4K screen recording.

- [SRT subtitles](https://github.com/Ramshettisiddeswara/oracle-fusion-hcm-dev1-project/releases/download/v2026.12.11-4k/HCM_DEV1_Full_4K_Captions.srt) and [VTT captions](https://github.com/Ramshettisiddeswara/oracle-fusion-hcm-dev1-project/releases/download/v2026.12.11-4k/HCM_DEV1_Full_4K_Captions.vtt)
- [Full transcript](https://github.com/Ramshettisiddeswara/oracle-fusion-hcm-dev1-project/releases/download/v2026.12.11-4k/HCM_DEV1_Full_4K_Transcript.txt)
- [4K release manifest](https://github.com/Ramshettisiddeswara/oracle-fusion-hcm-dev1-project/releases/download/v2026.12.11-4k/4K_RELEASE_MANIFEST.json) and [SHA-256 checksums](https://github.com/Ramshettisiddeswara/oracle-fusion-hcm-dev1-project/releases/download/v2026.12.11-4k/SHA256SUMS_4K.txt)
- [Release page and all download files](https://github.com/Ramshettisiddeswara/oracle-fusion-hcm-dev1-project/releases/tag/v2026.12.11-4k)

## Watch the narrated project

These chapter videos are uploaded to GitHub and play here. Click **Play**, turn on the **speaker** if muted, and use **full screen** for detail. Total running time: **17 minutes 37 seconds**.

### 1. Overview and navigation

https://github.com/user-attachments/assets/1af86c3f-093d-414d-911b-3af0d159c0d5

### 2. Create the fictional employee

https://github.com/user-attachments/assets/5f87582f-026c-4ae3-9413-940ce232cdbe

### 3. Inspect HDL metadata

https://github.com/user-attachments/assets/281c2464-edbc-461b-867b-27f68207f53a

### 4. Submit and verify the hire

https://github.com/user-attachments/assets/17a4a047-52e4-450f-bab0-b4d8f829d07b

### 5. Prepare and load the HDL update

https://github.com/user-attachments/assets/8f0f7c21-0868-4fc7-92c3-286f1129f51d

### 6. Personal and employment changes

https://github.com/user-attachments/assets/89b3eb87-e8e4-4c15-a324-ea51b6c95cdf

### 7. Termination attempt and actual outcome

https://github.com/user-attachments/assets/08b1c762-0755-407d-a0b8-4e9b9088797c

### 8. Results and remaining work

https://github.com/user-attachments/assets/a5fc2d21-051e-40cf-81e9-d54f56f9d7a5

## Project files

- [Full narrated MP4 — 17 minutes 37 seconds](HCM_DEV1_Project_Narrated.mp4)
- [Narration transcript](HCM_DEV1_Narration_Transcript.txt)
- [English captions — VTT](HCM_DEV1_Narrated.vtt) and [SRT subtitles](HCM_DEV1_Narrated.srt)
- [Original Word guide — 56 pages with 65 screenshots](HCM_DEV1_Project_Step_by_Step.docx)
- [Original structured project, guide, screenshots and HDL files](HCM_DEV1_Project_20261210.zip)
- [HDL runbook](hdl-runbook.md), [accepted import ZIP](HCMWorkerPreferredName20261210.zip) and [Worker.dat](Worker.dat)
- [Recorded execution summary](execution-summary.json) and [termination issue and retest steps](termination-issue-and-retest.md)
- [Narrated media release details](narrated-release-manifest.json)

The original project ZIP preserves the initial execution package and its original media. The new narrated video, transcript and captions are supplied separately above. The presentation uses the same 65 reviewed screenshots with a new background, project-name banner and narration; generated chapter cards are clearly identified. It is a narrated presentation of captured screens, rather than a continuous desktop recording.

## Verified results

| Area | Recorded result |
|---|---|
| Fictional employee | `FSCRHCM261210A`, assignment `EFSCRHCM261210A`, India, Synergy Couriers IN LE / IN BU; hire effective 1 December 2026. |
| Core HR changes | Home email saved; department changed to Accounting, job to Auditor / JOB050, and line manager changed. Real manager identities are represented by aliases. |
| HDL update | Existing global-name Preferred Name changed to `FscrHDL`, effective 6 December. Import and Load 100% successful: one object loaded, zero failed or pending. |
| Role requests | Three automatic role requests were approved for submission. Actual role grants were not independently verified. |
| Termination | Transaction `300000055026413` failed with `BPEL_TASK_30082` because the submitting account has no supervisor in the approval hierarchy. No hierarchy or approval-rule repair or retry was performed. |
| Follow-up | A separate read-only check found the same employee still Active – Payroll Eligible as of 11 December 2026. This is distinct from the original 10 December screenshots. |

The accepted HDL example is already applied to this fictional employee. Reconcile the existing employee and failed termination before any further load or recovery attempt. The original Word guide records the initial execution; the narrated closing also explains the subsequent 11 December status check.

This training project retains configured tenant reference values, release information and execution identifiers. Raw captures, real account/manager identities, credentials and session exports are excluded from the published project package.
