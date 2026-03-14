# QA Bug Report Case Study – Incorrect Price Sorting on Product Listing Page

## Project
Crowdtesting Project via uTest

## Website Tested
Adidas E-commerce Website

## Testing Type
Manual Testing – Exploratory Testing

---

## Test Environment

- **Device:** Xiaomi Redmi Note 11S
- **Operating System:** Android 13
- **Browser:** Chrome Mobile
- **Network:** Wi-Fi

---

# Bug Summary

A sorting issue occurs on the **Product Listing Page (PLP)** when sorting jerseys by **Price: Low to High**.

A product priced at **$18 (Tabela Jessy)** appears **between products priced at $19**, which breaks the expected ascending price order.

This leads to an incorrect price sorting behavior that may confuse users trying to find the lowest-priced items.

---

# Steps to Reproduce

1. Open the website: https://www.adidas.com/us
2. Tap the **Navigation menu**
3. Select **Sports**
4. Select **Soccer**
5. Tap **Jerseys**
6. Tap **Filter**
7. Select **Sort: Price – Low to High**
8. Tap **Apply**

---

# Expected Result

The system should arrange all products in **ascending order based on their price values**.

Example of correct order:

$18 → $19 → $20 → $21

The **$18 product should appear before all $19 products** and the list should maintain a consistent increasing price sequence.

---

# Actual Result

The products are displayed in an incorrect price sequence.

The item **Tabela Jessy priced at $18** appears between products priced **$19**, resulting in an inconsistent ascending price order.

Example displayed:

$19  
$19  
$18 ❌  
$19  

This causes the product list to appear improperly sorted and may mislead users who rely on price sorting to quickly identify the lowest-priced items.

---

# Severity
High

### Reason
This issue affects **core e-commerce functionality (price sorting)** and may negatively impact the shopping experience by misleading users.

---

# Testing Method

The issue was discovered during **Exploratory Testing** while validating filtering and sorting functionality on the Product Listing Page.

Exploratory testing helped identify inconsistencies in how the system handles **price sorting logic**.

---

# Evidence

Screenshots and screen recordings were captured during testing to demonstrate the incorrect price ordering.

---

# QA Skills Demonstrated

- Exploratory Testing
- Functional Testing
- Bug Reporting
- Mobile Web Testing
- E-commerce Testing
- Reproduction Steps Documentation
- Test Environment Documentation

---

# Outcome

The bug report was **approved on the uTest platform**, validating the accuracy and impact of the reported issue.

## Screenshots

![Image](https://github.com/user-attachments/assets/f2840e18-be00-4866-a332-40c2d45055aa)

## Video Evidence

https://github.com/user-attachments/assets/78b66d83-f8a5-41f5-844b-c40cec864ea9
