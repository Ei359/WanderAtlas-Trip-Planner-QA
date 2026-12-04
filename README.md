# WanderAtlas — Manual Software Testing Portfolio

**Tester:** Ei Thazin Khine  
**Role:** Manual QA Tester — Self-Directed Project  
**Project Type:** Manual Software Testing Portfolio  
**Current Status:** 37 cases recorded as Pass; evidence verification pending

**Application Under Test:** [WanderAtlas Trip Planner](https://wanderatlas-trip-planner.vercel.app/)  
**Original Application Repository:** [WanderAtlas GitHub](https://github.com/Ei359/WanderAtlas-Trip-Planner)

## About This Project

This repository contains my manual software testing portfolio for **WanderAtlas**, a React-based travel planning application.

WanderAtlas allows users to explore destinations, customize travel packages, estimate budgets, save trips and organize itineraries.

I created this QA project to demonstrate my ability to design test cases, execute functional tests, document actual results, identify defects and prepare software testing reports.

This testing portfolio is maintained separately from the original application repository. WanderAtlas is an application I developed, and this is a self-directed QA project.

## Testing Objectives

- Verify that the application's major features work as expected.
- Test destination searching, filtering and navigation.
- Validate travel dates, traveler counts and package options.
- Check estimated trip costs and budget calculations.
- Verify saving, editing and reopening trips.
- Test browser-local data persistence.
- Assess itinerary navigation and checklist functionality.
- Check mobile responsiveness and keyboard navigation.
- Perform basic browser compatibility testing.
- Document confirmed issues using reproducible bug reports.

## Testing Scope

The final suite includes:

- Navigation and homepage
- Destination discovery
- City/country search
- Region filtering
- Sample trip functionality
- Trip configuration
- Package selection and customization
- Budget calculation and limits
- Saved trips and local storage
- Daily itinerary and checklist
- Print/PDF preview
- Mobile usability
- Keyboard navigation
- Microsoft Edge compatibility

The final 37-case suite does not include currency conversion or custom activity creation/conflict testing.

## Testing Types

- Smoke Testing
- Functional Testing
- Negative Testing
- Boundary Value Testing
- Calculation Testing
- Integration Testing
- Persistence Testing
- Usability Testing
- Basic Accessibility Checks
- Compatibility Testing

## Test Environment

| Item | Details |
|---|---|
| Operating System | Windows 11 |
| Primary Browser | Google Chrome |
| Secondary Browser | Microsoft Edge |
| Testing Method | Manual Testing |
| Test Management | Microsoft Excel |
| Documentation | Markdown |
| Tools | VS Code, Git, GitHub |

Exact browser versions were not recorded.

## Test Execution Summary

| Test Status | Count |
|---|---:|
| Total Test Cases | 37 |
| Passed | 37 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 0 |
| Confirmed Bugs | 0 |

**Recorded Pass Rate: 100% (37/37)**

These results reflect the current Excel workbook. Screenshot verification and execution-date confirmation are pending.

## Test Coverage

| Module | Number of Test Cases |
|---|---:|
| Navigation | 3 |
| Destination Discovery | 7 |
| Sample Trip | 2 |
| Trip Setup | 5 |
| Packages & Budget | 7 |
| Saved Trips | 7 |
| Itinerary | 2 |
| Output & Usability | 3 |
| Browser Compatibility | 1 |
| **Total** | **37** |

## Repository Structure

```text
WanderAtlas-Trip-Planner-QA/
├── README.md
├── 01-Test-Plan.md
├── 02-Test-Cases.xlsx
├── 03-Bug-Reports.md
├── 04-Test-Summary.md
└── Screenshots/
    ├── WA-TC-001-Dashboard.png
    ├── WA-TC-002-Trip-Planner.png
    └── ...
```

Screenshot filenames shown above illustrate the intended naming convention. The actual evidence files must be checked before publication.

## Documentation

| Document | Description |
|---|---|
| [01-Test-Plan.md](01-Test-Plan.md) | Testing objectives, scope, environment and methodology |
| [02-Test-Cases.xlsx](02-Test-Cases.xlsx) | Detailed test cases, steps, expected results, actual results and execution statuses |
| [03-Bug-Reports.md](03-Bug-Reports.md) | Confirmed defect register and bug reporting template |
| [04-Test-Summary.md](04-Test-Summary.md) | Testing results, coverage, observations and limitations |
| [Screenshots/](Screenshots/) | Supporting screenshot evidence |

## Testing Workflow

1. Review the application features and requirements.
2. Prepare test scenarios and expected results.
3. Execute each test case in the application.
4. Compare actual results with expected results.
5. Record test status and execution date.
6. Capture screenshots for relevant tests.
7. Reproduce and document confirmed defects.
8. Summarize execution results and limitations.
9. Review documentation and evidence before publication.

## Key Scenarios Covered

### Destination Discovery

Tested destination browsing, search, region filters and no-result scenarios.

### Trip Planning

Recorded test results for trip dates, duration, traveler counts and available package options.

### Budget Calculation

Recorded results for cost estimates, package customization and budget comparisons.

### Saved Trip Management

Recorded results for saving, reopening, editing and maintaining multiple trips for the same destination.

### Persistence

Recorded results for browser refresh, saved-trip persistence and private-browser storage isolation.

### Usability

Recorded results for mobile layout, keyboard navigation and print/PDF preview.

## Bug Reporting

Confirmed defects are documented in `03-Bug-Reports.md`.

Each bug report should include:

- Bug ID
- Related Test Case
- Bug Title
- Severity and Priority
- Preconditions
- Steps to Reproduce
- Expected Result
- Actual Result
- Evidence
- Defect Status

**Current confirmed bugs: 0**

No bug IDs have been assigned because no confirmed application defects have been recorded.

## Skills Demonstrated

- Manual software test planning
- Functional test case design
- Test execution documentation
- Negative and boundary testing
- Cost calculation verification
- Browser-local storage testing
- Test evidence management
- Defect reporting
- Test summary reporting
- Git and GitHub documentation

## Known Limitations

- The recorded Pass results have not been independently verified against the complete screenshot collection.
- Execution dates require confirmation against the actual testing sessions.
- Exact browser versions were not recorded.
- Real travel bookings, payments and third-party travel prices were not tested.
- Performance, security penetration testing and cross-device synchronization were outside scope.

## Conclusion

This portfolio demonstrates my approach to planning, documenting and reviewing manual software tests for a web application.

The current workbook records 37 passing test cases and no confirmed defects. Final verification of supporting evidence and execution dates remains pending.

---

**Created by:** Ei Thazin Khine  
**Project:** WanderAtlas Manual Software Testing Portfolio