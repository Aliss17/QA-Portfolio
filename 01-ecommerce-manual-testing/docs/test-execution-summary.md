# Test Execution Summary

## 1. Project Information

- **Project:** SauceDemo E-commerce Website
- **Testing Type:** Manual Testing
- **Application URL:** https://www.saucedemo.com/
- **Test Environment:** Windows, Google Chrome
- **Execution Date:** july, 2026
- **Tester:** Alish Upreti

## 2. Test Execution Overview

| Metric | Count |
|---|---:|
| Total Test Cases | 30 |
| Executed | 30 |
| Passed | 26 |
| Failed | 4 |
| Blocked | 0 |
| Not Run | 0 |

**Pass Rate:** 86.67%

## 3. Test Results

- **Passed:** Login validation, logout, product details, cart operations, checkout validation, sorting on the standard user account, and successful order completion.
- **Failed:** Product display and sorting issues observed while testing different demo accounts.

## 4. Defects Identified

| Bug ID | Description | Status |
|---|---|---|
| BUG-001 | Sorting options fail for error_user | Open |
| BUG-002 | Unexpected Backtrace error after error_user login | Open |
| BUG-003 | Incorrect product image on inventory page for visual_user | Open |
| BUG-004 | Incorrect price sorting for visual_user | Open |
| BUG-005 | Sorting options do not respond correctly for problem_user | Open |
| BUG-006 | Same product image displayed for all products for problem_user | Open |
| BUG-008 | Last Name input overwrites First Name for problem_user | Open |
| BUG-009 | Last Name field does not respond for error_user | Open |
| BUG-010 | Product price differs between inventory and product details for visual_user | Open |

## 5. Key Findings

1. The standard_user account completed the main shopping and checkout workflow successfully.
2. Login validation messages were displayed for invalid and missing credentials.
3. Cart operations, including adding and removing products, worked as expected.
4. Sorting worked correctly for standard_user but showed account-specific issues with other demo accounts.
5. Product image and price inconsistencies were observed with visual_user and problem_user.
6. Checkout input-field issues were observed with error_user and problem_user.

## 6. Conclusion

A total of 30 test cases were executed on the SauceDemo e-commerce application. Out of these, 26 passed and 4 failed, resulting in an 86.67% pass rate.

The core shopping and checkout workflow worked successfully with standard_user. However, several account-specific issues were identified during exploratory testing with other demo accounts.

## 7. Limitations

- Testing was performed manually.
- Results were based on the available SauceDemo demo accounts.
- Exact browser and operating system versions were not recorded.
- Defect behavior may vary depending on the demo account used.
