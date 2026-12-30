# PRODUCT_SPEC.md

## Critical ambiguities

- [OPEN QUESTION] Should transaction history mean fulfilled orders, invoices, or settled payments? Which metrics must appear at launch?
- [OPEN QUESTION] What signals establish buying intent beyond an open RFQ? Does automatic listing mean suggesting purchase needs or publishing them, and who approves publication?
- [OPEN QUESTION] What inventory and employee workflows are required first? Which audit standards, evidence scopes, and auditor permissions apply?
- [OPEN QUESTION] Can both parties see every quotation for a listing, or only the seller? How do acceptance, cancellation, and partial fulfillment affect orders?

## Scope

BizzNet serves businesses that buy inputs and sell goods, their authorized staff, and independent auditors. The product scope includes inventory, employee management, working conditions, CO₂ footprint, other audits, third-party trust verification, and marketplace trading. A business can buy and sell from the same account.

[TBD - ASSUMPTION] Start with the existing trade slice: dashboard, product catalog, marketplace matching, RFQs, and negotiations. Preserve existing audit capabilities. Payroll, payment processing, carrier booking, and new external integrations are outside this specification unless separately approved. The earlier feature suggestions are proposals.

## Requirements

| ID | Story and acceptance criteria | Edge cases and failure behavior |
|---|---|---|
| P1 | As a business operator, I can view metrics, ongoing orders, an order queue, and transaction history. Search, date, direction, and status filters apply together. Sorting is deterministic. Display totals by currency. | Distinguish no records, no matches, and request failure. Ongoing excludes delivered, completed, and cancelled orders. Current history uses delivered/completed orders and labels amounts as order values. |
| P2 | As a catalog manager, I can add and edit products, publish, unpublish, discontinue, or remove them. Unpublishing retains the catalog entry. Discontinuing hides the listing. Removing a catalog product preserves linked trade history. | Reject publication of discontinued products and edits outside the organization. Apply visibility and catalog changes together. Retrying publication must reuse the linked listing. |
| P3 | As a buyer, I see similar active listings from multiple eligible sellers for goods my business needs. As a seller, I see businesses with demand relevant to my published products. Show the matching RFQ or product as context. | Current signal is an open, unexpired RFQ. Exclude self-matches and withdrawn listings. Compare product terms, categories, units, currency, MOQ, and known maximum unit budget. Show no matches when evidence is insufficient. Treat a match as an indication of intent. |
| P4 | As a buyer, I can bid on a listing through a negotiation. As its seller, I can review offers it received. A business can post an RFQ for inputs and bid on others' RFQs. | A withdrawn listing cannot start a new negotiation. Existing trade history stays accessible to its parties. A failed bid must remain retryable. [OPEN QUESTION] Confirm cross-buyer offer visibility and concurrent acceptance rules. |
| P5 | As an operator or auditor, I can manage inventory, employees, working-condition records, CO₂ footprint and other audits, and use independent verification to support trust decisions. | [OPEN QUESTION] Specify record types, workflows, measurements, verification lifecycle, access matrix, and acceptance criteria before extending these modules. |
| P6 | As a buyer, I want BizzNet to identify and list items my business needs automatically. | [OPEN QUESTION] Define source data, approval rules, whether to draft or publish, and behavior when a suggested need is stale or duplicated. |

## Stack, architecture, and lifecycle

The repository uses Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4, Lucide, and Framer Motion. The Python 3.10+ FastAPI backend uses SQLModel, async SQLAlchemy, Pydantic, and Uvicorn. PostgreSQL and SQLite drivers are present. The frontend API client sends bearer tokens. Existing auth uses Supabase configuration. ReportLab supports agreement PDFs. [OPEN QUESTION] Confirm production hosting, database, file storage, and whether configured Ollama services are used in production. Matching currently uses rules in the marketplace service.

Data flows from screens through the API client to authenticated FastAPI routers, services, and the database. Product publication updates the linked listing in the same transaction. Current matching evaluates active listings against open RFQs during the request. The dashboard reads organization-scoped orders and existing overview metrics. [OPEN QUESTION] Confirm any required jobs, webhook providers, event contracts, retry policies, and scheduling. No new job or webhook is specified here.

- Catalog status includes Active, Under Production, On Hold, and Discontinued. Listing status moves from unlisted to active, then withdrawn, and can return to active after republication. Discontinued products must be reactivated before publication.
- RFQ status vocabulary includes open, evaluating, awarded, closed, and cancelled. Negotiations have bids, trace review, acceptance, and terms locking. [OPEN QUESTION] Confirm allowed transitions and exact handoff to order creation.
- Order models describe confirmed → in_production → ready_to_ship → in_transit → delivered → completed. Existing UI also recognizes legacy statuses. [OPEN QUESTION] Confirm cancellation and transition authority.

## Database baseline

Use the SQLModel definitions and applied SQL migrations as authorities for exact lengths, nullability, indexes, and constraints. UUID IDs are primary keys unless noted. Statuses are stored as strings. Fields below cover the affected paths.

