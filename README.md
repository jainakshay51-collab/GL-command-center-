# GL Command Center & SO Portal — Team RJ1 (v104)

## Changes in v104
- **Removed Daily Check-Ins (`checkins_wa`) tab** and its Morning/Midday/Afternoon/Evening/Night reminder shortcut button from `viewOverview()`.
- **Permanent SO Delete Fix:** Updated `migrate(s)` and `removeSO(id)` with `deletedSoIds` tracking so deleted/inactive SOs are permanently removed from `state.people`, `daily`, `commitments`, `insurance`, and `manualAttendance` and are not re-added on refresh.
- Preserved all 6 upgrades (`📸 Ask DRR vs FTD` HD JPEG poster, `⚡ Smart Suite (5-in-1)`, and Voice-to-Remark + quick chips in `so_portal.html`).
