# POC-INFO — Pet Insurance Campus Recruit POCs

Documentation, database schema definitions, and API endpoint references for the **Campus Recruit POC | Pet Insurance** suite. This repository serves as a central specification and reference package containing assignment briefs, SQLite table schemas, and Swagger/OpenAPI endpoint captures for four Pet Insurance proof-of-concept (POC) applications.

> **Note:** This repository contains specification documents (`.docx`) and schema/API reference files (`.txt`) rather than application source code.

---

## Repository Structure

```text
POC-INFO/
├── POC_1_Pet_Insurance_Quote_Management.docx      # POC 1 assignment specification
├── POC_2_Pet_Policy_Administration.docx           # POC 2 assignment specification
├── POC_3_Pet_Claims_Processing.docx               # POC 3 assignment specification
├── POC_4_Customer_and_Pet_Account_Portal.docx     # POC 4 assignment specification
├── POC 2  TABLE Schemas.txt                       # SQLite DDL schemas for POC 2
├── POC3_TABLE_SCHEMAS.txt                         # SQLite DDL schemas for POC 3
├── API ENDPOINTS POC-3.txt                        # PetClaims.Api (OAS 3.1) endpoint reference
├── SchemaPOC-4 1.txt                              # SQLite DDL schemas for POC 4
└── API ENDPOINTS ON POC 4.txt                     # CustomerPetPortal.API (OAS 3.0) endpoint reference
```

---

## Target Technical Stack & Architecture

All four POCs follow a common full-stack architecture and engineering baseline defined in the `.docx` specifications:

- **Frontend:** Angular UI with Reactive Forms and client-side validation
- **Backend:** ASP.NET Core Web API (REST/JSON) with dependency injection, async API methods, structured logging, global exception handling, and DTO separation from EF Core entities
- **Data Access & Querying:** Repository pattern, Entity Framework Core (EF Core), and LINQ
- **Database:** SQLite working relational database (plus SQLite in-memory for EF Core query tests)
- **Data Exchange:** Excel workbook import and export as the business data source
- **API Documentation:** Swagger / OpenAPI (OAS 3.0 / 3.1)
- **Testing:** NUnit with Moq and FluentAssertions
- **Source Control:** Git (feature branches, meaningful commits, pull requests, and README setup instructions)

```text
Angular UI
   │  REST/JSON
   ▼
ASP.NET Core Web API
   │
   ▼
Application / Business Service
   │
   ▼
Repository + EF Core + LINQ
   │
   ▼
SQLite Working Database  ◄──►  Excel Import & Export
```

---

## POC Specifications & Reference Artifacts

### POC 1 — Pet Insurance Quote Management
- **Specification:** `POC_1_Pet_Insurance_Quote_Management.docx`
- **Objective:** Capture customer, pet, and coverage information; calculate a simplified premium; and manage the quote lifecycle from draft through conversion or expiration.
- **UI Screens:** Quote Dashboard, Create or Edit Quote, Quote Details and Calculation, Quote Search and Reports.
- **Data Model / Workbook Entities:** `Customers`, `Pets`, `Quotes`, `QuoteCoverages`.
- **Key Business Rules:**
  - Customer email and pet name are mandatory; pet age must be greater than zero and within configured eligibility limits.
  - Quotes expire 30 days after creation; expired or cancelled quotes cannot be modified or converted, and a quote cannot be converted more than once.
  - Final premium = base premium + age adjustment + wellness amount − eligible discounts.
  - Duplicate active quotes for the same customer, pet, and coverage trigger a validation warning; pre-existing conditions are captured without automatic rejection.
- **Specified API Endpoints:** `POST /api/quotes`, `GET /api/quotes`, `GET /api/quotes/{id}`, `PUT /api/quotes/{id}`, `POST /api/quotes/{id}/recalculate`, `POST /api/quotes/{id}/convert`, `DELETE /api/quotes/{id}`, `GET /api/quotes/dashboard`, `POST /api/excel/quotes/import`, `GET /api/excel/quotes/export`.
- **LINQ & Testing Focus:** `Where`, `OrderByDescending`, `GroupBy`, `Average`, `Any`, `Select`, `Skip`/`Take`; minimum 8 NUnit tests covering quote service, conversion, premium calculation, controller status codes, and SQLite in-memory queries.

---

