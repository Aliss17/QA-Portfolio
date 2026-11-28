
# BUG-005: Product sorting options are not responding for problem_user

## 1. Bug Information
- **Bug ID:** BUG-005
- **Title:** Product sorting options do not respond when selected.
- **Module:** Product Inventory / Sorting
- **Application URL:** https://www.saucedemo.com/
- **Build/Version:** Not specified (Public demo website)
- **Test Account:** problem_user
- **Browser:** Google Chrome
- **Operating System:** Windows 
- **Severity:** Medium (proposed)
- **Priority:** Medium (proposed)
- **Status:** Open
- **Reproducibility:** Verify through repeated attempts.

## 2. Preconditions
- User is logged in with problem_user.
- Product inventory page is displayed.

## 3. Steps to Reproduce
1. Open https://www.saucedemo.com/.
2. Log in using problem_user credentials.
3. Open the product sorting dropdown.
4. Select Name (Z to A).
5. Observe the product order.
6. Repeat with Price (low to high).
7. Repeat with Price (high to low).

## 4. Expected Result
The selected sorting option should work and rearrange products in the correct order.

## 5. Actual Result
The selected sorting options do not respond when clicked.

## 6. Evidence
- Attach screenshots or screen recordings showing the issue.
- Screenshot paths:
  - evidence/BUG-005-problem-user-sorting.png

