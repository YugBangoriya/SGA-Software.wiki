# Project Overview

*[← Back to Wiki Home](./Home) | [→ Next: Technical Architecture](./Technical-Architecture)*

---

## 1. Shree Ganesh Automobile — Business Context

Shree Ganesh Automobile is a direct-to-consumer automotive business operating in Rajkot, Gujarat, India, specialising in the installation of CNG (Compressed Natural Gas) conversion kits for private and commercial vehicles. The business serves vehicle owners looking to reduce running costs by switching from petrol to CNG — a conversion that offers significant fuel savings and is increasingly common across India's automotive market.

The business model is straightforward but operationally dense. Customers arrive — through referrals, walk-ins, social media inquiries (Instagram, Facebook), or WhatsApp — and the Owner conducts an initial consultation to assess the vehicle, recommend a compatible CNG kit, and quote a price. If the customer proceeds, the team procures the required parts from their inventory (or orders them), schedules and completes the installation, generates an invoice, and follows up post-installation.

What makes CNG businesses distinct from general automobile workshops is the regulatory layer: every CNG cylinder must be re-tested by a certified authority every three years. If a vehicle's CNG certificate lapses, fuel stations are legally required to deny CNG filling. This creates an obligation — part business, part civic — for any CNG installer to track and remind their customers about re-testing deadlines. For a business with hundreds of installations across years, managing this manually is not viable.

The Owner is both the primary operator and the primary customer of this software. There are two to eight employees involved in day-to-day operations.

---

## 2. The Problem That Needed Solving

When I first mapped out how Shree Ganesh Automobile was actually running its day-to-day operations, the picture that emerged was one of fragmentation at every level.

Customer records existed in three places simultaneously: an Excel spreadsheet for some customers, WhatsApp conversation histories for others, and the Owner's memory for the rest. There was no standardised format for what information was captured. Vehicle registration numbers, CNG kit brands, installation dates — these were recorded inconsistently or not at all. There was no way to search for a customer by their vehicle number. There was no history of what had been installed where, or when.

Invoices were generated through legacy software that operated in isolation from everything else in the business. Invoice numbers were tracked manually by counting. There was no connection between the invoice and the customer's record, between the invoice and the inventory item being sold, or between the invoice and the payment status. PDFs were produced but could only be shared by printing or photographing the screen.

Inventory management did not formally exist. Stock levels were tracked through physical counting and informal notes. There were no low-stock alerts, no supplier history, no record of what price an item was purchased at versus what it was sold for. There was no way to know, at any given moment, whether a particular CNG kit model was in stock without physically checking the shelves.

Quotations were sent as manually typed WhatsApp messages with no standardisation, no branding, and no record of what had been quoted to whom. There was no way to review past quotations or use them as a reference.

CNG re-testing reminders were either handled by memory — which meant they were frequently missed — or through ad hoc WhatsApp messages when the Owner happened to remember.

Customer inquiries arriving through WhatsApp Business, Instagram DMs, and Facebook Messenger were managed across three separate apps with no unified view, no way to assign follow-up responsibilities, and no record of what had been discussed.

Every individual tool being used was functional in isolation. The problem was that none of them talked to each other, and the manual overhead of bridging them was absorbing hours of productive time every week — and creating compliance risk around the re-testing obligation.

The business did not need better tools. It needed one tool.

---

## 3. Why Custom Software Over Off-the-Shelf Solutions

This question deserved a real answer before a single feature was designed. The market has no shortage of small business management tools, CRM platforms, invoicing solutions, and inventory systems. Why build something from scratch?

The short answer is that the CNG installation business has a specific operational profile that no off-the-shelf product addresses. But the longer answer is more interesting.

**The data model is industry-specific.** A generic invoicing tool captures items and prices. It has no concept of a CNG kit brand, an emission category, a cylinder capacity, or an installation technician name. A CRM tool captures contact information. It has no concept of a vehicle registration number, a re-test date, or a reminder lifecycle tied to a regulatory timeline. The moment you start layering enough CNG-specific fields onto a generic tool, you are fighting the tool's assumptions at every turn.

