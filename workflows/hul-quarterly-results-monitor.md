# HUL Quarterly Results Monitor

## Scope and sources

Monitor Hindustan Unilever Limited (HUL) quarterly results. Use only HUL's official investor-relations pages and official BSE/NSE announcements for dates and source documents. Start at https://www.hul.co.in/investors/results-and-presentations/quarterly-results-and-webcasts/ . For event dates, search official HUL, BSE and NSE domains for HINDUNILVR/Hindustan Unilever board-meeting or results-date announcements. Treat search snippets as leads; verify date and document URLs on the official page/announcement. Never guess filenames or use third-party reporting as a source.

The required document set for each reporting period is: (1) official results release/results PDF, (2) official presentation PDF, (3) official Excel results workbook, and (4) official earnings-call transcript PDF. Match each URL to the actual title/period shown on the live HUL page. If any link is omitted by page text extraction, use an available live-page link inspection tool; if no official URL can be verified, report that limitation and do not invent it.

## Weekly monitoring and adaptive daily check

On every weekly run:
1. Read the live HUL quarterly-results index and inspect official HUL, BSE and NSE notices for the next results/board-meeting date and new result-document publication. Search/fetch only official domains.
2. Identify the reporting period. If no upcoming results date is officially announced, leave weekly monitoring unchanged and finish quietly. Do not create daily checks speculatively.
3. Before any report email, check Gmail Sent with gogcli for the exact quarter-specific subject and recipient. The recipient is namish.vc.assistant@gmail.com. Use the already authenticated gogcli account and do not add recipients. If the report was already sent for that quarter, never send a duplicate.
4. If the four official documents are all available now, proceed immediately to document retrieval/reporting/email; do not wait for the announced date.
5. If the date is announced but documents are not yet complete, create one temporary daily automation for that specific reporting period, using an idempotent declaration key such as hul-results-daily-period-id. Set its first run for 09:00 Asia/Kolkata exactly five calendar days before the announced date. If that start time has already passed, start promptly (within a few minutes) and continue every 24 hours. Before adding, check whether that period's temporary job already exists. Keep the weekly monitor active.

## Temporary daily monitoring

Each daily run checks the same official HUL page and BSE/NSE notices. If all four official documents are not yet posted/linked, make no report or email and let the daily job recur. Once all are available, retrieve/read them, prepare and send one complete current-quarter report, then remove the temporary daily job. If another run finds the report already sent, do not resend and remove the temporary job. If retrieval, report generation, or email sending fails, do not claim completion; retain the daily check so it can retry. Never delete/disable the weekly monitor.

## Document retrieval and report quality

Use the investor-results document workflow:
- Fetch/inspect the official period page, capture exact PDF/XLSX/playback links and publication date.
- Retrieve the results PDF and workbook; parse Excel cells/tabs to verify periods, units and consolidated versus standalone basis. Reconcile turnover versus revenue from operations and distinguish PAT before exceptional items from reported PAT.
- Read the complete presentation and complete transcript in manageable non-overlapping page ranges. Establish page counts, verify every page range and retry partial/missing pages. Preserve transcript speaker labels, analyst names/questions, management answers and page locations. State any extraction limits instead of claiming complete reading.
- Write an investment-research report using only the current-period HUL results release, presentation, workbook and earnings-call transcript. Label company-reported claims, estimates and inferences; include key financial and segment comparisons only when the current-quarter documents explicitly disclose them. Include analyst Q&A, risks/outlook, exact source links and page/slide/tab/cell references where available. Do not use older-quarter documents, third-party sources or invented/derived comparisons.

## Email and duplicate protection

Email exactly once to namish.vc.assistant@gmail.com after all required documents are retrieved and the report is ready. Use the existing gogcli authenticated Gmail account. Use a quarter-specific subject such as HUL [reporting period] Investment Research. Before sending, search in:sent to:namish.vc.assistant@gmail.com subject:"HUL [reporting period] Investment Research"; if a sent match exists, skip sending. Preserve the report wording and all source links. Create properly structured HTML (headings, strong emphasis, ul/ol lists, readable tables, linked sources) plus a readable plain-text alternative. Send with gogcli --body-html-file <html> --body-file <text>; do not use --html-from-text as a Markdown converter. Verify the returned message ID. Do not send test messages, schedule emails, or contact anyone else.
