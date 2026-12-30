# BizzNet — Dispatch

**Product design specification**  
**Direction:** Indian commerce, editorial clarity, practical business tools  
**Scope:** Desktop and mobile product UI for startups, MSMEs, suppliers, buyers and auditors

## 1. Design intent

BizzNet connects businesses through procurement, negotiation, inventory, transaction management, supply-chain provenance and independent verification. Dispatch is a confident, approachable visual identity for that working environment.

The experience should feel like a well-organised trading desk with the warmth of Indian commercial culture: printed invoices, colourful freight vehicles, packaging marks, clear ledgers and purposeful signage. It should be credible enough to approve a purchase, review a certificate or examine financial records while remaining distinctive and enjoyable during ordinary daily work.

### Design principles

- Make the next useful business action immediately apparent.
- Preserve the original product workflows and information. Redesign presentation without reducing functional coverage.
- Give the dashboard a clear hierarchy: current decision, original business metrics, daily work and analytical detail.
- Express personality through typography, original illustration, colour and concise language.
- Give dense commercial information a calm, predictable layout with aligned numbers and visible units.
- Use visual emphasis selectively. A single outstanding decision is more helpful than a wall of equally prominent panels.
- Treat verification, financial commitments and carbon estimates as serious information. Show their source, status and limitations.
- Support both businesses that buy and those that sell, as well as independent auditors.

## 2. Brand and visual identity

### Name and mark

Keep the product name **Accord**. Dispatch is the internal design direction and does not require a public-facing renaming.

Retain the lowercase `accord` wordmark with a compact three-stripe symbol. The stripes use coral, marigold and mint, reflecting the painted markings on Indian commercial transport. On dark navigation surfaces, render the wordmark in warm white.

Use the mark consistently in the navigation, sign-in and registration screens. Avoid adding decorative logos to ordinary tables or audit documents.

### Colour system

| Token | HEX | Application |
|---|---|---|
| Forest ink | `#192C28` | Main text, navigation, primary buttons |
| Trade green | `#006750` | Links, selected controls, verified records, active states |
| Paper ivory | `#F8F6ED` | Main application background |
| Warm white | `#FFFEF9` | Form fields, message surfaces, document previews |
| Mint | `#BDE7D5` | Featured offer, selected conversation, soft informational surfaces |
| Mint shadow | `#83C7AC` | Illustration shading and chart accents |
| Marigold | `#FFCE55` | Highlighted decisions, approaching deadlines, supporting illustration |
| Coral | `#FF6236` | Brand illustration and sparing emphasis |
| Muted text | `#536861` | Metadata, secondary labels |
| Divider | `#CED7CC` | Table rules and section separation |
| Attention | `#A34020` | Pending review, counteroffers, warnings |
| Focus | `#DD762A` | Keyboard focus outline |

Primary actions use forest ink with white text. Green is the primary link and positive-status colour. Marigold highlights a meaningful decision; it should not become the default background of every record. Coral is strongest in the original truck artwork and should remain scarce in data-dense areas.

Use descriptive status text with colour. Validate contrast for every text/background combination. Avoid white body text over mint, coral or marigold.

### Typography

| Usage | Typeface | Size / weight |
|---|---|---|
| Dashboard greeting | Fraunces | 42–58 px, bold |
| Page title | Fraunces | 40–56 px, bold |
| Featured offer title | Fraunces | 32–49 px, bold |
| Section heading | Fraunces | 26–30 px, bold |
| Subheading | Fraunces or Inter | 20–23 px, bold |
| KPI value | Inter | 30–38 px, bold |
| Table and body | Inter | 14–16 px, regular |
| Primary actions | Inter | 14 px, bold |
| Metadata | Inter | 12–14 px, regular |
| Mobile page title | Fraunces | 30–34 px, bold |

Use sentence case throughout. Use tabular numerals for quantities, currency, times, scores and financial columns. Keep line height around 1.45–1.55 for body text and 1.1–1.2 for headings. Avoid condensed type and tiny all-caps headings. Use no more than two type families.

### Illustration

The signature visual is an original illustrated freight truck with painted geometric flowers, a marigold container, coral cab, deep green outlines and mint landscape. Preserve this design from Dispatch.