**The workflow is cross-functional in ways generic tools don't accommodate.** The re-testing reminder system requires a connection between the customer record (installation date), the scheduling system (2yr 9mo trigger), and the messaging layer (WhatsApp delivery). No single off-the-shelf tool bridges these three without requiring a paid integration tier, manual webhook configuration, and ongoing maintenance of a connection that breaks on any platform update.

**Access control requirements are non-standard.** The Owner needed a system where Employees can create invoices but not approve them, view customers but not delete them, and access inventory counts but not manage inventory. This specific permission topology is not something most small business tools offer at the granularity required.

**The business needed ownership, not subscription dependency.** A custom PWA deployed on Firebase means the business is not dependent on a third-party product's pricing changes, feature removal decisions, or discontinuation. The infrastructure costs are minimal, predictable, and under the business's control.

**Cost over time.** Most tools that come close to covering these requirements are priced at ₹2,000–₹8,000 per month at the plan level that includes the required API integrations. The Firebase infrastructure cost for this custom application is under ₹10 per month in normal usage.

Custom software was not chosen because it was the harder or more impressive path. It was chosen because it was the right solution to the specific problem.

---

## 4. Feature Map — Every Module & Feature

### Phase 1 — Authentication & Access Control

| Feature | Description |
|---|---|
| Email/Password Login | Firebase Authentication with session management and descriptive error handling |
| Role-Based JWT Claims | Custom claims on Firebase ID tokens carry user role — evaluated server-side |
| Protected Routing | React routes guarded by role; unauthenticated and unauthorised requests redirect cleanly |
| Remote Session Invalidation | Owner can invalidate Employee sessions; SuperAdmin can invalidate all sessions |
| Account Block/Unblock | SuperAdmin can disable any account; blocked users cannot log in |
| Invoice Database Lock | SuperAdmin can lock the entire invoice database — all invoice screens display a locked banner; no reads or writes permitted |
| Dark Mode & Light Mode | Persisted per user via localStorage (for instant application) and Firestore (for cross-device sync) |
| English / Gujarati Toggle | i18next-powered language switching; persisted per user |
| Global Error Boundary | React ErrorBoundary wrapping all routes; prevents module-level crashes from blanking the entire application |

---

### Phase 2 — Customer Records

| Feature | Description |
|---|---|
| Customer Profile | Standard fields: name, phones, vehicle registration, make, model, year, emission category |
| CNG-Specific Fields | Kit brand, kit model, tank capacity, advancers, add-ons (multi-select with Owner-managed dropdown options) |
| Installation Details | Installation date, technician name |
| Dynamic Custom Fields | SuperAdmin can add new columns to customer records from Settings at any time |
| Real-Time Search & Filter | Search by name, phone, or vehicle registration number |
| Customer List View | Paginated, sorted, with empty state handling |
| Re-Test Date History | Full history of re-test dates per customer, with timestamps and who recorded them |
| Customer Deletion | Owner/SuperAdmin can delete records with confirmation dialog; deletion logged in audit trail |

---

### Phase 3 — Inventory Management

| Feature | Description |
|---|---|
| Live Stock Tracking | Three-tier colour indicators: Green (sufficient) / Amber (low) / Red (critical) |
| Selling Price per Item | Selling price stored alongside purchase price; auto-fills invoice creation step |
| Restock History | Subcollection per item tracking every replenishment: date, quantity, price, supplier |
| Item Detail View | Full item profile with all restock history visible |
| Add / Replenish Inventory | Owner/SuperAdmin only; complete form with category, quantity, purchase price, selling price |
| Inventory Item Deletion | Owner/SuperAdmin can delete items individually or in bulk |
| Low Stock Alerts | Dashboard summary card; persistent banner on inventory list page |
| Inventory Categories | Owner-managed category labels via Settings |

---

### Phase 4 — Invoice Module