| Tables | Fields and keys |
|---|---|
| organizations | id UUID, name and role strings. Referenced by organization, buyer, and seller ownership keys. |
| products | id, organization_id FK, listing_id nullable FK, name, description, category, unit, stock_location, status strings, unit_price float, moq and stock integers, is_listed_on_marketplace boolean, created_at and updated_at datetimes. |
| listings | id, organization_id FK, facility_id nullable FK, title, description, category, currency, unit, status strings, price and moq floats, created_at datetime. |
| rfqs / rfq_bids | RFQ has buyer_id FK, title, description, category, unit, currency, status, provenance_requirement, quantity_required, budget_min/max, expiry and delivery timestamps, location and extra requirements JSON. Bid has rfq_id and supplier_id FKs, quantity, unit, per-unit and total price, currency, lead time, delivery terms, provenance, proposal, validity, status, and timestamps. |
| negotiations / negotiation bids | Negotiation links buyer, seller, and listing. Bid links negotiation and sender and records price, MOQ, provenance requirement, and terms. Use the existing status and document models. |
| orders / order_status_history / order_documents | Order has buyer/seller FKs, nullable negotiation and RFQ-bid FKs, unique order_number, title/description, total_amount and quantity floats, currency/unit/status, deadline and lifecycle datetimes, delivery and provenance JSON, and payment_terms. History and documents reference order_id. |
| Inventory, employees, audit extensions | [OPEN QUESTION] Confirm approved fields, retention, access, and relationship to the existing facilities, auditor, and provenance models. |

Existing migrations live in backend/migrations. No additional migration is implied by P1–P4. [OPEN QUESTION] Verify deployed schema parity and query plans before adding indexes or constraints. Use a versioned migration with existing-data checks for any approved schema change.

## Existing API contracts

All paths are relative to the configured API base. These are existing routes. Use router and response models for complete validation and wire shapes.

| Routes | Request and response |
|---|---|
| GET /dashboard/overview, GET /orders | Overview metrics and OrderRead array, respectively. Orders accepts status, as_buyer, and as_seller query parameters. |
| GET/POST /products, PATCH/DELETE /products/{product_id} | GET returns organization products with listing status. Write fields include name, category, description, unit_price, unit, moq, stock, stock_location, status, and is_listed_on_marketplace. Create and update return ProductRead. |
| POST /products/{product_id}/sync-listing and /withdraw-listing | Publish or withdraw. Sync accepts optional facility_id query param and returns message, listing_id, and action. Withdraw returns a message. |
| GET /marketplace/listings and /listings/{listing_id} | Return enriched active listing records. List accepts category, search, min_price, max_price, and provenance_filter. |
| GET /marketplace/recommendations | Returns recommendations containing enriched listing fields and request_title, and buyer_matches containing rfq_id, request_title, buyer, product, quantity, unit, and provenance_requirement. |
| GET/POST /rfq/rfqs and GET/POST /rfq/rfqs/{rfq_id}/bids | RFQ reads/create and bid reads/submit. Creation supplies title, category, quantity_required, unit, and optional budget, deadline, or evidence criteria. A bid supplies price_per_unit and quantity_offered plus applicable commercial terms. |
| POST /negotiation/initiate and /negotiation/{negotiation_id}/bid | Initiate with listing_id. Send a structured bid with price and applicable MOQ, provenance requirement, and terms. The existing enriched negotiation read supplies the workspace. |

Use bearer auth. Handle per-route access, missing or unavailable records, validation, and server/network errors. Keep entered data on retryable failures. [OPEN QUESTION] Contracts for P5/P6 beyond existing routes, third-party payloads, pagination, quotas, rate limits, and error normalization.

## Security and required verification

Scope reads and writes on the server to the organization, trading party, or assigned auditor as appropriate. Keep employee and audit evidence access restricted pending an approved permission matrix. Avoid exposing credentials, private records, or another seller's offer data through recommendation payloads. Verify existing RFQ and negotiation authorization before release.

Configuration names include NEXT_PUBLIC_API_URL, DATABASE_URL, DB_AUTO_CREATE, SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_JWT_SECRET, OLLAMA_CLOUD_URL, OLLAMA_CLOUD_API_KEY, and OLLAMA_MODEL. Keep server credentials out of public frontend configuration. [OPEN QUESTION] Confirm production origins, rate limits, evidence retention, and audit permissions.

Required checks cover cross-organization access, publish/withdraw/discontinue/retry, multiple suppliers and buyer matches, expired RFQs, incompatible terms, concurrent offers, order filters and sorting, currency grouping, and empty/error states. Run frontend type checks and a live buyer-to-seller flow against a configured test backend.

## Build milestones

1. Confirm scope decisions and verify baseline routes, schema, and auth with test organizations.
2. Verify dashboard metrics, filtered order views, and the meaning of transaction history.
3. Verify catalog lifecycle, marketplace visibility, and continued access to linked trade history.
4. Verify both RFQ matching directions and the listing-to-offer workflow with multiple sellers and buyers.
5. Define and build approved automatic demand, inventory, workforce, and assurance workflows once their open questions are resolved.