- In a featured offer, let the illustration occupy its own region, typically the right 40–46% of the panel.
- Keep essential copy and CTAs independent from the artwork. On compact viewports, move the art below the copy or reduce its scale without covering content.
- Use original illustrated carton samples for the concept marketplace. Production listings should display genuine supplier-uploaded photographs when available; a clear neutral placeholder is acceptable for missing photos.
- Avoid repeating the same truck in every business screen. Authentication, selected delivery moments and the dashboard are the natural places for it.
- Do not use stock AI avatars, generic network spheres, abstract purple waves, glowing icons or heavy effects.
- Keep all interface text as readable, selectable text. Illustration assets must not embed essential data.

## 3. Layout system

### Desktop

- Design reference frame: 1440 px wide.
- Main content: centred, maximum 1320 px wide, around 91% viewport width.
- Horizontal navigation height: 74 px.
- Use an underlying 12-column grid, with 24–40 px gutters depending on width.
- Standard space scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64 px.
- Use 24–32 px horizontal padding on standard forms or standalone panels; use 24–42 px for the featured dashboard offer.
- Separate related sections with whitespace and subtle horizontal rules. Avoid a border around every section.
- Standard row height: 52–68 px, taller for a two-line record.
- Typical form control height: 44–48 px.
- Radius: 6–8 px for buttons and controls, 12–16 px for significant standalone panels, 14 px for dialogs.
- No decorative shadows. Use a restrained elevation for popovers and dialogs when needed to separate layers.

### Responsive behaviour

| Width | Behaviour |
|---|---|
| Above 1000 px | Full navigation, dashboard decision and metrics share one row, two-column operational content, 3-column analytics |
| 681–1000 px | Condensed navigation, stacked feature layout, metrics across three columns where they fit, two-column analytics |
| 680 px and below | Compact header and menu; single-column layout; metrics as readable horizontal rows; stacked analytics; cards or priority columns for dense tables |

Test widths of 360, 390, 768, 1024, 1280 and 1440 px. The desktop layout should not simply be scaled down. Product details, negotiation terms and monetary amounts must remain accessible on mobile. Tables can scroll in a contained region when necessary, with a labelled accessible alternative.

## 4. Navigation and information architecture

Business navigation uses a dark header with the brand, Dashboard, Market, Products, Negotiations and More. The organisation control appears on the right and opens relevant profile or account actions. The More menu groups RFQs, Orders, Transactions, Messages, Labour audit, Company audit and Carbon audit.

An auditor has a different navigation set: Workspace, Audit logs, Certifications, Messages, Profile. The active destination is indicated by a marigold underline or text accent, and the label remains visible.

Display the current organisation and role. Preserve the user’s active organisation across navigation and show a clear role switch only if the product actually supports it. Avoid suggesting that a business has auditor privileges simply because it can request an audit.

The prototype's Previous/Next screen selector is a design-review tool, not part of production navigation.

### Screen inventory

| Screen | Existing destination / context |
|---|---|
| Dashboard | /dashboard |
| Marketplace | /marketplace |
| Negotiation room | /negotiations |
| Product catalogue | /products |
| Product detail and provenance | Marketplace listing details |
| Requests for quotation | /rfq |
| Orders | /orders |
| Transactions | /transactions |
| Messages | /messages |
| Labour audit | /labour-audit |
| Company audit | /company-audit |
| Carbon audit | /carbon-audit |
| Request audit | /request-audit |
| Create audit request | /auditor/create-audit-request |
| Company profile | /profile |
| Auditor workspace | /auditor-dashboard |
| Audit logs | /auditor/audit-logs |
| Certifications | /auditor/certifications |
| Sign in | /login |
| Registration | /signup |

These are the 20 screens in the refined Dispatch gallery. Product provenance is embedded into marketplace details; it should not be treated as an implemented separate /provenance page. Standalone AI matching was explored in earlier concepts but is not part of the confirmed screen inventory.

## 5. Dashboard — refined Dispatch layout

The dashboard is the most important design reference. Everything should feel connected to the working day, rather than looking like unrelated widgets assembled on a page.

### Desktop composition

