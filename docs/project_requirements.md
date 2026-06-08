# DISTRIBUTION ERP SYSTEM -

# IMPLEMENTATION PROPOSAL

## 1. Introduction

This proposal outlines the design, implementation, and deployment plan for a fully customised
Enterprise Resource Planning (ERP) system tailored to the distribution business operations of
Infomac IT Solutions. The solution is built on ERPNext and the Frappe framework, a proven open-
source ERP platform that already covers the transactional backbone required for distribution
operations, including sales, purchasing, inventory, payments, accounting, and role-based access,
while offering a mature and well-documented extensibility model for building distribution-specific
capabilities on top.

The requirement spans a broad operational scope: order processing with warehouse token
execution, end-to-end delivery management with proof capture, voucher-based expense
management with hierarchical budget allocation, warehouse space and refill management, target
and incentive tracking, automated collections, CRM, service ticketing, and API openness. This
proposal maps each of those requirements against what ERPNext already provides out of the box,
identifies where custom development is needed, and presents a phased approach that delivers the
most critical workflows first.

For the current phase of implementation, the solution will use ERPNext’s standard user interface as
the primary user interface, along with a mobile-responsive web experience for field-facing
workflows such as delivery proof capture, warehouse scanning, and beat plan management. This
approach significantly reduces initial development cost and time while delivering a fully functional
system from day one. As the business evolves, a fully custom web frontend and dedicated mobile
application can be built independently at a later stage, using ERPNext purely as a headless API and
data layer, without requiring any changes to the core ERP or its data model.

## 2. Scope

The scope is organised to match the structured requirements provided. For each module, the
baseline ERPNext capability is described first, followed by the specific customisation required where
the standard system does not fully address the operational model.

### 2.1 Sales — Order Processing and Warehouse Execution

ERPNext baseline: Sales Order is a core ERPNext transaction. The standard flow from Sales Order to
Pick List, Delivery Note, and Sales Invoice is fully built in. Pricing rules, shipping rules, sales person
assignment, discount controls, and payment terms are all native. Workflow-based approval routing
is also a standard capability.

Custom implementation required:

- Token generation and queue management: When a Sales Order is submitted and approved,
    a unique token will be automatically generated and linked to that order. This token drives


```
warehouse execution. A custom Warehouse Token screen will be created within a dedicated
custom app to store the token number, order reference, current stage, and queue priority.
```
- Large-screen warehouse display board: A custom kiosk page will be built using Frappe’s desk
    page capabilities and real-time socket events. This board will show the token number, Sales
    Order number, and product details in real time, updated instantly whenever a token moves
    through stages. The display is accessible to warehouse staff, back-office coordinators, HR,
    and the sales team with appropriate role-based visibility.
- Sales Order approval gate: A combined approval check covering payment overdue status,
    credit limit exposure, pricing exceptions, and general validation errors will be implemented
    through a custom server-side rule engine triggered on Sales Order submission,
    complemented by Frappe’s native workflow engine for human approval routing.

### 2.2 Sales — Target and Incentive Management

ERPNext baseline: ERPNext natively supports sales target setting at company, sales person, and
territory levels, including period-wise allocation and target vs. actual variance reporting. Commission
on sales is also a standard feature.

Custom implementation required: Incentive formulas are organisation-specific. The system will
include a custom incentive calculation layer that applies configurable rules per sales person or team
against achieved targets, producing payout summaries. This will be built as a report-backed module
within the custom app.

### 2.3 Purchase

ERPNext baseline: The purchase module is fully covered out of the box. ERPNext natively handles
purchase requisitions, purchase orders, goods receipt, supplier records, item pricing, taxes, barcode-
assisted item entry, and warehouse selection. Reorder levels on items can automatically trigger
replenishment requests when stock falls below threshold. No significant custom development is
needed here beyond configuration and any client-specific approval layers if required.

### 2.4 Payment

ERPNext baseline: Payment processing is a core ERPNext capability, supporting payments against
sales invoices, purchase invoices, sales orders, and purchase orders. The system handles advances,
reconciliation, unallocated balances, and multiple invoices in a single payment. Native gateway
integrations include Razorpay, Stripe, PayPal, Paytm, GoCardless, Braintree, and M-Pesa. This is a
direct fit with no custom development required beyond gateway configuration.

