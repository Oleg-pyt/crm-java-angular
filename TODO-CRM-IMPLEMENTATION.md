# TODO: CRM Implementation Kickoff

Start date: 2026-05-13  
Project: CRM (Angular frontend + Spring Boot backend)

## 1. MVP Goal

Implement a working CRM system for customer management with:
- user authentication;
- customer list (view, search, pagination);
- customer form (create, edit, validation);
- customer deletion;
- basic action audit;
- error handling in UI and API.

MVP acceptance criteria: a user can log in, perform full customer CRUD, and all key scenarios are covered by tests.

---

## 2. Phase 0: Environment Setup

- [ ] Verify local environment:
  - [ ] Node.js + npm version compatible with the Angular project.
  - [ ] JDK (version according to `pom.xml`).
  - [ ] Maven wrapper (`mvnw`) works.
- [ ] Install frontend dependencies:
  - [ ] Run `npm install` in `crm-frontend`.
- [ ] Verify frontend startup:
  - [ ] Run `ng serve`.
  - [ ] Confirm the start page opens.
- [ ] Verify backend startup:
  - [ ] Run `./mvnw spring-boot:run` in `crm-rest` (or `mvnw.cmd` on Windows).
  - [ ] Confirm API starts without errors.
- [ ] Configure CORS between frontend and backend.
- [ ] Document basic startup commands in a dedicated README section.

Phase outcome: both applications start reliably in the local environment.

---

## 3. Phase 1: Current Code Audit and Technical Plan

- [ ] Audit existing Angular modules:
  - [ ] `login`, `logout`, `menu`, `customers`, `customer-form`, `error`, `welcome`.
  - [ ] Check routes in `app-routing.module.ts`.
  - [ ] Review auth/guard services.
- [ ] Audit backend:
  - [ ] Existing customer controller/service/repository.
  - [ ] Entity models and DTOs.
  - [ ] SQL initialization (`data.sql`).
- [ ] Finalize customer API contract:
  - [ ] `GET /customers`
  - [ ] `GET /customers/{id}`
  - [ ] `POST /customers`
  - [ ] `PUT /customers/{id}`
  - [ ] `DELETE /customers/{id}`
- [ ] Confirm customer field schema (minimum):
  - [ ] `id`
  - [ ] `firstName`
  - [ ] `lastName`
  - [ ] `email`
  - [ ] `phone`
  - [ ] `status`
  - [ ] `createdAt`, `updatedAt`
- [ ] Create a technical decision log (ADR-lite):
  - [ ] Validations.
  - [ ] API error format.
  - [ ] Pagination and sorting.

Phase outcome: clear scope and fixed API contract.

---

## 4. Phase 2: Backend (Spring Boot)

### 4.1. Domain and Database
- [ ] Update/create `Customer` entity.
- [ ] Add indexes for search fields (`lastName`, `email`).
- [ ] Define migration strategy (Flyway/Liquibase or controlled SQL scripts).

### 4.2. Data Access Layer
- [ ] Implement repository methods for:
  - [ ] search;
  - [ ] pagination;
  - [ ] status filtering.

### 4.3. Business Logic
- [ ] Implement service layer checks:
  - [ ] email uniqueness;
  - [ ] valid statuses;
  - [ ] protection against invalid updates.

### 4.4. REST API
- [ ] Implement/finalize CRUD endpoints.
- [ ] Add input DTO validation (`@Valid`).
- [ ] Standardize error responses (`400`, `404`, `409`, `500`).
- [ ] Add global exception handler.

### 4.5. Security
- [ ] Verify authentication mechanism (basic/jwt based on current implementation).
- [ ] Protect endpoints for authenticated users.
- [ ] Add minimal roles (for example: `ADMIN`, `USER`) if needed.

### 4.6. Backend Testing
- [ ] Unit tests for service layer.
- [ ] Integration tests for controllers.
- [ ] Validation and error-handling tests.

Phase outcome: stable API for complete customer lifecycle.

---

## 5. Phase 3: Frontend (Angular)

