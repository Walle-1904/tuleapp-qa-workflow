# Traceability Matrix

**Project:** DevSecOps QA Workflow  
**Author:** Wilson Isaias Cu Caal  
**Date:** 2026-06-11  

---

## Requirements → Test Cases → Cypress Tests

| Req ID | Requirement | Test Case ID | Test Case Title | Cypress Spec | Status |
|--------|-------------|--------------|-----------------|--------------|--------|
| REQ-01 | Form loads correctly | TC-001 | Verify form renders | formulario.cy.js | ✅ Pass |
| REQ-02 | NIT field accepts input | TC-002 | Fill NIT field | formulario.cy.js | ✅ Pass |
| REQ-03 | Personal data fields work | TC-003 | Fill personal data | formulario.cy.js | ✅ Pass |
| REQ-04 | API returns 200 on GET posts | TC-004 | GET posts list | api/jsonplaceholder.cy.js | ✅ Pass |
| REQ-05 | API returns post by ID | TC-005 | GET post by ID | api/jsonplaceholder.cy.js | ✅ Pass |
| REQ-06 | API creates new post | TC-006 | POST new post | api/jsonplaceholder.cy.js | ✅ Pass |
| REQ-07 | API deletes post | TC-007 | DELETE post | api/jsonplaceholder.cy.js | ✅ Pass |
| REQ-08 | No CRITICAL vulnerabilities | TC-008 | Security gate check | jenkins-devsecops-pipeline | ✅ Pass |

---

## Summary

| Total Requirements | Test Cases | Passing | Failing | Coverage |
|-------------------|------------|---------|---------|----------|
| 8 | 8 | 8 | 0 | 100% |