### 2.5 Receipt

ERPNext baseline: Inward payments from customers are handled through the standard payment
receipt screen, which supports allocation to outstanding invoices and orders, advance management,
and later reconciliation. This is a direct fit requiring only standard configuration.

### 2.6 Accounts

#### 2.6.1 Accounting System

ERPNext baseline: ERPNext provides a complete double-entry accounting backbone: Chart of
Accounts, journal entries covering expenses, adjustments, contra entries, bank payments and
opening entries, receivables and payables ledgers, cost centres, financial reporting, and
reconciliation. This is broadly comparable to a Tally-style accounting system in capability. One


important note: while the accounting logic is equivalent, the screen navigation and report naming
conventions differ from Tally. User onboarding and training should account for this transition.

#### 2.6.2 Voucher-Based Expense Management with Hierarchical Approval

ERPNext baseline: ERPNext provides an Expense Claim screen as a standard form with approver
review and accounting impact on submission. Workflows and authorisation rules are also native for
multi-level approvals.

Custom implementation required: The requirement is for a voucher-first model where expenses are
raised, routed through a defined approval hierarchy, and consumed against pre-allocated zone or
person-level budget envelopes. A custom Expense Voucher screen will be created to sit alongside
the native expense form, linked to the budget allocation layer described below.

#### 2.6.3 Budget Allocation — HO to Zones to Individuals

ERPNext baseline: ERPNext natively supports budgeting against cost centres with control actions
(Stop / Warn / Ignore on over-budget) and period distribution.

Custom implementation required: The requirement introduces a cascading allocation model: HO
budget to zone budgets to individual sub-allocations. This does not map directly onto a single
ERPNext budget record. A custom Budget Allocation hierarchy will be created to model HO
envelopes, zone envelopes, and person-level sub-allocations, with server-side logic to track
consumption at each level and prevent over-allocation. Native cost centres and budgets will remain
as the accounting truth layer, with the custom allocation model sitting above it as the operational
control layer.

#### 2.6.4 Approval Matrix by Amount and Zone

ERPNext baseline: ERPNext workflows and authorisation rules support multi-level conditional
approvals natively.

Custom implementation required: The specific combination of zone-wise approver assignment and
amount-slab thresholds (e.g., Vashi zone up to ₹5,000 resolved to the designated approver) will be
modelled as a configurable approval matrix. Each voucher will resolve its approver chain at runtime
based on the zone and amount, rather than being hardcoded into a single workflow definition. This
is implemented through server-side rule resolution within the custom app.

#### 2.6.5 Collection Management with Automated SMS and WhatsApp Alerts

ERPNext baseline: Outstanding receivables and payment tracking are native. Dunning (overdue
invoice follow-up) is a standard screen in ERPNext. SMS is supported through a generic HTTP
gateway configuration, and WhatsApp notifications are officially documented through Twilio
integration.

Custom implementation required: A scheduled automation layer will be built to evaluate customer
outstanding balances by ageing bucket on a configurable cadence and trigger SMS and WhatsApp
reminder messages with the correct templates. The escalation logic, covering which bucket triggers
which message at which interval, will be fully configurable. Twilio will be used as the WhatsApp
provider given its official ERPNext documentation support.


### 2.7 Delivery Management

#### 2.7.1 Delivery Assignment — First Come, First Serve

ERPNext baseline: Delivery Trip is a standard ERPNext planning screen for transport with ETA
calculation and route optimisation. Auto-assignment rules natively support round-robin and load-
balancing strategies.

Custom implementation required: First-come, first-serve (FCFS) assignment is not a packaged
strategy in the standard assignment engine. A custom dispatcher module will maintain a queue of
available delivery persons ordered by their availability timestamp and will auto-assign the next
delivery task to the first available person when a delivery is ready.

#### 2.7.2 Delivery Task Flow

ERPNext baseline: Task and to-do primitives are native. Auto-assignment rules can assign records to
users automatically.

