# Test Plan: University Student Portal - Course Registration Module

## 1. Introduction
This plan describes how the Course Registration module of the University Student Portal will be tested.

## 2. Objectives
- Check that students can register for open courses.
- Check that full courses cannot be registered.
- Check that students cannot register for more than 6 courses.
- Check that duplicate course registration is prevented.
- Check that students can drop courses before the deadline.

## 3. Scope
**In scope:** Course registration, course availability, course limit, duplicate registration and course dropping.

**Out of scope:** Login, fee payment, examination and result management.

## 4. Requirements to be Tested

| ID | Requirement |
|----|-------------|
| REQ-01 | Student can add an open course with available seats |
| REQ-02 | System does not allow adding a full course |
| REQ-03 | Student cannot register for more than 6 courses |
| REQ-04 | System does not allow duplicate course registration |
| REQ-05 | Student can drop a course before the deadline |

## 5. Test Approach
- Manual testing using test cases written in a spreadsheet.
- Both positive and negative test cases will be written.
- Boundary testing will be performed for the 6-course limit.
- Defects will be recorded in GitHub Issues.

## 6. Test Environment
- Windows laptop.
- Latest Google Chrome browser.
- University Student Portal test site.
- Test student account: S1001.
- Sample course data with available and full seats.

## 7. Roles

| Role | Name | Responsibility |
|------|------|----------------|
| Test Lead | Your Name | Prepares the plan and reviews results |
| Tester | Your Name | Writes and runs test cases |

## 8. Schedule

| Activity | Day |
|----------|-----|
| Write test plan | Day 1 |
| Write test cases and RTM | Day 2 |
| Review test cases | Day 3 |
| Run test cases | Day 4 |
| Report results | Day 5 |

## 9. Entry and Exit Criteria

**Entry:** Requirements approved, test site ready and test accounts created.

**Exit:** All test cases run, no open High priority defects and every requirement has at least one test case.

## 10. Risks

| Risk | What we will do |
|------|-----------------|
| Test site is not available | Ask developers for a backup test server |
| Course data is incorrect | Verify course data before testing |
| Requirements change | Update test cases and RTM |

## 11. Deliverables
Test plan, test cases, RTM and defect list.