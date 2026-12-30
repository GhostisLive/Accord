# UI_SPEC.md

## Critical ambiguities

- [OPEN QUESTION] Which metrics and history definition are mandatory on the dashboard?
- [OPEN QUESTION] Should a suggested purchase need be reviewed, automatically published, or both under configurable rules?
- [OPEN QUESTION] What quote visibility should buyers have, and which staff and auditors may see employee or evidence screens?
- [OPEN QUESTION] Are dark mode, custom responsive breakpoints, or new page routes required?

## Design direction

Use the existing BizzNet warm neutral theme and Tailwind scale. Use the global background #FAF8F5, elevated surface #FFFFFF, text #2C2418, secondary text #5C5040, border #E8E0D4, accent #6B5B3E, verified #2E7D5B, audited #C68A17, and danger #C44133. Reference globals.css for the full token set. Pair status colors with labels. Use the app's configured sans typography, bold headings, and tabular figures for amounts. Follow existing rounded cards, thin borders, and restrained shadows. [TBD - ASSUMPTION] Keep the current light theme and Tailwind md/lg/xl breakpoints. Stack cards and filters on smaller screens, contain horizontal table overflow, and use the existing mobile navigation drawer.

## Routes and access

| Current route | Purpose and access |
|---|---|
| /dashboard | Signed-in business overview and trade activity. Bind to P1. |
| /products | Organization catalog and marketplace visibility. Mutations require ownership. Bind to P2. |
| /marketplace | Eligible listings, supplier recommendations, and buyer demand. Bind to P3. The API requires bearer auth. |
| /rfq | Available requests and My requests, with creation and bidding. The existing request query parameter highlights a linked RFQ. Bind to P3–P4. |
| /negotiations | Negotiation workspace for buyer and seller. Bind to P4. |
| /orders, /transactions | Existing dedicated routes. The dashboard uses live orders. [OPEN QUESTION] How should the existing sample transaction view be reconciled with live dashboard history? |
| /auditor-dashboard, /auditor/audit-logs, /auditor/certifications, /labour-audit, /company-audit, /carbon-audit | Existing auditor and business audit surfaces. Bind future changes to approved P5 requirements and the server access matrix. |

Use the existing sidebar with Dashboard, Marketplace, Products, Negotiations, RFQs, Orders, and Transactions entries. Preserve role-aware auditor navigation. URL persistence for dashboard and catalog filters, additional employee/inventory routes, and signed-out redirects beyond existing behavior are [OPEN QUESTION].

## Screen behavior

| Screen | Layout, actions, and bindings | States |
|---|---|---|
| Dashboard | Overview metrics followed by order counters and Ongoing orders, Order queue, and Transaction history views. Search order number/title. Filter direction, status, and date range. Sort by date, delivery deadline, or value grouped by currency. Show order, direction, status, relevant date, deadline, amount, and currency. Link to Orders. P1. | Show loading and retry independently of other dashboard sections. Distinguish an empty view from empty filter results. Show Unscheduled for absent deadlines. |
| Products | Catalog table with search, category and status filters, product price/unit, stock, status, visibility, and actions. Use add/edit modal. Make Publish and Unpublish explicit. Edit status to Discontinued. Confirm permanent catalog removal. P2. | Disable publication while discontinued or while a write is pending. Read server-confirmed visibility after saving. Keep unsaved values and show errors when a write fails. |
| Marketplace | Show Suppliers for your requests and Buyers with open requests alongside browseable listings. Give each match its RFQ title or matching product, and name the counterparty. Buyer cards link to an RFQ. Listing details lead to negotiation where eligible. P3–P4. | Separate matching failures from the listing feed. Explain how to create an RFQ when appropriate. Display no-match and no-listing states separately. Disable negotiation when ineligible or pending. |
| RFQs and negotiations | Provide Available to bid and My requests, a create RFQ action, and the existing bid form. In negotiations, show thread selection, counterpart, latest offer, status, and available actions. Seller can review received offers. P4. | Show pending submissions, closed requests, no bids, load errors, and validation feedback. [OPEN QUESTION] Confirm the seller's preferred offer grouping and buyer visibility rules. |
| Inventory, workforce, and assurance | Preserve existing audit screens. [OPEN QUESTION] Define record fields, data bindings, actions, states, and role-specific layouts after P5/P6 workflows are approved. | [OPEN QUESTION] Define permission-denied and sensitive-data states with the approved access matrix. |

## Components and interaction

- Reuse Sidebar with currentRole, orgName, and nodeId. Use TradeDashboard with organizationId. Reuse existing listing cards, status badges, and negotiation tabs where they already serve the feature.
- Component interfaces should take typed records, display labels, pending/disabled state, and explicit action callbacks where needed. Use native labeled inputs and selects, semantic tables and headings, keyboard focus indicators, and programmatically announced feedback. Confirm focus enters a modal and returns to its trigger when dismissed.
- Validate required fields and numeric values using the existing API schemas. Validate date range order and present server errors near the relevant control. Do not invent business bounds where requirements are unresolved.
- [TBD - ASSUMPTION] Use server-confirmed publication and offer changes. Use pending states to prevent duplicate submissions. Retain input after a failed write. Use inline errors and brief success feedback. Confirm irreversible catalog deletion and keep cancellation accessible.
- [TBD - ASSUMPTION] Keep motion to brief existing transitions and respect reduced-motion preferences. Theme changes, animation timing, and formal accessibility conformance targets remain [OPEN QUESTION].
