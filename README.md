# Course Workload Estimator

Current app version: 3.1

This folder contains a single-file web app for helping faculty and instructional designers estimate student workload for online courses. The working app file is `index.html`. The original pre-3.1 copy is preserved as `workload-estimator-backup.html`.

## Release History

### Version 3.1 - June 9, 2026

Maintenance and operability update following prototype review.

Fixes and improvements:

- Added a credit-hours input so workload guidance scales by course credits instead of assuming every course is 3 credits.
- Updated workload guidance text to reference the calculated credit-hour target.
- Clamped invalid numeric values during calculations so negative or out-of-range entries do not produce negative workload totals.
- Marked invalid numeric fields with `aria-invalid` for better accessibility feedback.
- Reworked workload math so total workload equals independent workload plus contact workload.
- Standardized audio/video discussion-post calculations so the display, total, independent/contact split, and report stay consistent.
- Replaced popup/new-tab report generation with an in-page printable report panel.
- Added Print Report and Close Report controls for the generated report.
- Escaped report content so user-entered course names cannot inject HTML into the report.
- Consolidated calculations into a shared workload model used by both on-screen totals and the printable report.
- Hid collapsed manual-adjust and take-home exam fields with `hidden` and `aria-hidden`, improving keyboard and screen-reader behavior.
- Added `aria-expanded` and `aria-controls` to conditional field toggles.
- Moved the live workload estimates into a sticky header summary and removed the standalone floating workload estimate card. Updated June 10, 2026.
- Clarified the other-assignment checkbox label to `Count as contact hours`.
- Added `rel="noopener noreferrer"` to external links that open in a new tab.
- Changed the app version text from 3.0 to 3.1 in the page title, header, footer, and report footer.
- June 10, 2026 refinement: changed `Class Meetings` to `Synchronous Teacher-Led Meetings` in the app and report.
- June 10, 2026 refinement: separated the workload rating from the total boxes to prevent long messages from crowding the header.
- June 10, 2026 refinement: replaced the named research/design footer attribution with a source link to `Workload Estimator 2.0` and a UTK Digital Learning Faculty Support link in both the site footer and printable report.
- June 10, 2026 refinement: added a linked `Math and Approach` section explaining the formulas and calculation approach.
- June 10, 2026 refinement: moved the rating into the top information bar as a stable one-line status, beginning with `Rating: No Data`.
- June 10, 2026 refinement: added a Reset button to restore a clean starting state.
- June 10, 2026 refinement: removed the top `View Estimation Details` link and moved that reading link into the `Math and Approach` section.
- June 10, 2026 refinement: removed the bottom footer link to `Math and Approach` while keeping the expandable section on the page.

Verification completed:

- Confirmed the JavaScript parses successfully.
- Checked representative text and audio/video workload scenarios.
- Confirmed `Total = Independent + Contact`.
- Confirmed invalid negative values are flagged and clamped out of calculations.
- Confirmed collapsed manual fields remain hidden from the visible accessibility tree.
- Confirmed generated report content escapes user-entered HTML.
- Confirmed the report button opens the in-page printable report.
- Checked desktop and mobile layouts for horizontal overflow.

### Version 3.0 - February 17, 2026

Published release for prototype review.

Notes:

- Introduced the University of Tennessee-styled single-file Course Workload Estimator.
- Included research-based reading and writing rate tables based on the original Workload Estimator model.
- Included workload categories for reading, writing, videos/podcasts, discussion posts, exams, other assignments, and live class meetings.
- Included independent/contact/total workload estimates.
- Included initial printable report generation.
