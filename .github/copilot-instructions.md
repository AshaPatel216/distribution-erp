# Distribution ERP System

This project is a custom ERPNext v15 application.

Framework:
- ERPNext
- Frappe Framework
- MariaDB

Rules:

1. Never modify ERPNext core.
2. All customizations must remain inside distribution_erp app.
3. Prefer standard ERPNext doctypes before creating custom doctypes.
4. Use Workflow for approvals whenever possible.
5. Use Hooks, Server Scripts, Client Scripts, Custom Fields and Custom Doctypes.
6. Follow ERPNext naming conventions.
7. Generate migration-safe code.

Project Scope:

Sales
- Warehouse Token Management
- Warehouse Display Board
- Sales Approval Engine
- Incentive Management

Finance
- Expense Voucher
- Budget Allocation
- Approval Matrix
- Collection Management

Delivery
- Delivery Task
- FCFS Delivery Assignment
- POD Capture
- Geolocation Tracking

Warehouse
- Warehouse Slot
- Product Slot Assignment
- Refill Management

CRM
- Frappe CRM

Service
- Frappe Helpdesk

Always check:
docs/project_requirements.md
docs/module_mapping.md
before generating code.