Custom implementation required: A custom Delivery Task screen will model the full lifecycle:
assigned, in transit, delivered, proof submitted, and closed. This will be linked to the delivery note
and delivery trip records, and will drive the delivery person’s mobile view.

#### 2.7.3 Delivery Proof and Travel Tracking

ERPNext baseline: File attachments, the Signature field type, and Geolocation field type are all
standard Frappe/ERPNext capabilities. Delivery Trip already provides route and ETA concepts.

Custom implementation required: The complete proof-of-delivery capture experience, covering
photo upload, customer signature, geolocation point capture at delivery, delivery cost entry, and
proof status, will be built as a PWA-accessible mobile page. The delivery person opens a task link on
their phone, completes each capture step, and submits. Proof files are attached to the Delivery Task
and become part of the document audit trail. Continuous GPS tracking is not planned in this phase;
point-in-time location capture at delivery is sufficient and avoids the complexity of background GPS
on mobile browsers.

#### 2.7.4 Delivery Document Handling

ERPNext baseline: File attachments on records, email with PDF attachments, and print formats are
all native.

Custom implementation required: A structured checklist will be added to the Delivery Task to track
upload of the signed invoice copy, courier docket, and customer email acknowledgement. A monthly
file submission tracker will be built as a report showing pending and completed physical file
submissions by delivery person and period.

### 2.8 Warehouse Management

#### 2.8.1 Space Management and Layout

ERPNext baseline: ERPNext supports a warehouse master with a location tree down to room, row,
shelf, and bin. Putaway rules support directed putaway by item, capacity, and priority. Warehouse
Capacity Summary is a native report.

Custom implementation required: Physical layout modelling, covering aisle maps, rack dimensions,
slot capacity, and compatible item types per slot, requires a custom Warehouse Slot master. A visual
layout page or structured slot-occupancy report will be built to show which products are placed


where with current fill levels. This sits above the native putaway layer, which will still be used for
directing actual stock movements.

#### 2.8.2 Product Assignment Database and Reports

Custom implementation required: A product-to-slot assignment database will be maintained in the
custom app, linked to the Warehouse Slot master. Standard reports will show the product
placement map, slot utilisation, and any unassigned or overflow items.

#### 2.8.3 Automated Refill Management and Daily Refill Reports

ERPNext baseline: Reorder levels on items can automatically trigger replenishment requests when
stock falls below threshold, providing a native replenishment backbone.

Custom implementation required: A scheduled daily job will evaluate stock levels against minimum
thresholds, identify slots approaching empty, and generate a structured daily refill report. The report
will show what needs to be refilled, from which source warehouse, and with what priority. This
report will be emailed or made available on the dashboard each morning.

### 2.9 Task Management

ERPNext baseline: Task, to-do, and auto-assignment rules are native. Project-linked tasks are also
part of the standard system.

Custom implementation required: The requirement covers a cross-functional task fabric spanning
delivery, customer calls, beat plans, back-office coordination, HR, accounts, and sales. Custom
screens will be created for domain-specific task types, particularly Beat Plan, Customer Call Activity,
and Back-Office Task, linked to customers, employees, territories, and transactions as appropriate. A
unified task dashboard will provide a role-aware view of open tasks across these domains.

### 2.10 CRM

ERPNext baseline: ERPNext core includes Lead, Opportunity, Customer master, Appointment, and
CRM reporting. This is a functional baseline for a distribution CRM.

Recommended approach: For a modern, full-featured CRM experience, including pipeline views,
activity timelines, email integration, and a clean sales workspace, Frappe CRM (the official
companion CRM app from the same ecosystem) is recommended over extending ERPNext core CRM
alone. Frappe CRM is purpose-built, actively maintained by the same team, and integrates cleanly
with ERPNext master data. The implementation will include Frappe CRM setup and configuration as
part of the CRM module scope.

### 2.11 Service Management

ERPNext baseline: ERPNext core includes a support ticket screen with SLA handling, priorities, email
thread history, and auto-assignment. This is a direct fit for basic ticketing.