```text
┌──────────────────────────────────────────────────────────────┐
│ bizznet  Dashboard  Market  Products  Negotiations  More     │
├──────────────────────────────────────────────────────────────┤
│ Morning, Riya.                             + New RFQ         │
│ Wednesday, 30 December · Kolkata                             │
├───────────────────────────────────────┬──────────────────────┤
│ Paperform Works · Offer expires 4 pm  │ Active negotiations 4│
│ ₹3,000 less.        [painted truck]   ├──────────────────────┤
│ 2 days later.                        │ Carbon footprint     │
│ 5,000 mailers at ₹18.50 each.          │ 107.98 t CO₂e        │
│ Review offer →                       ├──────────────────────┤
│                                       │ Pending verifications│
│                                       │ 4                    │
├───────────────────────────────────────┴──────────────────────┤
│ Your negotiations           Search    │ Your products       │
│ Listing / partner / role / price      │ Product / stock     │
│ Deal status                           │ Catalogue →         │
├───────────────────────────────────────┼──────────────────────┤
│ On your desk                          │ Incoming deliveries │
│ Tasks with deadlines                  │ Expected arrival    │
├───────────────────────────────────────┴──────────────────────┤
│ Supply chain intelligence                   Request audit  │
│ Emissions         Deal velocity         Supplier verification│
└──────────────────────────────────────────────────────────────┘
```

Use the 1.9:1 desktop split from the refined dashboard. The left column contains business activity and the larger illustrated offer; the right column contains the original key metrics, stock and deliveries. Keep the heading, offer and metrics aligned. Metric rows sit on the paper background with thin separators and large numerals, without creating three additional rounded cards.

### Featured offer

The featured mint panel contains one actionable negotiation or procurement issue. Use a real difference in cost, quantity, delivery or terms. Example: Paperform Works can supply 5,000 mailers at ₹18.50 each, saving ₹3,000 compared with ₹19.10 each, with delivery on 14 January instead of 12 January. The CTA opens the actual negotiation.

Show the expiry only if known. If there are no outstanding offers, substitute the next relevant business task or verified shipment status. If no activity exists, show a compact first-action prompt.

### Original dashboard metrics

Retain all three headline metrics from the original implementation:

| Metric | Example | Drill-down |
|---|---|---|
| Active negotiations | 4 deals | Buyer/seller breakdown and pending negotiation list |
| Carbon footprint | 107.98 t CO₂e, estimated | Carbon calculator and facility context |
| Pending verifications | 4 requests | Provenance records awaiting verification |

**Definition rules**

- Active negotiations should count records with a genuinely active status, excluding terminal states. The original frontend uses the total negotiation array length; reconcile that discrepancy with the underlying data before changing the calculation. If totals are used, label the value “Total negotiations”.
- When showing estimated carbon emissions, display the units and estimate qualifier. The original implementation switches to the sum of facility intensity factors when facilities exist; keep those values explicitly labelled as factors, separate from total tonnes of emissions. Never relabel a factor as tonnes.
- Pending verifications represent records lacking verification confirmation. Missing records and pending verification are different conditions.
- Every metric is actionable and leads to supporting records. A number is not a clickable control unless its action exists.

### Product inventory

Display product name, category or variant, stock quantity with units, and real listing status. Use a “Catalogue” link. Selecting an item opens details: stock location, minimum order quantity (MOQ), unit price, status and description.

### Negotiations

Show listing title, counterparty, buyer/seller role, unit price and status. Support search by product or partner. Selecting a row reveals terms, role, counterparty and whether provenance has been reviewed. Preserve access to the original searchable negotiation table. Use readable rows and reserve colour for decisions that require attention.

### Daily operations

The “On your desk” and “Incoming deliveries” sections are retained from the Dispatch concept. Use dated rows, action-specific copy and real status. They should be shown only when backed by relevant records; do not generate fictitious tasks in production.

### Analytics

Display three analytics panels without unnecessary card borders:

1. **Emissions:** area or line chart in tonnes CO₂e, with months, labelled scale and source. Preserve scope breakdown where available.
2. **Deal velocity:** days to close and acceptance rate. Use separate scales or clearly separated plots with units and a legend. Show accepted, pending and rejected counts in the detail view. Define the time period and acceptance denominator.
3. **Supplier verification:** donut or segmented bar with counts and text labels. Green = verified, marigold = pending. Example: 12 of 16 records verified (75%).

Handle no-data periods with “No data available” and a next action where useful. The early concept charts contain fictional series; production charts must never imply measured history when it is unavailable.

### Carbon calculator

Open a focused dialog from the carbon metric. Preserve the original inputs: purchase weight in metric tonnes, sales units, transport distance in kilometres, and transport days. Surface applicable material, product and transport emission factors as identifiable assumptions. Show purchase, sale and freight contributions separately.

The original prototype calculates the illustrative estimate using:

- Purchase emissions (kg) = purchase tonnes × 1,000 × material factor.
- Sales emissions (kg) = units sold × product factor.
- Transport emissions (kg) = purchase tonnes × distance × mode factor × (1 + days / 10).
- Total tonnes CO₂e = sum of the three contributions / 1,000.

