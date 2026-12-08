# INSTRUCTION v0.3 — Find and Fix Retention Records

## Goal
Extend the v0.2 retention-record form so a user can find an existing medical-record entry and update its retention status.

## Scope
Work only on the v0.3 feature in this branch. Keep the application simple and consistent with the existing v0.2 interface and storage approach.

All records and patient numbers used for development, screenshots, and testing must be fictional. Do not use real patient data.

## Required features

### 1. Record list
- Display the saved retention records in a list or table.
- Show these fields for every record:
  - Medical record number (No. RM)
  - Last visit date
  - Retention due date
  - Retention status
- Sort records by retention due date, with the oldest due date first.
- Make overdue records visually stand out.

### 2. Search and status filter
- Allow the user to search using a partial medical record number.
- Allow the user to filter records by retention status.
- Search and status filter must work together.
- If no record matches, display this exact message:
  "Tidak ada berkas "RM-00012". Periksa nomornya atau hapus filter status."
- Replace RM-00012 in the message with the search text entered by the user.

### 3. Update retention status
- Let the user choose a record and change its retention status.
- The available statuses are:
  - Menunggu
  - Siap Retensi
  - Selesai Retensi
- Provide a cancel action. Cancel must leave the saved record unchanged.
- Before or when saving the change, show a confirmation message in this exact pattern:
  "Berkas RM-0001: status Menunggu → Siap Retensi."
- Replace the record number, old status, and new status with the actual values.

### 4. Test data
- Test the feature with at least three fictional records.
- At least two records must have the same last-visit date.
- Confirm that the list, sorting, overdue highlighting, partial-number search, status filter, status update, and cancel behavior work.

## Acceptance checks
1. At least three fictional records appear in the list and at least two share the same last-visit date.
2. Records are ordered by retention due date, oldest first.
3. An overdue record is visually distinguishable.
4. Partial No. RM search and status filtering work, including together; the exact no-match message is shown when appropriate.
5. A status change is saved and confirmed using the required message; cancelling leaves the original status unchanged.

## Out of scope
- Deleting medical-record entries.
- Using real patient information.
- Building unrelated features.

## Completion
Update `AI_LOG.md` with the actual work performed, tests run, results, and any limitations. Do not claim a test passed unless it was actually performed.