### 5.1. Authentication
- [ ] Review `basic-authentication.service` and `route-guard.service`.
- [ ] Configure session/token persistence.
- [ ] Implement correct logout + redirect.

### 5.2. Customer List (customers)
- [ ] Implement loading customer list from API.
- [ ] Add table with key field columns.
- [ ] Add search (at minimum by full name/email).
- [ ] Add pagination.
- [ ] Add sorting by 2-3 fields.
- [ ] Implement delete button with confirmation.

### 5.3. Customer Form (customer-form)
- [ ] Move form to `ReactiveFormsModule` (if not already done).
- [ ] Add client-side validation:
  - [ ] required fields;
  - [ ] email format;
  - [ ] phone length/format.
- [ ] Separate create/update flows.
- [ ] Show clear backend error messages.

### 5.4. UI/UX Baseline
- [ ] Align navigation (`menu`, `footer`).
- [ ] Add loading states (loading, empty, error).
- [ ] Standardize success/error notifications.
- [ ] Verify responsiveness on mobile screens.

### 5.5. Frontend Testing
- [ ] Unit tests for `customers` and `customer-form` components.
- [ ] Tests for auth/guard services.
- [ ] Minimum e2e scenario: login -> list -> create -> edit -> delete.

Phase outcome: user-friendly UI fully connected to backend API.

---

## 6. Phase 4: Integration and Quality

- [ ] End-to-end verification of CRUD flow.
- [ ] Verify handling of common errors:
  - [ ] invalid data;
  - [ ] duplicate email;
  - [ ] missing record;
  - [ ] unauthorized access.
- [ ] Verify backend logging.
- [ ] Minimum performance check:
  - [ ] customer list with 1k records;
  - [ ] API response latency.
- [ ] Update README:
  - [ ] local startup;
  - [ ] configuration variables;
  - [ ] short module map.

Phase outcome: system is ready for demo and stable operation in dev environment.

---

## 7. Phase 5: Release Preparation

- [ ] Build release checklist.
- [ ] Verify prod configs (`environment.prod.ts`, `application.properties`).
- [ ] Build frontend (`ng build --prod` or equivalent).
- [ ] Build backend (`mvnw clean package`).
- [ ] Run smoke test after build.
- [ ] Prepare short changelog.

Phase outcome: controlled, repeatable release process.

---

## 8. Definition of Done (DoD)

A task is considered done if:
- [ ] Code has passed review.
- [ ] Tests are written/updated and passing.
- [ ] No critical bugs in key scenarios.
- [ ] Technical documentation is updated.
- [ ] Functionality is manually verified on frontend and backend.

---

## 9. Priorities for the First 5 Working Days

### Day 1
- [ ] Start frontend/backend locally.
- [ ] Finalize API contracts.

### Day 2
- [ ] Finalize backend CRUD + validations.

### Day 3
- [ ] Connect customer list in frontend to API.

### Day 4
- [ ] Implement customer create/update form.

### Day 5
- [ ] Complete delete, error handling, basic tests, demo walkthrough.

---

## 10. Risks and Controls

- [ ] Risk: frontend/backend contract mismatch.
  - Control: OpenAPI/aligned DTO document.
- [ ] Risk: UI/API validation mismatch.
  - Control: same validation rules + test cases.
- [ ] Risk: unstable authentication.
  - Control: dedicated smoke test set for login/guard/logout.

---

## 11. Task Template (for Tracker)

Title: `[CRM] <short title>`  
Description:
1. What to implement.
2. Technical details.
3. Acceptance criteria.

Acceptance Criteria:
- [ ] ...
- [ ] ...

Verification:
- [ ] Unit tests
- [ ] Manual test
- [ ] API contract valid

---

## 12. Minimum Start Order Right Now

- [ ] Create branch: `feature/crm-mvp-start`.
- [ ] Complete Phase 0 (environment startup).
- [ ] Complete Phase 1 (contracts + data structure).
- [ ] Split Phase 2 and Phase 3 into separate tracker tasks.
- [ ] Start implementation with backend CRUD, then connect frontend.