### POC 2 — Pet Policy Administration
- **Specification:** `POC_2_Pet_Policy_Administration.docx`
- **SQLite Schemas:** `POC 2  TABLE Schemas.txt`
- **Objective:** Create policies from approved quotes and support viewing, renewal, cancellation, coverage display, transaction history, and status reporting.
- **UI Screens:** Policy Dashboard, Create Policy, Policy Details (tabs for summary, pet info, coverage, transactions, renewal history), Renewal and Cancellation.
- **SQLite Tables (`POC 2  TABLE Schemas.txt`):**
  - `Policies` (`PolicyId`, `Age`, `Breed`, `CustomerEmail`, `CustomerId`, `CustomerName`, `CustomerPhone`, `EndDate`, `PaymentFrequency`, `PetId`, `PetName`, `PetType`, `PolicyNumber`, `Premium`, `QuoteId`, `StartDate`, `Status`)
  - `PolicyCoverages` (`PolicyCoverageId`, `PolicyId`, `CoverageType`, `AnnualLimit`, `Deductible`, `ReimbursementPct`)
  - `PolicyRenewals` (`RenewalId`, `PolicyId`, `PreviousEndDate`, `NewStartDate`, `NewEndDate`, `PreviousPremium`, `NewPremium`, `RenewalDate`)
  - `PolicyTransactions` (`TransactionId`, `PolicyId`, `TransactionType`, `EffectiveDate`, `Notes`)
  - `Quotes` (`QuoteId`, `CustomerId`, `CustomerName`, `CustomerEmail`, `CustomerPhone`, `PetId`, `PetName`, `PetType`, `Breed`, `Age`, `AnnualPremium`, `PaymentFrequency`, `Status`, `CoverageType`, `AnnualLimit`, `Deductible`, `ReimbursementPct`)
- **Key Business Rules:**
  - Only approved and active quotes can create a policy; policy numbers must be unique; default term is 1 year (`EndDate > StartDate`).
  - Cancellation date cannot precede the start date; cancelled or expired policies cannot be renewed; renewals are allowed only within 30 days of expiration and append separate renewal and transaction records.
  - Derived statuses: `Pending`, `Active`, `Expiring Soon`, `Expired`, `Cancelled`.
- **Specified API Endpoints:** `POST /api/policies`, `GET /api/policies`, `GET /api/policies/{policyNumber}`, `PUT /api/policies/{policyNumber}`, `POST /api/policies/{policyNumber}/renew`, `POST /api/policies/{policyNumber}/cancel`, `GET /api/policies/expiring`, `GET /api/policies/dashboard`, `POST /api/excel/policies/import`, `GET /api/excel/policies/export`.
- **LINQ & Testing Focus:** `Where`, `SingleOrDefault`, `Any`, `Sum`, `GroupBy`, `Include`/`ThenInclude`, `SelectMany`; minimum 10 NUnit tests.

---

### POC 3 — Pet Claims Processing
- **Specification:** `POC_3_Pet_Claims_Processing.docx`
- **SQLite Schemas:** `POC3_TABLE_SCHEMAS.txt`
- **API Reference:** `API ENDPOINTS POC-3.txt` (`PetClaims.Api | v1`, OAS 3.1, `/openapi/v1.json`, local server `http://localhost:5287/`)
- **Objective:** Register pet insurance claims, validate policy eligibility, compute simplified reimbursable amounts, and support claim review, approval, partial approval, rejection, and reporting.
- **UI Screens:** Claims Dashboard, Submit Claim, Claim Review, Claim History and Reports.
- **SQLite Tables (`POC3_TABLE_SCHEMAS.txt`):**
  - `Policies` (`PolicyId`, `PolicyNumber`, `PetName`, `StartDate`, `EndDate`, `Coverage`, `AnnualLimit`, `Deductible`, `ReimbursementPercentage`, `Status`, `Breed`, `PetType`)
  - `Claims` (`ClaimId`, `ClaimNumber`, `PolicyId`, `TreatmentDate`, `Clinic`, `Diagnosis`, `TreatmentDescription`, `ClaimedAmount`, `ApprovedAmount`, `InvoiceNumber`, `Status`, `CreatedDate`)
  - `ClaimItems` (`ClaimItemId`, `ClaimId`, `Description`, `Amount`, `Eligible`)
  - `ClaimDecisions` (`DecisionId`, `ClaimId`, `Decision`, `DecisionDate`, `Reason`, `ApprovedAmount`)
  - `ClaimDocuments` (`DocumentId`, `ClaimId`, `FileName`, `DocumentType`, `UploadedDate`)
- **Key Business Rules:**
  - Claim must belong to an active policy, treatment date must fall within the policy period, claimed amount must be > 0, and duplicate invoice numbers on the same policy are disallowed.
  - Eligible amount = claimed amount − deductible; approved amount = eligible amount × reimbursement percentage, capped by claimed amount and remaining annual limit.
  - Rejected claims require a reason; finalized claims cannot be reprocessed; workflow moves from `Submitted` → `Under Review` → `Approved` / `Partially Approved` / `Rejected` / `More Information Required`.