Recommended approach: Similar to CRM, Frappe Helpdesk (the official companion helpdesk app) is
recommended for a more complete service desk experience with a customer-facing portal, agent
workspace, and richer SLA management. This will be evaluated during the initial setup phase and
adopted if it fits the operational model better than ERPNext’s built-in ticket screen.

### 2.12 Role-Based Access and Permissions

ERPNext baseline: This is one of ERPNext’s strongest native areas. Role-based permissions, user
permissions, field-level permissions, page and report permissions, role profiles, module access, and


login restrictions are all standard documented features. No custom development is needed for
standard access control. Custom permission filters (e.g., a zone manager seeing only their zone’s
records) will be implemented through framework-level hooks within the custom app where needed.

### 2.13 API Integration

ERPNext baseline: ERPNext auto-generates REST API endpoints for all data screens. Custom server-
side methods can be exposed as API endpoints. OAuth 2-based Connected Apps are documented for
secure third-party integration. This is a direct fit. Any third-party integration, such as payment
gateways, SMS providers, maps, or external data systems, will use these standard API surfaces.

## 3. Implementation Approach

### Phase 0 — Environment Setup and Baseline Configuration (Weeks 1–

### 2)

The project begins with provisioning a private ERPNext site on Frappe Cloud, giving a clean managed
environment with automatic backups, SSL, and version control from day one.

Activities in this phase:

- Provision private site on Frappe Cloud with the latest stable ERPNext version
- Configure company details, fiscal year, Chart of Accounts, cost centres, warehouses, and tax
    templates
- Set up base master data: item groups, customer groups, supplier groups, territories, sales
    persons, and user roles
- Configure standard payment terms, shipping rules, and print format templates
- Import or migrate current financial year data from the existing system, covering customer
    records, supplier records, item records, opening stock, and opening account balances. This
    will be done using ERPNext’s standard import tools (CSV/Excel) with a data-mapping exercise
    against the source system.
- Install and configure Frappe CRM and evaluate Frappe Helpdesk

### Phase 1 — Core Sales, Delivery, and Invoice Workflow (Weeks 3–7)

This is the highest-priority phase. The primary operational flow from Sales Order creation through to
delivery and invoice will be built, tested, and deployed first because everything else depends on it
running correctly. AI coding agents will be used extensively in this and all subsequent phases to
accelerate custom screen creation, boilerplate logic, and API scaffolding.

What will be delivered:

- Configured Sales Order screen with customer, product, delivery information, and pricing
    rules
- Custom server-side approval checks on Sales Order submission covering payment overdue,
    credit limit, pricing exceptions, and validation errors
- Workflow for human approval routing on Sales Order
- Custom Warehouse Token screen and token generation logic on Sales Order approval
- Real-time warehouse display board (large-screen kiosk page) showing token, Sales Order
    number, and product details
- Pick List to Delivery Note to Sales Invoice flow configuration
- Delivery Trip setup and configuration


- Custom FCFS delivery dispatcher and Delivery Task screen
- Delivery person PWA page for task view, status update, photo capture, signature,
    geolocation point capture, and cost entry
- Proof document upload checklist on Delivery Task
- Role configuration for warehouse staff, delivery persons, back-office coordinators, and the
    sales team

### Phase 2 — Finance, Expense, and Collections (Weeks 8–12)

What will be delivered:

- Custom Budget Allocation hierarchy (HO to zone to person)
- Custom Expense Voucher screen with zone linkage
- Configurable approval matrix resolver (zone plus amount slab resolves to approver)
- Workflow states for voucher approval lifecycle
- Server-side allocation consumption checks on voucher approval
- Budget utilisation dashboard and reports
- Automated collections scheduler: ageing-bucket evaluation, SMS and WhatsApp reminder
    dispatch via Twilio
- Dunning configuration for overdue invoice management

### Phase 3 — Warehouse Management and Refill (Weeks 13–15)

What will be delivered:

- Custom Warehouse Slot master with dimensions, compatible items, and capacity
- Product assignment database and slot-occupancy reports
- Putaway Rule configuration for directed stock receipts
- Daily refill report scheduler and output
- Warehouse layout view or structured slot map report

