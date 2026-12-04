# WanderAtlas — Software Test Summary Report

**Project:** WanderAtlas – Trip Planner  
**Application:** https://wanderatlas-trip-planner.vercel.app/  
**Tester:** Ei Thazin Khine  
**Testing Method:** Manual Testing  
**Report Date:** 4 December 2026  
**Status:** Execution results recorded; evidence verification pending

## 1. Testing Overview

Manual testing was documented for the WanderAtlas travel planning application.

The final test suite contains **37 test cases** covering navigation, destination discovery, trip configuration, budget calculations, saved trips, itinerary functionality, usability and basic browser compatibility.

According to the latest Excel workbook, all 37 cases are recorded as Pass.

Execution dates are recorded as 12–16 November 2026. These dates require confirmation against the actual testing sessions, especially where screenshots were captured later.

## 2. Test Execution Summary

| Test Status | Number |
|---|---:|
| Total Test Cases | 37 |
| Pass | 37 |
| Fail | 0 |
| Blocked | 0 |
| Not Run | 0 |
| Confirmed Defects | 0 |

**Recorded Pass Rate: 100%**

Calculation:

37 passed cases / 37 total cases × 100 = 100%

This percentage reflects the recorded workbook statuses. It does not represent independent verification of every test.

## 3. Test Coverage

| Testing Area | Test Cases |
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

## 4. Recorded Testing Results

### 4.1 Navigation and Destination Discovery

The workbook records successful results for:

- Loading the application homepage
- Opening the Trip Planner
- Opening the external feedback page
- Displaying the destination catalog
- Searching destinations by city and country
- Filtering destinations by region
- Displaying a no-results state for unmatched searches
- Opening destination details

### 4.2 Trip Setup

The workbook records passing results for:

- Opening destination-specific planning options
- Selecting travel dates and duration
- Changing traveler counts
- Checking available duration limits
- Checking available traveler limits

### 4.3 Packages and Budget

The workbook records passing results for:

- Comparing Essential, Explorer and Comfort packages
- Selecting meal options
- Changing accommodation
- Selecting attractions
- Reviewing the estimated trip cost
- Testing a budget greater than or equal to the estimated cost
- Testing an estimated cost greater than the available budget

### 4.4 Saved Trips

The workbook records passing results for:

- Creating and saving a trip
- Reopening a previously saved trip
- Saving two trips for the same destination
- Editing trip details
- Updating a saved trip
- Refreshing the browser and checking persistence
- Opening a fresh private browser session to check storage isolation

The screenshots previously reviewed include two separate Singapore trips and an empty My Trips state. These support the relevant visible states but do not, by themselves, verify every persistence step.

### 4.5 Itinerary and Checklist

The workbook records passing results for:

- Viewing a multi-day itinerary
- Moving between itinerary days
- Selecting checklist items
- Checking whether checklist changes persist

### 4.6 Usability and Compatibility

The workbook records passing results for:

- Print/PDF preview
- Mobile viewport layout
- Basic keyboard navigation
- The main workflow in Microsoft Edge

## 5. Defect Summary

| Defect Category | Number |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |
| **Total Confirmed** | **0** |

No confirmed bugs are recorded in `03-Bug-Reports.md`.

The absence of confirmed defects does not establish that the application contains no bugs.

## 6. Limitations

The following limitations should be considered when reviewing the results:

1. **Evidence verification:** The complete screenshot collection has not yet been reconciled with every test case.
2. **Execution dates:** The November dates need confirmation against the actual testing sessions.
3. **Test-step consistency:** A small number of test steps require alignment with the application's actual dropdowns, saved-trip update behavior and itinerary navigation controls.
4. **Browser details:** Exact browser versions were not recorded.
5. **Testing scope:** Currency conversion and custom activity creation/conflict testing were not part of the final 37-case suite.
6. **Real-world transactions:** Actual travel bookings, payments and supplier prices were not tested.
7. **Performance and security:** Load testing and security penetration testing were outside the project scope.

## 7. Remaining Verification

Before final portfolio publication:

- Confirm all execution dates.
- Check screenshot filenames against the actual image files.
- Verify that every Pass status reflects completed testing.
- Correct any test steps that do not match the application controls.
- Ensure the Excel workbook and documentation contain consistent statistics.
- Record any newly discovered defects.

## 8. Conclusion

The WanderAtlas manual QA portfolio contains **37 test cases, all recorded as Pass, with no confirmed defects documented**.

The recorded results cover important trip-planning workflows, including destination discovery, package configuration, cost estimates, saved-trip management and basic usability.

Final verification of test evidence and dates remains pending. The recorded results should not be interpreted as a guarantee of production readiness.

---

**Prepared by:** Ei Thazin Khine  
**Project:** WanderAtlas Manual Software Testing Portfolio