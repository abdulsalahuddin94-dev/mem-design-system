# Staging capture: PM Schedules (2026-12-15)

Read only. Signed in with the staging development user picker, theme switched on the page (attribute only, put back to Dark). Values are `getComputedStyle`, Dark | Light. Viewport 1920.

| Element (selector) | Dark bg / text / border | Light bg / text / border | Other |
|---|---|---|---|
| body | #1F1F25 / #D9E1EC | #F0F0F0 / #2B2D3B | Be Vietnam Pro 12.992 / 19.488 |
| side bar `.startbar` | #12131A / #D9E1EC | **#383C5D** / #2C2E3C | inset glow rgba(245,239,28,.49) |
| nav link | text #A1A8BD | text #FFFFFF | 13 / 20 500, radius 10, h 42 |
| nav link active | bg #EFEE52 @3%, text #7E89C1 | (staging) | |
| top bar `.topbar` | #12131A / #D9E1EC | #F7F7F7 / #2C2E3C | h 100 |
| top bar icon button | #FFFFFF @6% | #EEEEEE | 48 x 48, radius 20% |
| page title | #EFF2F6 | #2C2E3C | 20 / 24 700 |
| subtitle | #AAB0B9 | (dark text) | 14 / 16.8 |
| card | #121319 | #F5F5F5, border #A7B0C1 @17% | |
| table header th | #29292F / #D9E1EC | #6D1AFF @2% / #2B2D3B | 500, radius 12 (outer), pad 16 12 |
| table row td | #121115 / #D9E1EC | #F8F8F8 / #2B2D3B | pad 15 16 16, row border #333547 / #E2E7F1 |
| table link (PM No) | #848CC4 | #848CC4 | 600 |
| search group | #29292F | #F4F6F9 | radius 8, h 46, input border #333547 / #E2E7F1 |
| filter button | #29292F / #CFB1FF / #333645 | #F4F6F9 / #CFB1FF / #95A0C5 | radius 6.4, h 46, 500 |
| filter count badge | #CFB1FF / #000000 | same | pill, 9.7 700 |
| Reset (btn-link) | #7ADC9E (Bootstrap green) | #7E89C1 | |
| sort select | #29292F / #D9E1EC | #F4F6F9 / #2B2D3B | radius 8, h 46 |
| sort label | #94A3B8 | #94A3B8 | 500 |
| status pill (Active) | #555B7E / #D9E1EC | #FAFBFC / #2B2D3B | pill, 11 700, pad 6 12, h 23 |
| filter chip (Status: Active) | #29292F / #D9E1EC | #F4F6F9 / #3C3E4C | pill, 9.7 700 |
| btn-primary (New PM) | #7E89C1 / #FFFFFF | same | radius 6.4, h 38, pad 8.27 15.2, 500 |
| btn-light | #303231 / #F4F6F9 / #2B2D3B | #F4F6F9 / #000000 | radius 8, 600 |
| footer | #1F1F25 | #F0F0F0 | |

# Other PM pages (2026-12-15, read only, Dark and Light)
Colors not already in the PM Schedules table, per page (count of elements):
- **Dashboard:** KPI cards `rounded-4` with border #A7B0C1 @17% (Light), card header #868EC7 @1% (Dark) / #A7B0C1 @17% (Light), success icon circle #22C5AD @10%, module box #FFFFFF @3% with yellow border #F6F127 @25%, module icon #725EE0 @15%, progress #2B2E3F / #EAEFF5 with bar #878FC7 and #C3C3C3, KPI up / down text #2ECC71 / #E74C3C, title line #1E1E24 with border #DDDDDD.
- **Classifications:** table header Light #6D1AFF @2%; row actions edit #515B92 (Light), delete #E46962 (Dark) / #ED1D4E (Light).
- **Types, Doc Types:** nothing new (same as Schedules).
- **Calendar:** FullCalendar defaults, not on the DS: borders #3A4A5A / #DEE2E6, buttons text #E4E6EB / #212529, day headers #8C8FC3 @16%, more link #3498DB / #0D6EFD, events #FD7E14 and #6C757D, checkbox #373747.
- **Add PM Jobs (form):** inputs and Select2 #25262A / #F5F5F5, border #333547 / #E2E7F1, radius 6.4, height 38, padding 8.27 x 15.2; labels 12 / 500 in `sans-serif` (not Be Vietnam Pro) #9797A5 / #656D9A; card `rounded-4` border #FFFFFF @28% (Dark).
- **Active / Completed / All Jobs:** same as Schedules.
