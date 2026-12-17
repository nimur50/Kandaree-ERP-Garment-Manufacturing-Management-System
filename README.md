# Kandaree ERP – Garment Manufacturing Management System

Kandaree is a web-based ERP for the garment industry. It brings merchandising, planning, production, supply chain, inventory, Time & Action (T&A) and administration into one system, so teams can follow an order from booking through to production.

## Main Systems

- **System Manager** – users, groups and security setup
- **Order Tracking Management System** – merchandising, procurement, production and follow-up
- **Inventory Management System** – material and stock management

## Key Modules

### Merchandising
- Order booking, style details and PO upload
- Order breakdown (including set orders), pack creation and colour-wise order splitting
- Consumption, pre-costing, BOM generation and additional BOM entry
- Pre-budget summary, budget summary, material status and pending approvals

### Planning and Time & Action (T&A)
- Task definition, task function, task process and task checklist
- PO-wise follow-up

### Production and Sample Tracking
- Production update and manual entry for bulk CR
- In-house fabric work orders (merchandising and textile)
- Sample details and sample tracking transactions

### Supply Chain Management (SCM)
- **Yarn:** proforma invoice, price list, item allocation, purchase order and revised purchase order
- **General:** store and procurement requisitions, purchase allocation, purchase IOU, proforma invoice, purchase order and raw material plan
- **Services:** requisition, work order (with or without budget), acknowledgment and direct service invoice
- **Finished fabric:** procurement management

### Master Data (Static Info)
- Product categories, item segments, sample types and points of measurement
- Buyer-wise colour and sample type, own style and procurement team
- Entry status, page-wise status relation and user approval configuration

### Commercial & Accounts
- Making LC and SC
- Tracking LC to Shipment to BANK 
- All Accounts related work

### Admin Control and Security
- User information and group information
- Security information and security rules
- Approval configuration and user-wise issue status

## Business Workflow

```mermaid
flowchart LR
    A[Order Booking] --> B[Style & Costing]
    B --> C[BOM & Budget]
    C --> D[Procurement]
    D --> E[Inventory]
    E --> F[Production]
    A -.-> G[T&A Follow-up]
    G -.-> F
```

## Technology

- ASP.NET (web application)

## Screenshots

| Static Info | Order Info | Procurement |
|---|---|---|
| ![Static Info menu](static-info.jpg) | ![Order Info menu](order-info.jpg) | ![Procurement menu](procurement.jpg) |

## My Role

- **Business process analysis:** studying departmental workflows across the system
- **Gap analysis:** comparing current processes with system features and identifying what is missing
- **New requirement understanding:** gathering and clarifying new needs from users
- **User Acceptance Testing (UAT):** verifying that changes meet business needs
- **User support:** helping users resolve issues and use the system

---

*This repository is a project overview. It does not contain company source code or business data.*