| Feature | Description |
|---|---|
| 5-Step Creation Wizard | Customer selection → Items (auto-priced) → Labour → Payment → Review |
| Discount Field | Discount between subtotal and payment; reflected in PDF when non-zero |
| Approval Workflow | Employee-created invoices are PENDING; Owner approves or rejects (rejection = deletion) |
| Automatic Inventory Deduction | Triggered on approval only; never on creation |
| Payment Methods | Cash, UPI, Card, Loan, EMI, Partial — each with appropriate follow-through fields |
| Invoice Naming | Date-based format: `INV-DD-MM-YYYY-XXX` |
| Return Invoice System | Full return workflow with dedicated `RETURN-INV-DD-MM-YYYY-XXX` numbering; inventory reinstated on approval |
| Invoice PDF | Full business branding: logo, GSTIN (conditional), itemised table, discount, GST breakdown, payment status, terms |
| Date Override | Manual date change flagged with amber highlight and "M" indicator |
| Pending Payments Dashboard | All open receivables with balance, payment method, and expected completion date |
| Invoice Deletion | Owner/SuperAdmin with confirmation; logged in audit trail |
| Smart Backup | SuperAdmin exports ZIP of PDFs; deletion skips invoices with pending payment status |
| Invoice DB Lock | Controlled by SuperAdmin; blocks all invoice access system-wide |

---

### Phase 5 — Quotation Module

| Feature | Description |
|---|---|
| Quotation Creation | Owner/SuperAdmin only; car selector with Car Repository integration |
| Car Repository Integration | Vehicle media links (Google Drive images, Instagram Reels) auto-pulled into quotation |
| Manual Car Entry | When model not in repository; auto-notifies SuperAdmin to update repository |
| Quotation PDF | Branded, with clickable social media links, Maps link, and car media links |
| WhatsApp Delivery | Direct PDF delivery to customer |
| Quotation Storage | Numbered, dated, permanently stored for Owner reference |

---

### Phase 6 — Car Repository

| Feature | Description |
|---|---|
| Hierarchical Structure | Car Company → Car Model → Media Links |
| Media per Model | Google Drive image link + multiple Instagram Reel links |
| Access Control | Write: SuperAdmin only; Browse: all roles |
| Quotation Integration | Car selector used directly in quotation creation |
| Messaging Quick-Send | Car model links accessible from chat view without navigating away |

---

### Phase 7 — Docs Repository

| Feature | Description |
|---|---|
| Document Upload | SuperAdmin + Owner via drag-and-drop; stored in Firebase Storage |
| Category Organisation | Configurable folder/category structure |
| File Preview | In-browser PDF and image preview |
| Messaging Integration | Docs panel accessible inline in Messaging chat view |
| Document Deletion | Owner/SuperAdmin with confirmation |

---

### Phase 8 — Unified Messaging

| Feature | Description |
|---|---|
| Unified Inbox | WhatsApp Business, Instagram DMs, and Facebook Messenger in one interface |
| Platform Tagging | Each conversation tagged with its source platform |
| Private Notes | Per-conversation private notes; Owner-only; never sent to customer |
| Follow-Up Scheduling | Schedule automated follow-up messages with date, time, and template selection |
| Follow-Up Log | Status overview of all scheduled and completed follow-ups |
| Template Manager | Create/edit/delete templates in English, Hindi, and Gujarati |
| Auto-Translation | Google Cloud Translation for follow-up message drafts (pending API key) |
| Desktop Three-Panel Layout | Conversation list / Chat view / Notes + Docs panel — all visible simultaneously on 1024px+ |
| Mobile Tabbed Layout | Single-screen view with tab switching between Chat, Notes, and Docs |
| API Status | External API infrastructure deployed; live activation pending client decision |

---

### Phase 9 — CNG Re-Testing Reminder System

| Feature | Description |
|---|---|
| Scheduled Cloud Function | Daily scan across all customer records |
| Escalating Reminders | Multiple reminder milestones before and at the 3-year deadline |
| WhatsApp Dispatch | Automated template message to customer's registered phone |
| Owner Notification | In-app notification when reminder is sent |
| Reminder Log | Full history of all reminders dispatched, with status and dates |
| Mark Retested Modal | Owner updates re-test date; next cycle scheduled automatically |
| Customer Reminder Timeline | Per-customer chronological view of all past and upcoming reminders |

---

### Phase 10 — Reporting & Analytics