### Phase 4 — Task Management, Targets, Incentives, and Remaining

### Modules (Weeks 16–18)

What will be delivered:

- Custom Beat Plan and Customer Call Activity screens
- Cross-functional task dashboard with role-aware views
- Back-office coordinator task view
- Incentive calculation module linked to sales target achievement
- Target vs. actual reporting for sales persons and territories
- CRM full configuration (Frappe CRM)
- Service desk configuration (Frappe Helpdesk or ERPNext ticket screen, based on Phase 0
    evaluation)
- Monthly physical file submission tracker
- Final permission matrix review and hardening


## 4. Tech Stack

```
Layer Technology Rationale
```
```
ERP Platform ERPNext (latest stable) Proven open-source distribution ERP with strong
accounting, stock, sales, and permissions baseline
```
```
Application
Framework
```
```
Frappe Framework Powers ERPNext; provides screens, hooks,
workflows, REST APIs, realtime sockets, scheduler,
and desk UI
```
```
CRM Frappe CRM Official companion CRM app; purpose-built,
integrates with ERPNext master data
```
```
Service Desk Frappe Helpdesk Official companion helpdesk app; to be evaluated
in Phase 0
```
```
Custom App Custom Frappe App
(versioned)
```
```
All custom screens, controllers, pages, hooks, and
schedulers live in a single versioned custom app,
cleanly separated from ERPNext core
```
```
Database MariaDB Standard ERPNext database backend
```
```
Real-time Frappe Realtime
(Socket.IO)
```
```
Powers the warehouse display board and live
status updates
```
```
Mobile / Field UX Mobile-responsive
Frappe pages
```
```
No native app; all field workflows (delivery proof,
warehouse scan, beat plan) run on any
smartphone browser. PWA packaging can allow
home-screen installation and a near-app
experience. A native mobile app will be considered
in a future phase only if offline-first or continuous
background GPS becomes a hard requirement.
```
```
SMS HTTP API SMS Gateway
(configurable)
```
```
ERPNext supports any HTTP-based SMS provider
via SMS Settings
```
```
WhatsApp Twilio + WhatsApp
Business API
```
```
Officially documented ERPNext integration path
```
```
Payments Razorpay (primary) /
others as needed
```
```
Officially documented gateway integration
```
```
Hosting Frappe Cloud — Private
Site or Private Server
```
```
Managed hosting, automatic backups, SSL, one-
click updates
```

```
Layer Technology Rationale
```
```
Source Control Git (private repository) Custom app versioned in Git; deployments
managed through Frappe Cloud
```
## 5. Resources

A team of 4 to 5 professionals will handle end-to-end implementation, covering functional
configuration, backend and frontend development, quality assurance, and project management.

## 6. Timeline

```
Phase Description Duration Cumulative
```
```
Phase 0 Environment setup, configuration,
master data, migration
```
```
2 weeks Week 2
```
```
Phase 1 Core sales, delivery, invoice, token,
and proof workflow
```
```
5 weeks Week 7
```
```
Phase 2 Finance, expense vouchers, budget
allocation, collections
```
```
5 weeks Week 12
```
```
Phase 3 Warehouse management and refill 3 weeks Week 15
```
```
Phase 4 Task management, targets,
incentives, CRM, service desk
```
```
3 weeks Week 18
```
Total estimated duration: approximately 4.5 months from project kick-off to completion of all
modules. Each phase will be deployed to production upon completion, allowing the team to begin
using live functionality progressively rather than waiting for a single go-live event. This approach also
surfaces any operational feedback early, keeping subsequent phases aligned with real usage. The
timeline accounts for extensive use of AI coding agents throughout development, which significantly
accelerates custom screen scaffolding, boilerplate logic, report generation, and API integration work.
Delays in master data readiness or scope changes introduced mid-phase will be assessed and
communicated with revised estimates.

## 7. Deployment and Cloud

### Frappe Cloud — Hosting Options

Frappe Cloud is the managed hosting platform maintained by the same team that builds ERPNext
and Frappe. It is the most reliable and lowest-maintenance hosting choice for this implementation
because infrastructure, upgrades, and patches are all handled by the organisation that builds the
software itself.


