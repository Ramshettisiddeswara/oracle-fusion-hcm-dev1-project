# DEV1 preferred-name update with HCM Data Loader

The HDL test succeeded for the existing fictional employee **FSCRHCM261210A — FscrTest LifecycleDecTen**. The saved global-name change shows **Known As: blank → FscrHDL**, effective **6 December 2026**. The employee was hired through the Fusion UI; this HDL file updated one existing name component and did not perform another hire.

This example is already applied. Preserve its accepted files and evidence; do not resubmit it merely to reproduce the demonstration.

## Verified result

| Checkpoint | Actual result |
|---|---|
| Saved employee before HDL | Exact person found and employment independently reopened; hire date 1 December 2026 |
| Dataset | `HCMWorkerPreferredName20261210.zip` |
| Content ID | `UCMFA05280042` |
| Staging | Import **Success 100%**; one imported data line, zero failed lines, one pending logical object |
| Staged identity | Worker → Person Name; `FSCRHCM261210A-GLOBAL` |
| Application result | Dataset **Load Success 100%**; one loaded object, zero failed, zero pending; target object **Load success** |
| Saved-value check | Person closed, exact employee searched again and reopened; global-name change details confirm blank → `FscrHDL` |
| Dated history | New `12/6/26 — Known As` row; original `12/1/26 — Created` row retained |
| Process requests | Import `5427051`; Load `5427072`; postprocesses `5427075` and `5427076`, all Succeeded |

HCM041 confirms final Import and Load Success 100%, one loaded object, zero failed objects and zero pending objects. A separate numeric dataset identifier was not captured; the Content ID and process request IDs are distinct. The three authored text lines below and the UI's one imported business-data line are different measures.

The [load manifest](../data/loads/20261210-preferred-name/load-manifest.json) records the payload hashes, actual parameters and outcome. The [execution log](../data/loads/20261210-preferred-name/execution-log.json) preserves the staging, submission and saved-value checkpoints. Evidence labels HCM030–HCM038 identify the operator's retained captures and readbacks; raw private material is not linked here.

## 1. Establish the existing employee and metadata

The hire was submitted after the user explicitly approved its three automatic role requests. The exact saved employee was then independently reopened. No historical employee was substituted.

