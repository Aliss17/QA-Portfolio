
# BUG-004: Price sorting displays an incorrect order for visual_user

## 1. Bug Information
- **Bug ID:** BUG-004
- **Title:** Price sorting does not display the correct order for visual_user.
- **Module:** Product Inventory / Sorting
- **Application URL:** https://www.saucedemo.com/
- **Build/Version:** Not specified (Public demo website)
- **Test Account:** visual_user
- **Browser:** Google Chrome
- **Operating System:** Windows (enter actual version)
- **Severity:** Medium (proposed)
- **Priority:** Medium (proposed)
- **Status:** Open
- **Reproducibility:** Verify through repeated attempts.

## 2. Preconditions
- User is logged in with visual_user.

## 3. Steps to Reproduce
1. Open https://www.saucedemo.com/.
2. Log in using visual_user credentials.
3. Open the product sorting dropdown.
4. Select Price (low to high).
5. Observe the product prices.
6. Select Price (high to low).
7. Observe the product prices again.

## 4. Expected Result
- Low to High: Products should be arranged from the lowest to highest price.
- High to Low: Products should be arranged from the highest to lowest price.

## 5. Actual Result
Both price sorting options display an incorrect product order.

## 6. Evidence
- Attach screenshots for both sorting options.
- Screenshot paths:
  - evidence/BUG-004-price-low-to-high.png
  - evidence/BUG-004-price-high-to-low.png