Frappe Cloud offers two hosting models: Sites and Private Servers. Both are valid options for this
project, with different tradeoffs on cost, isolation, and flexibility.

### Option A: Frappe Cloud — Private Site

A Private Site is a single ERPNext site hosted on Frappe Cloud’s shared infrastructure, but with the
ability to install custom apps. This is the lighter-weight and more affordable option, and it is well-
suited for this implementation provided the hosting environment supports the custom app
requirements.

What is included:

- Custom app installation support
- Daily automated backups with restore capability
- SSL certificate management
- Multi-region hosting options
- SSH access with audit logs
- Monitoring and alerts
- Easy upgrades and restores
- Offsite backups

Pricing: Private Site plans start from ₹ 2050 / month on Frappe Cloud, with the actual cost depending
on compute resources allocated to the site. Exact pricing for a production-grade site with adequate
compute should be confirmed at frappecloud.com based on the chosen resource tier at the time of
provisioning.

Considerations: Private Sites share underlying server infrastructure with other Frappe Cloud
customers. For most distribution ERP workloads this is perfectly adequate. If performance
predictability or complete resource isolation becomes a requirement as usage grows, upgrading to a
Private Server is a straightforward migration path.

### Option B: Frappe Cloud — Private Server

A Private Server gives a full dedicated virtual machine to host the ERPNext site, custom app, and all
associated services. This is the recommended option for a production distribution ERP with real-time
workloads (token board, delivery tracking), scheduled jobs, and concurrent warehouse and field
users.

What is included, in addition to everything in the Site plan:

- Dedicated server resources (not shared with other tenants)
- Better performance isolation and predictability
- Server analytics and resource utilisation alerts
- Expandable storage
- Autoscaling support (on AWS)
- Server snapshots
- One-click ERPNext version upgrades

Frappe Cloud offers Private Servers on three underlying cloud providers: AWS (recommended for
production workloads requiring high reliability and full feature support), DigitalOcean (consistent
performance for production in supported regions), and Hetzner (cost-effective, best suited for
development, staging, or non-critical environments). For a production ERP with India data residency
requirements, AWS Mumbai is the recommended choice.


#### Recommended Server Options (AWS Mumbai — Private Server)

```
Configuration vCPUs RAM Disk Monthly Price Best For
```
```
Starter 2
vCPUs
```
```
8 GB 50 GB ₹12,000 / mo Up to ~15 concurrent users,
initial rollout
```
```
Recommended 4
vCPUs
```
```
16 GB 100 GB ₹24,000 / mo 20 – 40 concurrent users,
standard production
```
```
Growth 4
vCPUs
```
```
32 GB 100 GB ₹32,000 / mo Higher transaction volume,
heavier reporting
```
```
Scale 8
vCPUs
```
```
32 GB 200 GB ₹48,000 / mo 50+ users, large data volume,
real-time workloads
```
The 4 vCPUs / 16 GB / 100 GB configuration at ₹24,000 per month is the recommended starting
point for a Private Server deployment. It comfortably handles the custom token board, delivery
PWA, scheduled jobs, and real-time socket workloads described in this proposal. Upgrading to a
larger server on Frappe Cloud is straightforward and does not require downtime or re-deployment.

### Recommended Path for Infomac IT Solutions

Starting with a Private Site is a reasonable choice if cost optimisation is the priority at launch. If real-
time performance, resource isolation, or predictable throughput under concurrent warehouse and
delivery usage is a concern from day one, beginning directly with a Private Server on AWS Mumbai is
the stronger choice and avoids a mid-project migration.


# Distribution ERP System

## Phase 1

### Sales Order Processing

Workflow:

Sales Order
→ Approval
→ Warehouse Token
→ Pick List
→ Delivery Note
→ Delivery Task
→ POD
→ Sales Invoice

Custom Doctypes:

- Warehouse Token
- Delivery Task

Custom Pages:

- Warehouse Display Board

Custom Logic:

- Credit Limit Check
- Overdue Payment Check
- Pricing Exception Check