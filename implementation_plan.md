# BizzNet implementation plan

Read [PRODUCT_SPEC.md](PRODUCT_SPEC.md), [UI_SPEC.md](UI_SPEC.md), and [AGENT.md](AGENT.md). The repository already contains work for P1–P4. Start by verifying it and turn remaining gaps into changes. The first release covers the trade workflow. P5 and P6 need product decisions before implementation.

## Ownership

| Owner | Primary area | Deliverables |
|---|---|---|
| Developer 1 | Backend, data, permissions, and matching | Test environment, API contract verification, organization-scoped data and permissions, listing lifecycle, match ranking, RFQ and negotiation behavior, backend tests. |
| Developer 2 | Frontend and user workflows | Dashboard, catalog, marketplace, RFQ and negotiation screens, accessible interaction states, and browser verification. |

Developer 1 is the primary editor of backend services and migrations. Developer 2 is the primary editor of frontend routes and components. Agree on any contract changes before editing both sides. Each developer reviews the other’s changes for the workflows they share.

## Milestones

| Order | Developer 1 | Developer 2 | Done when |
|---|---|---|---|
| 1. Establish the baseline | Restore a runnable test backend through the existing setup. Verify schema and migrations. Seed test organizations and inventory of sample listings, RFQs, offers, and orders using the existing tooling. | Run the frontend and type checks. Walk the existing screens. Record gaps against P1–P4, including differences between the dashboard and standalone Transactions page. | Both developers can use the same test scenario. Existing route shapes and defects are recorded. |
| 2. Dashboard and catalog (P1–P2) | Verify order scoping and status semantics. Verify catalog ownership, atomic publish/withdraw/discontinue, and retention of linked trade history. Test repeat publication and cross-organization requests. | Verify dashboard metrics, sort and combined filters, currency-specific totals, and data states. Verify catalog edit/publish/unpublish/discontinue flows, pending feedback, and delete confirmation. | Two organizations see only their own orders. Filters behave consistently, and catalog actions change public visibility without breaking prior negotiations. |
| 3. Matching and bidding (P3–P4) | Verify RFQ-based ranking with multiple eligible sellers. Cover expired requests, self-matches, withdrawn listings, and incompatible terms. Verify RFQ and negotiation permissions, including seller visibility of offers on its own listings. | Verify supplier matches and buyer demand cards, RFQ deep links, My requests and Available to bid, and listing-to-negotiation actions. Verify that sellers can review offers from multiple buyers and that failed submissions retain input. | A buyer sees multiple relevant suppliers, a seller finds relevant buyer demand, and a buyer can submit an offer that the seller can find. |
| 4. Integrate and verify | Run backend regression tests for access, lifecycle, and matching. Verify agreed acceptance behavior if included in the release. | Run frontend type checks and browser checks at desktop and mobile widths. Exercise errors, empty states, and keyboard navigation. | Both developers sign off on the shared test scenario. Release-blocking defects are resolved, and unresolved product decisions are documented. |
| 5. Define later work (P5–P6) | Propose the data, permission boundaries, and contracts once product decisions are made. | Propose screens and actions using the approved operational workflows. | Inventory, workforce, assurance, and automated demand each have approved scope and acceptance criteria before implementation starts. |

## Parallel work and handoffs

- Start the baseline together. Once API response fields are verified, Developer 2 can work on dashboard and catalog screens while Developer 1 validates backend behavior.
- Before marketplace integration, Developer 1 hands off example responses from the existing recommendations, RFQ, and negotiation routes, including empty and failure cases. Developer 2 checks those responses against the UI bindings and reports contract gaps before adding frontend workarounds.
- Developer 2 owns the browser walkthrough. Developer 1 verifies expected database state and permissions after each write. Keep test data isolated from production.

## Shared acceptance scenario

1. A manufacturer publishes an RFQ for a production input. Two eligible suppliers with matching active listings appear in its recommendations. Each supplier can see the relevant buyer request.
2. Two buyers submit offers on one published product. Its seller can find both offers. An unrelated organization cannot access the private negotiation threads.
3. The seller unpublishes or discontinues the product. It disappears from discovery and recommendations. Existing negotiation history remains accessible to authorized parties.
4. With seeded ongoing and fulfilled orders, the dashboard shows the correct queue, history, filtered results, and totals by currency. Verify the agreed order handoff from accepted quotes separately if that behavior is in scope.

## Decisions to resolve

- [OPEN QUESTION] Required dashboard metrics and whether transaction history represents fulfilled orders, invoices, or settled payments. Until decided, retain the existing dashboard label for order values.
- [OPEN QUESTION] Which offers buyers can see, who can accept them, and how simultaneous acceptance or partial fulfillment should behave. Validate the seller's own-offer review and trading-party access while these decisions are pending.
- [OPEN QUESTION] Which buying signals supplement RFQs and whether automatic demand is drafted or published. P3 uses the current open-RFQ signal.
- [OPEN QUESTION] Which inventory, workforce, and audit workflows come first and what evidence permissions apply. Preserve existing screens while those requirements are defined.
