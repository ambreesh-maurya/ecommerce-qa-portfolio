# E-commerce QA Testing Portfolio — Ambreesh Maurya

This repository showcases my practical hands-on work in **Manual Testing, E-commerce QA, Defect Tracking (Jira), and API Testing (Postman)**. All test cases, bug reports, and API assertions are executed on live test environments.

---

## 1. End-to-End E-commerce QA — Swag Labs (`saucedemo.com`)
* **Test Scope:** Login (Positive & Negative), Product Listing & Sorting, Cart Functionality, Checkout Validation, and Performance Testing.
* **Test Environment:** Google Chrome (Desktop) | Linux
* **Deliverables:**
  * **Test Cases Sheet:** `SwagLabs_QA_TestCases.pdf` *(Uploaded in this repository)*
  * **Test Summary Report:** `QA_Test_Summary_Report.pdf` *(Uploaded in this repository)*
  * **Defect Tracking:** Managed in Jira with 2-way traceability (`To Do → In Progress → In Review → Done`).

### Execution Summary
| Metric | Count | Percentage |
| :--- | :---: | :---: |
| **Total Test Cases Executed** | 7 | 100% |
| **Passed** | 4 | 57.1% |
| **Failed** | 3 | 42.9% |
| **Blocked** | 0 | 0% |

### Key Defects Logged in Jira
| Jira ID | Module | Bug Summary | Priority | Status |
| :--- | :--- | :--- | :---: | :---: |
| **KAN-7** | Checkout | Unable to enter Last Name on Checkout Information page (`problem_user`) | High | To Do |
| **KAN-6** | Products | Duplicate placeholder dog image across all products & broken sorting (`problem_user`) | Medium | In Progress |
| **KAN-8** | Performance | Login response delay >5 seconds (`performance_glitch_user`) | Medium | Done |

---

## 2. REST & GraphQL API Testing (Postman)
* **Endpoints Tested:**
  * **REST API:** `https://dummyjson.com/products` (Positive `200 OK` & Negative `404 Not Found` scenarios)
  * **Shopify Storefront GraphQL:** `https://mock.shop/api`
* **Validations Performed:** HTTP status code verification, JSON response body validation, response time checks, and JavaScript post-response test assertions.
* **Postman Collection:** `Ecommerce_API_Practice.postman_collection.json`

---

## Tools & Technical Stack
* **QA & Testing:** Jira, Postman, Chrome DevTools, Google Sheets
* **Testing Types:** Functional, Smoke, Sanity, Regression, Cross-Browser, Responsive, API Testing
* **Web & E-commerce:** Shopify (Liquid), HTML5, CSS3, JavaScript, jQuery, AJAX, MySQL

---

## Contact
* **Email:** er.ambreesh@gmail.com
* **LinkedIn:** [linkedin.com/in/ambreesh-maurya](https://www.linkedin.com/in/ambreesh-maurya)