With the original example values of 50 t, 100 units, 450 km, 2 days, and factors 2.1, 1.4 and 0.105 respectively, the estimate is 107.975 t CO₂e (displayed as approximately 107.98). These are illustrative assumptions inherited from the prototype, not a validated emissions-accounting standard. Production methodology and factors require domain validation and source attribution.

Validate non-negative numerical inputs and clearly distinguish unavailable inputs from a genuine zero. Changing calculator assumptions updates the estimate without silently changing an audited record.

## 6. Commerce and procurement screens

### Marketplace

Use a spacious product catalogue with commercially meaningful information. The top section shows search and filters for category, unit price, provenance level and location where supported. Place a primary RFQ action nearby.

Each listing shows a product photo or original illustrative sample, name, supplier, location, unit price, MOQ, available quantity, provenance status and delivery estimate if available. Display price and unit together. Keep offer comparison easy by aligning values across the grid.

Allow opening a listing detail or initiating a negotiation. Provide a compact table view for high-density purchasing if useful. An empty marketplace gives a relevant prompt to list a product or adjust filters.

### Product detail and provenance

The detail screen combines a large product image on the left with a clearly organised specification list on the right. Heading, supplier, price/unit, MOQ, quantity, location, dimensions, material and delivery terms are visible before secondary information.

Provide a provenance section with grade, record type, source, verifying party, evidence reference, verification date and pending or unavailable evidence. Do not claim a supply-chain event or certification is verified without a corresponding record. “Start negotiation” is the primary action.

### Product catalogue

Use a compact metric strip for number of products, marketplace listings, inventory and drafts. The table shows product, category, stock with units, unit price, listing visibility and status.

Allow search, category/status filters, selection, editing and creating products. Add/edit forms retain product name, category, quantity, unit, MOQ, stock location, price, listing visibility and description. Keep destructive actions secondary and confirm their consequences.

### RFQ management

Use a clean request register with the original summary metrics for visible RFQs, submitted bids, active or shortlisted bids, and awarded requests where available.

Rows show requirement, requested quantity, budget, required provenance, category, expiry/status and bid count. Provide request and bid details, create RFQ, bid submission, comparison and selection based on existing capabilities. A request form keeps units, quantity and budget consistent. Differentiate buyer-owned requests from requests open for supplier bids.

### Negotiation room

Give commercial terms the greatest visual priority. Keep product and counterpart context at the top with current status. Compare requested and offered terms in aligned columns and show actual differences.

| Term | Requested | Offered | Difference |
|---|---:|---:|---:|
| Unit price | ₹19.10 | ₹18.50 | −₹0.60 |
| Quantity | 5,000 | 5,000 | Unchanged |
| Delivery | 12 Jan | 14 Jan | +2 days |
| Total | ₹95,500 | ₹92,500 | −₹3,000 |

The example is illustrative and assumes freight included with no additional costs.

Use a companion conversation or supplier-note area. Keep accept, reject, counteroffer and any required provenance review accessible according to actual permissions and negotiation state. Use explicit confirmation for accepting binding terms. Preserve earlier offers in history and distinguish drafts from submitted changes. Do not present speculative automated advice as an existing feature.

### Orders

Show actual total, pending, shipped/in transit, delivered and cancelled counts where supported. Use a status-filtered order table with order reference, product, partner, order date, quantity, total, expected delivery and current fulfilment stage.

The detail view provides a chronological shipment timeline based on actual events. Estimated arrival is explicitly labelled. Users should understand what has happened, what is pending and which action is available next.

### Transactions

Use a ledger rather than a dashboard full of financial decorations. Show total debit and credit values, generated bills and average order size only when calculable. Preserve currency and period context. Rows show bill/reference, counterparty, date, transaction type, amount, status and document action.

Selecting a bill reveals order quantities, unit prices, taxes and other charges if recorded, final total and payment or escrow state. Never invent tax compliance, payment proof or settlement. Export and download labels must identify the actual file or record.

### Messages

Desktop: two-pane workspace with conversation list and selected exchange. The selected conversation is mint against the dark list area. Show sender, time, readable message text and attachment controls if supported.

On mobile, the list and conversation become separate views with a back action. Link relevant negotiation or audit request only when associated. Composer input and send operation need pending, sent and failed states. Keep conversation content separate from binding procurement approvals.

## 7. Audit workflows

