# Part 7 – Test Strategy and Improvements

## 1. Testing Approach and Test Pyramid

The booking platform contains a public website, an admin area, an API and a database. Testing should be distributed across multiple layers to identify defects early and ensure consistency between the user interface, API responses and stored data.

### Proposed Testing Pyramid

**Unit Testing – 50%**
- Validate individual functions such as date calculations, price calculations and booking validations.
- Test required fields and invalid input handling.
- Verify business rules independently.

**API Testing – 30%**
- Validate booking creation, retrieval, updating and deletion.
- Verify authentication and authorization.
- Test invalid inputs, missing fields and incorrect data formats.
- Compare API responses against expected behaviour.

**UI End-to-End Testing – 15%**
- Verify room browsing and booking workflows.
- Test contact forms and booking confirmation.
- Validate admin room and booking management.
- Check whether admin changes appear correctly on the public website.

**Manual Exploratory Testing – 5%**
- Explore unexpected user behaviour.
- Investigate unusual application states.
- Check usability, accessibility and error recovery.
- Identify defects that scripted tests may miss.

This approach prioritises fast, repeatable lower-level tests while retaining end-to-end and exploratory coverage for important user journeys.

## 2. Smoke Test Suite

Smoke testing will be performed after every deployment or major environment reset.

The initial smoke suite will include:

1. Verify that the public website loads successfully.
2. Verify that available rooms are displayed.
3. Check room details and pricing.
4. Verify that the booking form accepts valid input.
5. Verify that a booking can be submitted.
6. Verify that the admin login works.
7. Verify that the admin can view bookings.
8. Verify that room and booking information is displayed correctly.

## 3. Regression Test Suite

Regression testing will be performed whenever an existing feature is modified.

The regression suite will cover:

- Room availability and booking date validation.
- Booking creation and retrieval.
- Booking updates and cancellations.
- Admin room management.
- Admin booking management.
- Contact and message functionality.
- Authentication and access control.
- UI and API data consistency.
- Responsive layouts and browser compatibility.

High-priority booking and payment-related scenarios should be included in every regression cycle.

## 4. Release Checklist

Before releasing a new version, the QA team should verify:

- All critical and high-priority test cases have been executed.
- No unresolved critical defects remain.
- Smoke tests have passed.
- API endpoints return expected responses.
- Authentication and authorization work correctly.
- Database records maintain data consistency.
- Booking dates and room availability are correct.
- Admin changes are reflected on the public website.
- Important browser and responsive checks are completed.
- Test results and known issues are documented.

## 5. Test Data and Flaky Test Management

The website and API are public shared testing environments and may reset their data without warning.

To handle this:

- Use fictional test data only.
- Create fresh booking records during test execution.
- Store generated booking IDs in variables instead of hardcoding them.
- Generate authentication tokens dynamically.
- Avoid depending on previously created bookings.
- Verify the existence of test data before performing updates or deletions.
- Keep test data separate between different test scenarios.

### Handling Flaky Tests

- Use explicit waits instead of fixed delays.
- Use stable selectors for UI automation.
- Avoid running multiple tests that modify the same booking simultaneously.
- Retry only when a failure is identified as a temporary infrastructure issue.
- Record screenshots, request responses and timestamps for failed tests.
- Separate application defects from environment-related failures.

## 6. Three Quality Metrics

### 1. Test Pass Rate
Measures the percentage of executed test cases that pass.

This helps identify overall testing stability and release readiness.

### 2. Defect Leakage
Measures defects discovered after release compared with defects identified during testing.

This helps evaluate the effectiveness of the QA process.

### 3. Defect Resolution Time
Measures the average time taken to resolve reported defects.

This helps track development responsiveness and the efficiency of defect management.

## 7. Five Prioritised Improvements

| Priority | Problem | Proposed Improvement | Effort | Value |
|---|---|---|---|---|
| 1 | Invalid booking dates may be accepted | Add strict server-side date validation | Medium | High |
| 2 | Missing required fields may produce server errors | Add consistent API input validation and error responses | Low | High |
| 3 | Risk of simultaneous bookings | Implement temporary inventory locking and availability checks | High | High |
| 4 | Manual regression takes time | Automate critical booking and admin workflows using Playwright | Medium | High |
| 5 | Website and API inconsistencies may go unnoticed | Introduce automated API contract and UI/API integration checks | Medium | High |

## Conclusion

A combination of unit, API, UI end-to-end and exploratory testing will provide better coverage of the booking platform.

Prioritising input validation, booking availability, data consistency and automation will improve reliability and reduce the risk of defects reaching customers.

The testing process should remain repeatable and evidence-driven, especially because the application and API operate in shared environments where data can reset unexpectedly.
