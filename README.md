# MakeMyTrip Website — Manual Testing Assessment

A structured **manual website testing** practice assessment focused on common travel booking journeys. This is independent educational portfolio work; it is **not** an engagement for MakeMyTrip.

## Testing objective

Review representative user journeys and validate that input handling, UI states, navigation, error messages and booking-related steps behave as expected.

| Area | Example test coverage |
| --- | --- |
| Registration and login | Form validation, missing input, incorrect credentials and user feedback |
| Flight journeys | Search forms, dates, origin/destination input and results interaction |
| Hotel journeys | Search and booking-flow UI, date/guest inputs and validation |
| UI & responsive behavior | Content, labels, interaction states and layout consistency |
| Negative scenarios | Empty or invalid fields, boundary conditions and visible error feedback |
| Basic security observations | Input handling and unexpected sensitive information visible in the interface (not a penetration test) |

## Project evidence

| Artifact | View |
| --- | --- |
| Test scenarios | [Test_Scenarios.xlsx](./Test_Documentation/Test_Scenarios.xlsx) |
| Test cases | [Test_Cases.xlsx](./Test_Documentation/Test_Cases.xlsx) |
| Defect log | [Bug_Report.xlsx](./Test_Documentation/Bug_Report.xlsx) |
| Test summary | [Test_Summary_Report.docx](./Test_Documentation/Test_Summary_Report.docx) |

The original assessment files are included, so reviewers can inspect the expected results and recorded observations directly. Findings describe the particular testing session and may not reproduce against today's production website.

## Test approach

1. Identify user journeys and acceptance criteria.
2. Write manual test scenarios and detailed steps with expected behavior.
3. Execute positive and negative cases in a browser.
4. Document reproducible findings with expected-versus-actual results.
5. Summarize coverage, outcomes and limitations.

### Scope and limitations

- **Manual testing only.** This repository does not claim an automated test suite.
- This is **website** testing, not testing an Android/iOS application.
- It is not a certification of the public site's quality, security or current behavior.
- No production credentials, private customer data or live payment information should be uploaded.

**Prepared by:** Kalp Shah — Manual QA Tester

[Portfolio](https://kalpshahtester.github.io/) · [GitHub profile](https://github.com/kalpshahtester)