Use **My Client Groups → Data Exchange → View Business Objects → Worker** to inspect the hierarchy and download the METADATA template. Review **Person Name → Attributes**, including its required fields and local/parent key alternatives. Use the exact METADATA names rather than translated display labels. Oracle explains this metadata and key review in its [business-object tutorial](https://docs.oracle.com/en/cloud/saas/human-resources/tutorial-hdl-view-business-objects/index.html).

The actual DEV1 attributes established:

| Requirement | Verified DEV1 definition | How this file satisfies it |
|---|---|---|
| Local name identity | `PersonNameId` supports user key `PersonNumber, NameType` | Supply that existing-name user key |
| Parent person identity | `PersonId` supports user key `PersonNumber` | Supply the saved person number |
| Dated change | `EffectiveStartDate` is required | `2026/12/06` |
| Intended changed value | Preferred Name is `KnownAs`, String, Required No | `FscrHDL` |
| Global-name discriminator | Actual description specifies `GLOBAL` | `NameType=GLOBAL` |

`LastName` and `LegislationCode` were marked required for **new records**. This file targets the existing global name. The actual description says `CharSetContext` need not be supplied for global names. The downloaded Overview XLSX was an unpopulated ADFDI shell; the required/key findings came from the pod's populated Attributes pages.

The accessible public Oracle HCM sources below are current, unversioned guidance. The actual DEV1 metadata establishes this example's attribute contract; the template's `V2` identifier is not a quarterly-release declaration.

## 2. Prepare the focused Worker.dat

The accepted [Worker.dat](../data/loads/20261210-preferred-name/Worker.dat) contains exactly:

```text
SET PURGE_FUTURE_CHANGES N
METADATA|PersonName|PersonNumber|NameType|EffectiveStartDate|KnownAs
MERGE|PersonName|FSCRHCM261210A|GLOBAL|2026/12/06|FscrHDL
```

| Attribute | Value | Purpose |
|---|---|---|
| `PersonNumber` | `FSCRHCM261210A` | Local-key part and reference to the existing parent |
| `NameType` | `GLOBAL` | Remaining local-key part |
| `EffectiveStartDate` | `2026/12/06` | Start of this dated change, after the saved hire |
| `KnownAs` | `FscrHDL` | Sole intended changed business attribute |

HDL uses `MERGE` for both creation and updates. The verified keys determine that this line addresses the existing global name; an invented source key could instead identify a new record. A single child can reference a parent already in the application. No Worker root/HIRE, employment, User or source-key rows were needed for this accepted load. See Oracle's [MERGE rules](https://docs.oracle.com/en/cloud/saas/human-resources/fahdl/the-merge-instruction.html) and [supported key types](https://docs.oracle.com/en/cloud/saas/human-resources/fahdl/supported-key-types.html).

Unchanged attributes are omitted; they are not cleared. `EffectiveEndDate` is optional and omitted. `SET PURGE_FUTURE_CHANGES N` preserves future dated changes; effective history must still be reviewed for the intended date. See [focused update files](https://docs.oracle.com/en/cloud/saas/human-resources/facmh/build-hcm-data-loader-files.html) and [HDL best practices](https://docs.oracle.com/en/cloud/saas/human-resources/fahdl/hcm-data-loader-best-practices.html).

## 3. Package and check the archive

The [accepted import ZIP](../data/loads/20261210-preferred-name/HCMWorkerPreferredName20261210.zip) contains **one root-level member: `Worker.dat`**. It has no enclosing project directory, screenshots or other business-object files. The text uses UTF-8 without BOM, CRLF and a final newline. Its CRC and byte-for-byte member comparison passed; 23 local preparation checks passed before upload.

| File | SHA256 |
|---|---|
| `Worker.dat` | `5f58ed945ad0b035a6646aedfcf78231ebb80a2b72ad0575fcb876aac19d3094` |
| Import ZIP | `80858e3a7f46bc52f4a17faa6cf7ee06abb6ea68f53a1928511ee7a946409e4d` |

Both files remained unchanged through the verified load. Oracle documents the `.dat` naming and root-level ZIP layout in [HDL data and ZIP files](https://docs.oracle.com/en/cloud/saas/human-resources/fahdl/hcm-data-loader-data-and-zip-files.html).

## 4. Import to staging and inspect the identity

1. Open **My Client Groups → Data Exchange → Import and Load Data → Import File**.
2. Select `HCMWorkerPreferredName20261210.zip` and retain **File Action = Import only**. **Delete source file** was unchecked in this execution.
3. Submit and locate the resulting dataset. Record Content ID `UCMFA05280042`.
4. Refresh until import finishes. HCM030/HCM031 show Import Success 100%, one successful data line, zero failed lines and one pending logical object. At that checkpoint, Load was **Not processed**.
5. Open Object Status. HCM032 shows top supplied object **Person Name** and key `FSCRHCM261210A-GLOBAL`. The user-key panel confirms `NameType=GLOBAL` and `PersonNumber=FSCRHCM261210A`.

Staging validates and groups the file; it does not establish that the preferred name is saved. Oracle distinguishes these stages in [how data is imported and loaded](https://docs.oracle.com/en/cloud/saas/human-resources/fahdl/how-data-is-imported-and-loaded.html).

## 5. Submit application Load and verify its result

The operator reviewed **Load Data Set Parameters** for the same dataset and Content ID. Captured values were **Business Object = All**, **Maximum Percentage of Errors = 100**, and **Maximum Concurrent Threads = 8**. The archive contains only Worker data. These are submission parameters; they do not demonstrate eight active threads or a performance benefit.

The operator submitted Load. HCM034 retains the resolved user-key panel; the submission itself was observed live and a confirmation toast is not visible in that saved image. HCM035 subsequently provides the decisive application result: the target row has **Import Status = Success** and **Load Status = Load success**. The complete status is in the readback; the image's rightmost status column is partly clipped.

Oracle's [start or resubmit Load instructions](https://docs.oracle.com/en/cloud/saas/human-resources/fahdl/start-or-resubmit-a-load.html) describe the separate load action. Do not treat a submission message or a completed import as equivalent to this final object result.

## 6. Independently verify the saved business change

After load success, the operator closed the employee, performed a fresh exact-person search and reopened Person. In **Name History**, HCM037 shows the new 6 December Known As change and the retained 1 December Created row.

HCM038 opens **View Change Details** for **Name Type Global Name**, effective `12/6/26`. Its table explicitly shows **Known As — Old Value blank; New Value FscrHDL**. This verifies the actual attribute and dated persistence, rather than relying on a formatted display name alone. Twelve runtime evidence checks passed. No precise baseline value had been claimed before this change-detail evidence became available.

This outcome belongs to the preferred-name HDL update. Any later employment or termination activity is a separate lifecycle action, outside this file.

## Recorded process requests and durations

HCM046 records these final **Succeeded** processes. Start/finish times and elapsed durations are copied from the pod display; **its timezone is unverified**. The timestamps have minute precision. These job durations are not host estimates, a measured hands-on effort total or an end-to-end deployment duration; do not add them to infer those measures.

| Phase / displayed process | Request ID | Pod start | Pod finish | Displayed elapsed |
|---|---|---|---|---|
| Import only — Import and Load Data | `5427051` | 12/10/26 3:09 PM | 12/10/26 3:10 PM | `00:01:41` |
| Application Load — Import and Load Data | `5427072` | 12/10/26 3:13 PM | 12/10/26 3:14 PM | `00:00:29` |
| Manage HCM Data Loader Post Processes — Worker | `5427075` | 12/10/26 3:14 PM | 12/10/26 3:14 PM | `00:00:40` |
| Update Oracle Search Indexes with HCM Data Loader Changes | `5427076` | 12/10/26 3:14 PM | 12/10/26 3:14 PM | `00:00:19` |

## Errors and recovery

- **Import error:** inspect Failed Lines and Messages with the relevant METADATA definition. Correct the source and submit a new ZIP/dataset; retrying Load cannot restore a physical line that failed import.
- **Load error:** inspect Failed Objects, Messages, Object Status and Object Hierarchy. Fix the actual staged/source/dependency issue, then use the supported resubmit path. Do not add a new hire hierarchy or invent a new identity to work around a reference error.
- **Rollback:** the DEV1 Worker catalog reported **Roll Back Supported = No**. No rollback is promised or performed. A return to baseline would be a separately planned, correctly dated compensating change to the same verified name record, preserving its history.

See Oracle's [failure and recovery guidance](https://docs.oracle.com/en/cloud/saas/human-resources/farfh/understand-failured-and-prepare-for-recovery.html) and [import-failure correction steps](https://docs.oracle.com/en/cloud/saas/human-resources/farfh/correct-import-failures.html).
