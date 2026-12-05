# KPA-based test plan, results and defect log (AC4.3 and AC4.4 evidence)

Key performance areas (KPAs): functionality, usability, accessibility, responsiveness, compatibility, performance, privacy/security, reliability, content/SEO.

Status key: **Pass** = executed and passed; **Pending** = NOT yet executed (do not report a result); **Open** = known gap.
Automated tests ran in Node + jsdom (a simulated DOM, not a real browser). Full output: tests/TEST-LOG.md (25 pass, 0 fail, 1 open).

| Test ID | KPA | Test description | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|---|---|
| T01 | Functionality | Contact form: empty submit | Errors shown, first invalid field focused | As expected | Pass (automated) | TEST-LOG F1 |
| T02 | Functionality | Contact form: valid submit | Message says it was NOT sent | As expected | Pass (automated) | TEST-LOG F2 |
| T03 | Functionality | Appointment: invalid phone / past date | Field errors shown | As expected | Pass (automated) | TEST-LOG F3, F4 |
| T04 | Functionality | Appointment: valid data | Message says nothing booked | As expected | Pass (automated) | TEST-LOG F5 |
| T05 | Functionality | Local-date validation near midnight (simulated clock) | Local today accepted, yesterday rejected | As expected | Pass (automated) | TEST-LOG D1 |
| T06 | Functionality | Doctor "Book" pre-selects doctor | Select shows chosen doctor | As expected | Pass (automated) | TEST-LOG F6 |
| T07 | Functionality | Newsletter form valid/invalid | Errors / "not subscribed" message | As expected | Pass (automated) | TEST-LOG F7-F9 |
| T08 | Functionality | Login demo validation | Both errors on bad input | As expected | Pass (automated) | TEST-LOG F10 |
| T09 | Navigation | In-page links resolve to IDs | No missing targets | None missing | Pass (automated) | TEST-LOG H2 |
| T10 | Navigation | Smooth scrolling and active anchors in browser | Page scrolls to each section | Navigation links tested in Chrome; sections scrolled correctly (user-reported) | Pass (manual, user-reported) | Screenshots to attach |
| T11 | Accessibility | Popup focus, trap, Escape, focus return | As specified | Passed in simulation; real keyboard testing incomplete | Partial | TEST-LOG A1-A4 |
| T12 | Accessibility | Drawer open/close focus | Focus moves in, returns on close | Open, close and focus return passed in simulation; full real keyboard focus testing incomplete | Partial | TEST-LOG N1, N2 |
| T13 | Accessibility | Closed drawer not reachable by Tab | Links skipped when closed | Hidden drawer links were skipped at 375px (user-reported) | Pass (manual, user-reported) | Notes or screenshot to attach |
| T14 | Accessibility | Screen reader pass | Labels and messages announced | Narrator announced navigation links, button names, form labels and validation messages (user-reported; version not recorded) | Pass (manual, user-reported) | Notes to attach |
| T15 | Accessibility | Colour contrast audit | WCAG AA ratios | Four colour combinations checked with WebAIM, all passed AA (user-reported); complete audit still required | Partial | WebAIM results to attach |
| T16 | Accessibility | Every image has alt text | 17/17 | 17/17 | Pass (automated) | TEST-LOG H3 |
| T17 | Responsiveness | Layout at 320px | No horizontal scroll or overlap | No horizontal scrolling or overlapping content reported (user-reported) | Pass (manual, user-reported) | Screenshot to attach |
| T18 | Responsiveness | Layout at 375px | Same | No horizontal scrolling or overlapping content reported (user-reported) | Pass (manual, user-reported) | Screenshot to attach |
| T19 | Responsiveness | Layout at 768px | Same | No horizontal scrolling or overlapping content reported (user-reported) | Pass (manual, user-reported) | Screenshot to attach |
| T20 | Responsiveness | Layout at 1024px (header breakpoint) | Same | No horizontal scrolling or overlapping content reported (user-reported) | Pass (manual, user-reported) | Screenshot to attach |
| T21 | Responsiveness | Layout at 1366px | Same | No horizontal scrolling or overlapping content reported (user-reported) | Pass (manual, user-reported) | Screenshot to attach |
| T22 | Compatibility | Chrome, Firefox, Edge, Safari | Same behaviour | Checked in Edge, Firefox and Safari; Chrome used for other manual tests; versions not recorded (user-reported) | Pass (user-reported); version details missing | Versions to record |
| T23 | Performance | File sizes | Small static files | HTML 21.5 kB, CSS 11.3 kB, JS 12.1 kB (decimal kB) | Measured | wc -c |
| T24 | Performance | Lighthouse scores | Mobile targets: Performance 80+, Accessibility 90+ (NFR-03) | Mobile mode, live website, 5 Dec 2026: Performance 95, Accessibility 100, Best Practices 96, SEO 100 (user-reported). Earlier desktop run: Accessibility 100, Best Practices 96, SEO 100; performance recorded as 78 or 99, to confirm | Pass (user-reported); mobile targets met | Lighthouse screenshot to attach |
| T25 | Performance | Images load from Unsplash links | 17/17 load | All 17 loaded in image-check.html (user-reported; checked before the images were switched to direct Unsplash links, so re-run) | Pass (user-reported); re-run needed | image-check.html screenshot |
| T26 | Privacy | No data sent or stored by scripts | No network or storage calls; no form actions | None found | Pass (static code search) | grep of script.js and HTML |
| T27 | Privacy | Demonstration notices on all four forms | Notice present | Confirmed on contact, appointment, newsletter and login forms (user-reported; also present in code) | Pass (manual, user-reported) | Screenshots to attach |
| T28 | Reliability | Image fallback placeholder | Placeholder shown if an image fails | As expected | Pass (automated) | TEST-LOG I3 |
| T29 | Reliability | Photographer and source records for the Unsplash images | 17/17 recorded | 0/17 recorded | Open | IMAGE-CREDITS.md |
| T30 | Content/SEO | Title, description, one h1, no duplicate IDs | Present | Present | Pass (automated) | TEST-LOG H1, H4 |
| T31 | Content/SEO | Fictional content labelled | Labels present | Present (also confirmed by the learner) | Pass (automated) | TEST-LOG C1 |
| T33 | Content/SEO | Canonical, sitemap.xml, robots.txt in project files | Present and consistent | Present (local files only) | Pass (automated) | TEST-LOG S1 |
| T34 | Content/SEO | Live sitemap.xml and robots.txt load | Both URLs open | Both live URLs opened without a 404 error (user-reported) | Pass (manual, user-reported) | Screenshot to attach |
| T32 | Usability | Four users: book a visit, send a message, find FAQ | Tasks completed without help | Four participants reportedly completed the three tasks (user-reported) | Pass (manual, user-reported) | Keep participant notes (no private data) |

