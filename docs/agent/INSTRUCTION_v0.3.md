# INSTRUCTION v0.3 — Find and Fix Retention Records

## Goal
Extend the v0.2 retention-record application so a user can find an existing medical-record entry, identify the correct entry, and update its retention status safely.

## General rules
- Work only on the v0.3 feature in this branch. Keep the application simple and consistent with the existing v0.2 interface and storage approach.
- All records and patient numbers used for development, screenshots, and testing must be fictional. Never use real patient data.
- Do not add a delete feature.
- Preserve existing v0.2 records and make sure v0.3 continues to use the existing persistence approach.

## Required screens and states

### Screen 1 — Start / empty list
- When there are no saved records, show an empty-list state.
- Show this exact message: `Belum ada berkas RM yang tersimpan.`
- Do not show a blank or misleading results table as if records exist.
- When records exist, show the record list described in Screen 2.

### Screen 2 — Find / results list
- Display saved retention records in a list or table.
- Show at least these fields for every row:
  - No. RM
  - Tanggal Kunjungan Terakhir
  - Tanggal Jatuh Tempo Retensi
  - Status Retensi
- Show at least two identifying details in each row (No. RM and Tanggal Kunjungan Terakhir) so the user can tell similar records apart.
- Sort records by Tanggal Jatuh Tempo Retensi, with the oldest due date first.
- Make overdue records visually stand out with a clear label or styling.
- Provide a search field that accepts a partial No. RM. Search must be case-insensitive; for example, `rm-0001` must find `RM-0001`.
- Provide a Status Retensi filter with these options: Semua Status, Menunggu, Siap Retensi, and Selesai Retensi.
- Search and status filter must work together. Changing or clearing the filter must not unexpectedly erase the search text.
- If there are no records at all, use the empty-list state in Screen 1.
- If records exist but the current search/filter combination finds none, use Screen 3.

### Screen 3 — Find / no matching result
- When a search/filter combination returns no matching record, show this exact message, replacing the example with the actual search text:
  `Tidak ada berkas "RM-00012". Periksa nomornya atau hapus filter status.`
- Keep the entered search text and selected status filter visible so the user can correct them.
- Provide a clear way to remove the status filter or edit the search text.
- Do not confuse this state with the empty-list state: this state means records exist, but none match the current criteria.

### Screen 4 — Fix / edit form (not yet saved)
- Let the user select a record from the results list and open its edit form.
- The edit form must be pre-filled with the selected record's existing values, including No. RM and current Status Retensi.
- Allow the user to change Status Retensi only for this v0.3 task. Do not accidentally change another record.
- Available status values are exactly:
  - Menunggu
  - Siap Retensi
  - Selesai Retensi
- Provide a Cancel action and a Save action.
- When Cancel is selected, do not save any edits. Return to the results list with the previous search text and status filter retained.
- Show this exact message after cancelling:
  `Perubahan status dibatalkan. Status berkas tetap {status}.`
  Replace `{status}` with the record's unchanged status.
- If saving fails, keep the edit form open, do not change the stored record, and show this exact message:
  `Perubahan belum tersimpan. Silakan coba lagi.`
- Do not show the successful-save message unless the change has actually been saved.

### Screen 5 — Confirm / saved successfully
- After a successful save, show this exact message pattern:
  `Berkas RM-0001: status Menunggu → Siap Retensi.`
- Replace the example No. RM, old status, and new status with the actual values.
- Return to or refresh the results list so it displays the updated status.
- Keep the current search text and status filter where possible. If the changed record no longer matches the selected status filter, explain that it is no longer in the filtered results rather than showing stale data.
- The updated status must remain correct after the page is refreshed.

## Test data
- Test with at least three fictional records.
- At least two records must have the same Tanggal Kunjungan Terakhir.
- Include at least one overdue record and records with different retention statuses so sorting, overdue highlighting, search, and filtering can be checked.
- Do not use real patient names, numbers, or other real patient information.

## Required user journey
1. **Start:** Open the application. Verify the empty-list message when there are no records; otherwise verify the records list appears.
2. **Find:** Search using a partial No. RM. Verify that search is case-insensitive.
3. **Filter:** Apply a status filter while the search text is still present. Verify both criteria work together. Clear the filter and verify results update.
4. **Tell apart:** Check that each result row shows both No. RM and Tanggal Kunjungan Terakhir (and the due date and status) so the intended record can be identified.
5. **Fix:** Open one result. Verify the form is pre-filled. Change the status and select Cancel. Verify that the stored status did not change and that the previous search/filter are retained.
6. **Confirm:** Open the same record again, choose a different status, and Save. Verify the exact old-to-new confirmation message and that the list shows the new status.
7. **Refresh:** Refresh the browser and verify the updated status is still saved.
8. **No match:** Enter a search text that does not match any record. Verify the exact no-match message and that the search/filter controls remain usable.

## Acceptance checks
Record the actual outcome of each check in the PR description, one line per check:
1. At least three fictional records are present; at least two have the same last-visit date.
2. List order is oldest retention due date first, and overdue records are visually distinguishable.
3. Partial No. RM search is case-insensitive; status filter works alone and together with search; the exact no-match message appears.
4. Each row shows enough identifiers to tell records apart; the edit form is pre-filled; Cancel leaves stored data unchanged and Back/return retains the search and filter.
5. Save changes the selected record only, shows the exact No. RM and old-to-new status message, updates the list, and remains saved after refresh.

Use `PASS`, `FAIL`, or `NOT TESTED` honestly for each check. Do not mark a check PASS unless it was actually tested. If a check fails, describe the problem and do not hide it.

## Out of scope
- Deleting medical-record entries.
- Using real patient information.
- Changing unrelated v0.2 fields or building unrelated features.

## Completion
- Update `AI_LOG.md` with the actual work performed, tests run, results, and limitations.
- Do not claim a test passed unless it was actually performed.
- Open or update the v0.3 pull request and include the five acceptance-check results above.