Audit screens use the same ink, ivory, green and typography, with reduced illustration. Compliance information should feel like a reviewed record, with prominent evidence and dates.

### Labour audit

Retain audited workforce, safety rating and wage compliance. Display the historical compliance trend with a clearly labelled period and scale. Provide facility inspection records with facility, employees, safety score, wage status, evidence, audit date and outcome where available.

Distinguish an audit that is pending, passed, failed, expired or missing. A percentage needs a denominator or explanatory detail. Missing evidence is not equivalent to failed compliance.

### Company audit

Show company trust score or index, tax/registration compliance and financial review status when supported. Include trends only with real historical records. Below, provide audit requests and certificates, issuing auditor, issue date, expiry and actual status.

Link each score to supporting criteria or record details. Do not imply professional or regulatory endorsement from a decorative badge.

### Carbon audit

Show facilities tracked, carbon intensity and upstream coverage with units and scope. Present material or facility emissions in a properly labelled table and trend chart. Include underlying quantities, factors, dates, record sources and verification states where available.

Put carbon estimates and audited values into separate contexts. Provide an explicit method/source view for calculated figures.

### Request audit — business role

A focused form allows the business to select an auditor, audit type, desired due date if supported and scope/requirements. A nearby information panel can explain documents to prepare for the selected audit, but must not invent requirements. Review and submit, show confirmation from the product, and link to the created request.

### Create audit request — auditor role

Use the same form components, with the target company rather than an auditor selector. The auditor chooses company, type, scope and any supported due date. Distinguish sent requests from accepted or assigned assignments.

### Auditor workspace

Use an operational queue with pending, in-progress, completed and next-due information. The main table shows organisation, audit type, due date, request reference, status and score where available.

A secondary section highlights certificates nearing expiry or requests needing attention only when such records exist. The primary action creates an audit request.

### Audit logs

Use chronological or grouped records for open requests and completed audits. Provide filters for company, date, type and state. Show actor, recorded time, outcome and references where available. An inspection view provides the supporting evidence trail; logs should not imply editable audit history.

### Certifications

Use search by certificate ID or company. Show certificate identifier, organisation, audit type, score, issuing party, issue date, expiry and status. Emphasise an actual upcoming expiry through a thin warning surface or marigold alert, with the action to review or renew.

Certificate creation uses existing supported fields and validations. Mark a certificate issued only after successful creation. Distinguish verified, expired, revoked, pending and unavailable states according to the actual data.

## 8. Profile and authentication

### Company profile

Display company name, organisation role, location and account details in a clean information layout. Preserve GST/VAT or registration identifier, node ID, and public verification key where applicable; mask sensitive values according to permission and need. Provide explicit copy actions only for values the user can legitimately access.

List team delegates, roles and permission tiers where supported. Distinguish personal profile and organisation-level permissions. Avoid adding unsupported team-management controls.

### Sign in

Use the compact brand header, a calm paper background, and a focused email/password form. A separate illustration can add identity if it does not compete with the inputs. Provide password visibility, appropriate validation and a clear registration link. Only show recovery when that route actually exists.

### Registration

Use the existing supply-chain/business role options, organisation name, registration identifier, work email and password. Explain role differences briefly if needed. Display inline validation, preserve entered values when correcting an error and provide a link back to sign-in.

## 9. Reusable component guidelines

| Component | Design and behaviour |
|---|---|
| App header | Forest bar, current route underline, role-sensitive navigation, organisation context |
| Page heading | Fraunces title with one primary action, meaningful subtitle only when necessary |
| Primary button | Forest, white text, 7 px radius, verb-led label, visible loading and focus |
| Secondary button / link | Green text or restrained outline, arrow only for meaningful navigation |
| Metric row / band | Clear label, large Inter numeral, optional unit and supporting action, thin rules |
| Featured offer | Mint surface, editorial headline, compact deal explanation, artwork in separate area |
| Data table | Quiet row separators, aligned numeric columns, clear headers, selectable details |
| Product listing | Image, supplier, product, price/unit and verification; avoid chips for every field |
| Search and filter | Labelled inputs, clearable values, results count when useful |
| Status | Short sentence-case text and semantic colour; never colour alone |
| Dialog / detail drawer | Ivory or warm white, title, close button, readable fields, focus management |
| Message composer | Text input, attachment affordance if supported, send state |
| Charts | Labelled axes and units, accessible values and time range, no fake live indicators |
| Alert | Meaningful warning or error with cause and next action |
| Empty state | Specific explanation and relevant primary action |
| Skeleton | Mimics actual content size and density without flashy animation |
| Toast | Brief feedback after successful or failed user action |

