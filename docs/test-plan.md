# Test Plan — DevSecOps QA Workflow

**Version:** 1.0  
**Author:** Wilson Isaias Cu Caal  
**Date:** 2026-06-11  

---

## Scope

This test plan covers the QA process for the DevSecOps pipeline project, including:
- E2E automated tests (Cypress)
- API tests
- Security scans (Trivy + OWASP ZAP)
- Manual regression testing

## Out of scope
- Performance testing
- Load testing

---

## Test strategy

| Type | Tool | Coverage |
|------|------|----------|
| E2E Automated | Cypress | Login, Forms, Navigation |
| API Automated | Cypress cy.request() | REST endpoints |
| DAST Security | OWASP ZAP | Vulnerability scanning |
| SCA Security | Trivy | Dependency vulnerabilities |
| Manual | TuleApp | Exploratory testing |

---

## Entry criteria
- Code merged to develop branch
- Docker environment running
- Jenkins pipeline configured

## Exit criteria
- All critical and high test cases passing
- No CRITICAL vulnerabilities in security gate
- Test coverage >= 80%

---

## Test environment

| Environment | URL | Purpose |
|-------------|-----|---------|
| Dev | http://localhost:8085 | Development testing |
| Staging | TBD | Pre-production validation |

---

## Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| External site changes | High | Mock data with fixtures |
| Docker unavailable | High | Local Cypress fallback |
| ZAP false positives | Medium | Manual review of reports |