| Feature | Description |
|---|---|
| Dashboard Home | Live summary cards: Pending Invoices, Low Stock, Upcoming Reminders, Pending Follow-Ups |
| Audit Log Viewer | Append-only action log; filterable by user, date, action type; SuperAdmin can delete entries |
| Profit/Loss Report | Per-invoice and per-period comparison; loss flagging; Recharts visualisations |
| Pending Invoices Summary | Aggregated open receivables by payment status |
| Customer Acquisition Pipeline | Timeline and volume view of new customer additions |
| Follow-Up Tracker | Status overview across all scheduled follow-up messages |

---

### Phase 11 — Settings & Administration

| Feature | Description |
|---|---|
| User Management (SuperAdmin) | Create, edit, block/unblock, reset password for all users |
| Invoice DB Controls (SuperAdmin) | Lock/unlock, backup, smart delete |
| Custom Fields Manager (SuperAdmin) | Add new customer record columns at any time |
| Business Info (Owner) | Logo, name, address, social links, Maps link |
| GST & Terms (Owner) | GSTIN (when blank, GST section hidden system-wide); invoice terms text |
| Dropdown Manager (Owner) | CNG kit brands, models, add-ons, and other configurable options |
| Follow-Up Templates (Owner) | Create, edit, delete message templates |
| Inventory Categories (Owner) | Add/manage category labels |
| Personal Preferences (All) | Theme, language, password change |

---

### Phase 12 — PWA

| Feature | Description |
|---|---|
| PWA Installation | "Add to Home Screen" via browser; Android and iOS supported |
| Offline Caching | Service worker caches application shell for offline read access |
| Push Notifications | Firebase Cloud Messaging for key events (pending approval, low stock, follow-up confirmations) |
| HTTPS Enforcement | All routes served over HTTPS via Firebase Hosting CDN |

---

## 5. Product Scope & Boundaries

**In scope — fully delivered:**
Every module and feature listed in Section 4 above.

**Designed and deployed, pending activation:**
- WhatsApp Business Cloud API — live messaging
- Meta Graph API — Instagram and Facebook Messenger live messaging
- Google Cloud Translation API — follow-up message auto-translation
All backend infrastructure, webhook handlers, and Cloud Functions for these integrations are deployed. Activation requires the client to subscribe to the respective paid API plans.

**Out of scope — not built:**
- Public-facing customer portal (customers do not interact with the software directly)
- Play Store or App Store native deployment

---

## 6. Who Uses This Software — User Roles & Personas

### The SuperAdmin — *System Administrator*
**Background:** The developer / technical administrator of the application.
**Typical usage:** Infrequent but high-impact. Manages user accounts, configures system settings, runs invoice database backups, and handles any escalated issues. Has full access to every corner of the system including controls that no other role can see.
**Defining characteristic:** Can lock the entire invoice database, block any user account, and delete audit log entries. The only role with access to system-level configuration.

---

### The Owner — *Primary Business Operator*
**Background:** The business owner who runs Shree Ganesh Automobile day-to-day.
**Typical usage:** Daily and extensive. Approves or rejects invoices created by employees, manages customer quotations, handles all inbound messaging across WhatsApp, Instagram, and Facebook, reviews reports, and configures business settings. The Owner is the operational centre of the system.
**Defining characteristic:** Full business-level access without system-level access. Can approve invoices and process payments, generate quotations, access all reports, and configure everything business-facing. Cannot manage user accounts or system controls.

---

### The Employee — *Shop Floor Staff*
**Background:** The mechanics, technicians, and counter staff at the workshop.
**Typical usage:** Task-focused and bounded. Creates invoices for walk-in or appointment customers (which then wait for Owner approval), views customer records when needed, and checks inventory. Has no access to messaging, quotations, financial reports, or settings.
**Defining characteristic:** Can initiate but not complete transactions. The approval workflow was specifically designed so that Employees can begin the invoicing process without being able to bypass financial controls.

---

### The Accountant — *Future Role*
**Background:** Not yet implemented.
**Planned usage:** Financial reporting access without operational access. Intended for a future state where the business brings on dedicated accounting support.

---

*[← Back to Wiki Home](./Home) | [→ Next: Technical Architecture](./Technical-Architecture)*
