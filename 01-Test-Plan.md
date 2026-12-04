# WanderAtlas — Manual Software Test Plan

**Project:** WanderAtlas – Trip Planner  
**Application under test:** https://wanderatlas-trip-planner.vercel.app/  
**Source / feature reference:** https://github.com/Ei359/WanderAtlas-Trip-Planner  
**Tester:** Ei Thazin Khine  
**Project type:** Self-directed software testing portfolio  
**Plan date:** 4 December 2026  
**Current status:** 37 cases recorded as Pass; evidence review pending

## 1. Project Overview

WanderAtlas is a React-based travel planning application for discovering destinations, estimating package costs, saving multiple trips, and organizing day-by-day itineraries.

The application includes 20 destinations, Essential/Explorer/Comfort packages, customizable meals, accommodation and attractions, budget limits, browser-local saved trips, itinerary planning, checklist tracking and print/PDF output.

This is a **separate QA portfolio repository**. The original WanderAtlas application repository remains unchanged.

## 2. Testing Objectives

- Verify destination discovery, searching, region filtering and navigation.
- Validate trip setup, package choices, traveler/date inputs and budget calculations.
- Test saved-trip creation, editing, reopening and browser-local persistence.
- Verify daily itinerary navigation and checklist behavior.
- Check input boundaries, mobile responsiveness, keyboard navigation and print output.
- Perform basic browser compatibility testing.
- Report only defects reproduced during actual test execution.

## 3. Testing Scope

### In Scope

- Homepage and navigation
- Destination catalog and search
- City/country searches and region filtering
- Sample Bagan trip
- Trip dates and duration
- Traveler selection
- Essential, Explorer and Comfort packages
- Meal, accommodation and attraction options
- Estimated costs and budget calculations
- Within-budget and over-budget scenarios
- Saving multiple trips
- Editing trip names and notes
- Reopening and updating saved trips
- Browser-local data persistence
- Day-by-day itineraries
- Checklist persistence
- Print/PDF preview
- Mobile layout and keyboard navigation
- Basic Microsoft Edge compatibility

### Out of Scope

- Currency conversion and custom activity creation/conflict testing, which are not included in the final 37-case suite
- Real travel bookings and payments
- Verification of actual travel or accommodation prices
- Flight purchases
- Performance and load testing
- Security penetration testing
- Cross-device synchronization
- Submission of the external contact/feedback form

## 4. Testing Approach

| Testing Method | Description |
|---|---|
| Smoke Testing | Check whether the homepage and main features are accessible. |
| Functional Testing | Verify destination discovery, trip setup, packages and saving trips. |
| Negative Testing | Test searches with no matching destinations and unsupported input values where applicable. |
| Boundary Testing | Check selectable limits for duration and traveler counts. |
| Calculation Testing | Verify estimated costs and budget differences. |
| Persistence Testing | Verify saved trips and checklist data after reopening or refreshing. |
| Usability Testing | Check mobile layout, navigation and print output. |
| Accessibility Checks | Assess basic keyboard navigation and focus behavior. |
| Compatibility Testing | Test the main workflow in Chrome and basic functionality in Edge. |

## 5. Test Environment

| Item | Details |
|---|---|
| Operating System | Windows 11 |
| Primary Browser | Google Chrome |
| Secondary Browser | Microsoft Edge |
| Testing Type | Manual Testing |
| Test Case Management | Microsoft Excel |
| Documentation | Markdown |
| Development Tools | VS Code |
| Version Control | Git and GitHub |

Exact browser versions were not recorded in the workbook.

## 6. Test Data

The testing scenarios use:

- Destinations: Singapore, Bangkok, Tokyo and Bagan
- Example arrival date: 15 January 2027
- Example duration: 3 days
- Traveler counts: 1–2 people
- Package options: Essential, Explorer and Comfort
- Fictional trip names and notes
- Example budget values
- Multiple saved Singapore trips for persistence and duplicate-destination testing

Browser-local storage should be tested in the same browser profile. A fresh private browser session can be used to check storage isolation.

## 7. Entry Criteria

Testing can begin when:

1. The WanderAtlas application is accessible.
2. Required features can be opened.
3. Test cases and expected results have been prepared.
4. Required test data is available.
5. The browser and testing environment are ready.

**Total test cases prepared: 37**

## 8. Exit Criteria

The testing cycle can be considered documented when:

1. Each test has an execution status.
2. Actual results are recorded for executed tests.
3. Execution dates are recorded accurately.
4. Confirmed defects are linked to bug reports.
5. Relevant screenshot evidence is available and matched to the correct tests.
6. The summary report matches the Excel results.
7. Remaining limitations are clearly described.

## 9. Test Deliverables

| Deliverable | Purpose |
|---|---|
| `01-Test-Plan.md` | Defines testing objectives, scope and approach. |
| `02-Test-Cases.xlsx` | Contains 37 test cases, results, statuses and execution details. |
| `03-Bug-Reports.md` | Records confirmed defects and provides a reporting template. |
| `04-Test-Summary.md` | Summarizes recorded testing results and limitations. |
| `README.md` | Introduces the QA portfolio. |
| `Screenshots/` | Contains supporting test evidence. |

## 10. Execution Rules

1. Execute each test directly in the application.
2. Record what actually happened in the **Actual Result** field.
3. Mark **Pass** only when the observed result matches the expected result.
4. Mark **Fail** when the feature does not behave as expected.
5. Mark **Blocked** when testing cannot proceed.
6. Mark **Not Run** when a test has not been executed.
7. Record the actual execution date.
8. Create a Bug ID only for a confirmed defect.
9. Capture relevant screenshots without exposing sensitive information.
10. Update the test summary when results change.

## 11. Current Testing Status

The current Excel workbook contains:

| Result | Count |
|---|---:|
| Total Test Cases | 37 |
| Pass | 37 |
| Fail | 0 |
| Blocked | 0 |
| Not Run | 0 |
| Confirmed Bugs | 0 documented |

**Recorded Pass Rate: 100% (37/37)**

These are tester-recorded results. Final evidence verification and execution-date reconciliation remain pending.

---

**Prepared by:** Ei Thazin Khine  
**Project:** WanderAtlas Manual QA Portfolio