## Defect log
Defects found in the previous version of this project by code review, with fixes and retest status.

| ID | Defect | Fix | Retest |
|---|---|---|---|
| DEF-01 | Contact success message implied the message was sent and would be answered | Message now says demonstration only, not sent | Pass (T02) |
| DEF-02 | Appointment message implied a request was received | Message now says nothing booked | Pass (T04) |
| DEF-03 | Newsletter was not a form, had no label and claimed a subscription | Proper form, label, field error, honest message | Pass (T07) |
| DEF-04 | Date validation used UTC, wrong near midnight outside UTC | Uses local date | Pass in simulated clock (T05) |
| DEF-05 | Popup had no focus management, trap or focus return | Added | Pass in simulation (T11); real keyboard test Pending |
| DEF-06 | Closed mobile drawer stayed in the tab order | CSS visibility hidden when closed | Pass at 375px (T13, user-reported) |
| DEF-07 | Field errors not linked to inputs | aria-invalid and aria-describedby | Pass (T01) |
| DEF-08 | Fictional content not labelled everywhere | Badges, notes, footer disclaimer | Pass (T31) |
| DEF-09 | Images only from remote links, no licence register | Unsplash links kept as the default source; IMAGE-CREDITS.md register created; fallback placeholder added | Partly fixed; photographer and source records Open (T29) |
| DEF-10 | Header could crowd between 901 and 1024px (suspected from code) | Breakpoint moved to 1024px | Pass at 1024px only (T20, user-reported); 901 to 1023px not tested |
| DEF-11 | Image alt text and gallery photos did not match what the photos actually show (found by comparing the PDF screenshots) | Alt text rewritten to describe each photo; gallery photos re-assigned to matching captions | Alt text Pass (T16). Poor-fit photos still OPEN: see IMAGE-CREDITS.md |
| DEF-12 | Blue text colour (--sea #1e78b4) on the pale tint gave 4.23:1, below the 4.5:1 AA minimum for normal text (found by contrast calculation) | --sea set to #1b6f9f (4.87:1 on the pale tint, 5.50:1 on white) | Pass: four combinations checked with WebAIM (T15, user-reported); css/style.css checked on 5 Dec 2026 (learner-reported) |

## Remaining limitations (for AC4.4)
Manual and browser tests above are pending; no real-user testing; stock photos unverified for licence and subject; single-page site; no backend, so forms are demonstrations only.
