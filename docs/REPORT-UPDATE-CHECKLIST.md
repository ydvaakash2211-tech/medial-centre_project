# Report update checklist (your 20-page PDF vs. the current website)

Everything the report says must exist in the website, or be marked as a recommendation. These are the differences I found. Tick each when fixed.

## A. Statements that no longer match the website
1. **Section 3.4** says success messages are "Thank you for subscribing" and "appointment request has been received (demo)". The site now says: newsletter "...you have not been subscribed"; appointment "No appointment has been booked"; contact "passed validation but was NOT sent". Update 3.4, FR-08 to FR-10 acceptance conditions, and 3.2 if needed.
2. **FAQ added:** the header, drawer and footer now include an FAQ link and a FAQ section. The report's section inventory (4.1), sitemap (4.2), wireframes (header shows 5 links) and "five main sections" do not mention it. Either add FAQ to the report, or ask me to remove the FAQ link from the nav.
3. **Other additions not in the report:** Fictional-profile badges on doctor cards, "Request an appointment" link on each service card, Book buttons pre-select the doctor, popup has a Book link, focus management in popup and drawer. Add to the relevant requirements only if you describe them as implemented.
4. **Section 5** says wireframes are "schematic... rather than literal screenshots", but WF-D01 to WF-D08 are screenshots. Reword (annotated screenshots) or label honestly.

## B. Figure and wording errors
5. WF-D05 caption says "Fig: service page" but shows the Gallery.
6. WF-D08 (and "Figure 8") shows only the footer, but the annotations describe testimonial, newsletter and dialog. Replace with a correct screenshot or fix the text.
7. WF-D01 hero shows readable signage of a real hospital facility; it is not a Malta hospital. Replace the photo, or say it is a stock photo of an unrelated building.
8. Missing spaces: "fictionalprofile", "safetyinformation", "date andoptional", "backdroptap", "aplaceholder", "does notcover", "Fig:Home page". Run a spell check.
9. NFR-01 and the mobile wireframes use **367 px**; my test plan uses **375 px**. Choose one and use it everywhere.

## C. Evidence still missing (AC4.2 to AC4.4)
10. Real screenshots of the updated site: desktop and mobile (320/375/768/1024/1366), the open drawer, popup, an error state and a success state.
11. Execute the pending tests in docs/KPA-TEST-PLAN.md and paste real results. Do not report results you did not obtain. 7.2 still says testing is "to be evidenced separately": remove that once done.
12. Write the evaluation (AC4.4) from those results, using the defect log.
13. Update 3.4 and Appendix A to say images load local-first with a remote fallback, and attach IMAGE-CREDITS.md details (photographer, URL, download date).

## D. Administration (ask your study centre)
14. Cover sheet: MQF Level 5, unit J/650/3386. Marking sheet: OTHM Level 4 Diploma, Q/N 610/1191/5, unit H/650/3385. Confirm which is correct. The tutor signature is blank.
15. The cover sheet declares the work is your own original work. LO1 to LO3 must therefore be in your own words, with references.

## E. LO1 to LO3: what each criterion asks (write in your own words, with references)
- **1.1 Explain** modern web and mobile technologies and frameworks. Cover: front-end (HTML5, CSS3, JavaScript, React/Vue/Angular), back-end, mobile (native vs cross-platform vs PWA), responsive design.
- **1.2 Evaluate** their impact on design, functionality and management. Give pros and cons, with a verdict.
- **1.3 Review** the impact of website design on search results. Think: structure, speed, mobile-friendliness, content, accessibility.
- **1.4 Explain** SEO techniques to improve ranking. Cover: keywords, titles/meta, headings, alt text, sitemap, speed, links. You may point to what your site really does (see ASSESSMENT-MAP.md).
- **2.1 Explain** design flexibility, performance, functionality, UX, UI. Define each, then give examples.
- **2.2 Evaluate** tools, techniques and languages for custom-built sites (editors, version control, frameworks, languages). Give a judgement.
- **2.3 Evaluate** CMS use (e.g. WordPress): benefits, limits, cost, security, control.
- **2.4 Explain** considerations, limitations and benefits of website design platforms (builders, CMS, hand-coding, hosting).
- **3.1 Describe** tools for multimedia content (images, video, audio, animation, graphics), including formats and optimisation.
- **3.2 Explain** regulatory and ethical considerations (copyright and licensing, data protection/GDPR, accessibility law, consent, misleading content). Use your image-licensing and fictional-labelling work as examples.