## 10. States, behaviour and accessibility

- Define default, hover, focus-visible, pressed, disabled, loading and error states for every interactive control.
- Use semantic headings, buttons, links, labels, tables and landmarks. Provide accessible names for icon-only actions.
- Keyboard users can navigate the complete product, open and close dialogs, select filters and submit forms. Restore focus to the initiating control after modal dismissal.
- Aim for WCAG AA contrast and 44 px touch targets for important controls. Do not rely solely on colour, hover or animation.
- Use visible units with financial and emissions figures; display dates clearly and distinguish estimated dates from actual events.
- Preserve data entry and search filters through ordinary navigation where appropriate.
- Loading states do not report zero. Empty, unavailable, stale and error states are distinct.
- Error text identifies what failed, whether work was saved and what the user can try.
- Use restrained 120–180 ms interaction transitions; respect reduced-motion preferences. No entrance animation on every section.
- Do not display success before the action has succeeded. Avoid placeholder links that appear operational.

## 11. Content and data conventions

- Use direct copy such as “Review offer”, “Create RFQ”, “Request audit”, “View bill” and “See certificate”.
- Prefer brief contextual greetings and actual business actions. Avoid filler slogans, invented engagement metrics, or generic AI advice.
- Use INR amounts and Indian digit grouping where applicable (₹1,48,000). Always show unit price separately from total.
- Dates should read naturally, for example 14 Jan 2027. Include year when needed and show timezone for time-sensitive offers.
- Fictional concept data: Sundar Goods (buyer/retailer), Paperform Works (packaging supplier), Kite Press (printing), Loom East (textiles), Merit Audit (auditor).
- Sample data must be visibly identified in previews. Live screens use actual records and user permissions. Keep examples internally consistent across offers, orders, bills and verification counts.

## 12. Quality bar — avoid generic AI-generated design

- Do not add ornamental badges, eyebrow text, repeated section descriptions, or invented proof.
- Do not apply a coloured stripe to every panel. Reserve strong accents for actual semantic meaning.
- Avoid nesting outlined boxes inside cards. Use spacing, typography and alignment to group information.
- Avoid glassmorphism, purple gradients, neon glows, background grids, generic bento layouts and decorative charts.
- Do not repeat the same panel template across unrelated tasks. A ledger, conversation, RFQ list and certificate register have different structural needs.
- Never use a screenshot as the live application interface. Maintain real readable content and controls.
- Use one primary focal point and genuine hierarchy on every screen.
- Keep the interface enjoyable through the original brand artwork and thoughtful composition rather than gamification, excessive emojis or meaningless motion.
- Make verification evidence, dates and business outcomes readily inspectable.

## 13. Design acceptance checklist

- [ ] All 20 Dispatch screens covered with the same visual system.
- [ ] Original three dashboard metrics and all three analytics views retained.
- [ ] Illustrated featured offer, stock, negotiations, daily work and delivery tracking integrated into one coherent dashboard.
- [ ] Real products and records use correct units, states, roles and references.
- [ ] Business and auditor navigation reflect different responsibilities.
- [ ] Every workflow includes loading, empty, error and success treatments where relevant.
- [ ] Desktop and mobile layouts inspected at representative widths; no clipped content or hidden actions.
- [ ] Keyboard, contrast, focus and readable data labels checked.
- [ ] Demo data and estimates clearly distinguished from verified or live information.
- [ ] No unsupported capabilities implied by visible controls.
- [ ] Final screens reviewed with actual business tasks: find a supplier, create RFQ, compare a counteroffer, check fulfilment, review a bill, inspect provenance and request an audit.

## 14. Reference and scope

- Visual source: refined BizzNet Dispatch HTML gallery (dashboard rebuild plus 19 module previews).
- Product workflow source: existing BizzNet repository, https://github.com/GhostisLive/Bizznet.
- Concept file: https://www.figma.com/design/xQgM0AtwdTy7QvE28BGXgN.
- Design review reference: https://www.paralect.com/blog/signs-of-ai-slop-in-design.
- The Dispatch HTML is a prototype with illustrative data. The source gallery's dashboard interactions were checked in JavaScript; visual rendering at every viewport and production integration remain to be verified.
- This document defines the target visual design, information architecture, screen requirements and interaction standards. It does not prescribe implementation technologies.