- **Observed API Endpoints (`API ENDPOINTS POC-3.txt`):**
  - **Claims:** `POST /api/Claims`, `GET /api/Claims` (filters: `Status`, `FromDate`, `ToDate`, `MinAmount`, `MaxAmount`, `PolicyNumber`, `Clinic`), `GET /api/Claims/{claimNumber}`, `PUT /api/Claims/{claimNumber}`, `POST /api/Claims/{claimNumber}/review`, `POST /api/Claims/{claimNumber}/approve`, `POST /api/Claims/{claimNumber}/reject`, `POST /api/Claims/{claimNumber}/more-information`, `GET /api/Claims/dashboard`, `GET /api/Claims/reports/monthly`
  - **Excel:** `POST /api/excel/claims/import`, `GET /api/excel/claims/export`
  - **Policies:** `GET /api/Policies`, `GET /api/Policies/{policyNumber}`
- **LINQ & Testing Focus:** `Sum`, `GroupBy`, `OrderByDescending`/`Take`, `Any`, `Where`, `Join`, `Count`; minimum 10 NUnit tests.

---

### POC 4 — Customer and Pet Account Portal
- **Specification:** `POC_4_Customer_and_Pet_Account_Portal.docx`
- **SQLite Schemas:** `SchemaPOC-4 1.txt`
- **API Reference:** `API ENDPOINTS ON POC 4.txt` (`CustomerPetPortal.API v1`, OAS 3.0, `http://localhost:5278/swagger/v1/swagger.json`)
- **Objective:** Maintain customer profile and pet information while providing customer-scoped, read-only views of policies, claims, coverage, and account dashboard metrics.
- **UI Screens (minimum 5 screens):** Customer Registration, Customer Dashboard, Pet Management, Read-only Policies & Claims, and Customer Profile.
- **SQLite Tables (`SchemaPOC-4 1.txt`):**
  - `Customers` (`CustomerId`, `FirstName`, `LastName`, `Email`, `Phone`, `CommunicationPreference`, `IsActive`)
  - `Addresses` (`AddressId`, `CustomerId`, `Line1`, `City`, `State`, `ZipCode`)
  - `Pets` (`PetId`, `CustomerId`, `PetName`, `Species`, `Breed`, `DateOfBirth`, `IsActive`)
  - `CustomerPolicies` (`PolicyId`, `PolicyNumber`, `CustomerId`, `PetId`, `EffectiveDate`, `ExpiryDate`, `Premium`, `Status`)
  - `CustomerClaims` (`ClaimId`, `ClaimNumber`, `CustomerId`, `PetId`, `TreatmentDate`, `ClaimedAmount`, `ApprovedAmount`, `Status`)
- **Key Business Rules:**
  - Customer email must be unique and valid; plain-text passwords must never be stored or logged.
  - Every pet belongs to an existing active customer; pet date of birth cannot be in the future; duplicate active pets for the same customer are disallowed.
  - Pets or customers with active policies cannot be deleted (pets can be deactivated); policy and claim data remain read-only, and dashboard data is strictly scoped to the requested customer.
- **Observed API Endpoints (`API ENDPOINTS ON POC 4.txt`):**
  - **Customers:** `POST /api/customers`, `GET /api/customers`, `POST /api/customers/login`, `GET /api/customers/{id}`, `PUT /api/customers/{id}`, `DELETE /api/customers/{id}`
  - **Dashboard:** `GET /api/customers/{customerId}/dashboard`
  - **Pets:** `POST /api/customers/{customerId}/pets`, `GET /api/customers/{customerId}/pets`, `PUT /api/customers/{customerId}/pets/{petId}`, `DELETE /api/customers/{customerId}/pets/{petId}`
  - **Policies:** `GET /api/customers/{customerId}/policies`, `POST /api/customers/{customerId}/policies`, `PUT /api/customers/{customerId}/policies/{policyId}/activate`, `PUT /api/customers/{customerId}/policies/{policyId}/deactivate`, `DELETE /api/customers/{customerId}/policies/{policyId}`
  - **Claims:** `GET /api/customers/{customerId}/claims`, `POST /api/customers/{customerId}/claims`
  - **Excel:** `POST /api/excel/customers/import`, `GET /api/excel/customers/export`
- **LINQ & Testing Focus:** `Join`, `GroupJoin`, `Any`, `All`, `Select`, `Count`, `Include`/`ThenInclude`; minimum 10 NUnit tests including customer data isolation verification.

---

## Using These Artifacts

1. **Review the assignment spec** (`POC_1_*.docx` through `POC_4_*.docx`) for business logic, UI screens, LINQ requirements, and NUnit test criteria for your assigned POC.
2. **Initialize or verify the SQLite schema** using the `CREATE TABLE` DDL statements in `POC 2  TABLE Schemas.txt`, `POC3_TABLE_SCHEMAS.txt`, or `SchemaPOC-4 1.txt` when aligning EF Core entities and migrations.
3. **Cross-check API contracts** against `API ENDPOINTS POC-3.txt` (default local port `5287`) and `API ENDPOINTS ON POC 4.txt` (default local port `5278`) for request/response payloads and Swagger alignment.
