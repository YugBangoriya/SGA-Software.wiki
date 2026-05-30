# CS Concepts in Practice

*[← Technical Architecture](./Technical-Architecture) | [→ Next: Feature Deep-Dive & Demo Guide](./Feature-Deep-Dive-and-Demo-Guide)*

---

## 1. Database Design

### The Fundamentals

In a relational database, data is organised into tables with defined columns, and relationships between tables are expressed through primary and foreign keys. Normalisation is the process of structuring a database to reduce redundancy and ensure that each piece of data is stored in exactly one place — so that updating it once updates it everywhere. The classic normal forms (1NF, 2NF, 3NF, BCNF) progressively eliminate different categories of dependency anomaly.

Firestore is not a relational database — it is a NoSQL document store. But the principles of relational design don't disappear when you work with NoSQL; they shift. The questions about where to store data, how to reference data across collections, and when to denormalise for performance are exactly the same questions. Only the mechanism for enforcing the answers changes.

### The SGA Data Model — 14 Collections

| Collection | Purpose | Key Fields |
|---|---|---|
| `/users` | User accounts and preferences | `uid`, `name`, `email`, `role`, `isActive`, `theme`, `language`, `fcmTokens` |
| `/customers` | All customer records | `name`, `phone`, `vehicleNo`, `vehicleModel`, `cngKitBrand`, `installationDate`, `retestDates[]`, `customFields{}` |
| `/inventory` | All inventory items | `itemName`, `category`, `quantity`, `purchasePrice`, `sellingPrice`, `lowStockThreshold` |
| `/inventory/{id}/restockHistory` | Per-item restock events (subcollection) | `date`, `quantityAdded`, `purchasePrice`, `vendorName` |
| `/invoices` | All invoice records | `invoiceNo`, `customerId`, `items[]`, `discount`, `paymentStatus`, `paymentMethod`, `status`, `isReturn` |
| `/quotations` | All quotations | `quotationNo`, `customerId`, `vehicleModel`, `items[]`, `carRepoLinks{}` |
| `/auditLog` | System-wide action log | `action`, `userId`, `userRole`, `targetId`, `timestamp`, `metadata{}` |
| `/carRepository` | Hierarchical vehicle data | `company`, `models[{name, driveLink, reelLinks[]}]` |
| `/docsRepository` | Document metadata | `fileName`, `fileUrl`, `category`, `uploadedBy`, `uploadedAt` |
| `/settings` | Business configuration | `gstNumber`, `businessName`, `businessAddress`, `socialLinks{}`, `terms` |
| `/followUpTemplates` | Message templates | `templateId`, `name`, `content`, `language`, `createdBy` |
| `/reminderLog` | CNG reminder lifecycle | `customerId`, `reminderType`, `sentAt`, `nextReminderDate` |
| `/systemConfig/main` | System control flags | `invoiceDbLocked`, `invoiceDbLockedBy`, `lockedAt` |
| `/conversations` | Messaging conversations | `platform`, `contactId`, `lastMessage`, `updatedAt`, `notes[]` |
| `/followUps` | Scheduled follow-up messages | `conversationId`, `scheduledDate`, `templateId`, `status` |

### Relationships — How Collections Reference Each Other

Firestore does not enforce foreign keys the way a relational database does — there is no JOIN operation, and referential integrity is not automatic. Instead, relationships are expressed through stored document IDs and resolved at query time by the application.

The primary references in SGA Software:

- `/invoices` → `/customers` via `customerId` — every invoice stores the customer's document ID
- `/invoices` → `/inventory` via `items[].inventoryId` — each line item in an invoice references an inventory document
- `/customers` → reminder lifecycle via `installationDate` and `retestDates[]` — the reminder Cloud Function reads these fields to compute when to trigger
- `/conversations` → `/followUps` via `conversationId` — follow-up records reference their originating conversation
- `/quotations` → `/carRepository` via `vehicleModel` lookup — the car selector resolves a model name to its repository entry at quotation creation time

### Normalisation Decisions Made

**Denormalisation in invoices — a deliberate choice.** When an invoice is approved, it stores the complete item name, selling price, and quantity for each line item — not just a reference to the inventory document ID. This is a conscious denormalisation: if the item is deleted from inventory or its selling price is updated in the future, the historical invoice must still reflect exactly what was sold at what price when the transaction occurred. Storing the snapshot at approval time is the correct design for financial records.

**Customer names in invoices — also denormalised.** The invoice document stores the customer's name directly, not only their `customerId`. This serves the same purpose: if a customer record is ever deleted, the invoice remains coherent as a historical financial record.

**Dynamic custom fields — a schema flexibility trade-off.** The `customFields` object on customer documents — a key-value map of arbitrary fields added by SuperAdmin — is intentionally unstructured. A relational database would require a migration for every new field. Firestore accepts new keys transparently. The trade-off is that Firestore cannot enforce what keys exist or what type their values must be; that validation responsibility falls on the application's Zod schemas and the custom fields configuration stored in `/settings`.

**The `retestDates` array — nested history vs. subcollection.** Re-test date history is stored as an array of objects on the customer document rather than as a subcollection. For a customer with up to five re-test cycles over fifteen years, the array never exceeds five entries — it is small enough to be embedded without creating a document size concern. Subcollections introduce additional query round-trips; the embedded array approach allows the full re-test history to be loaded in a single document read.

**The `restockHistory` subcollection — opposite decision, different reasoning.** Inventory restock history uses a subcollection instead of an embedded array. The reasoning is different: a busy inventory item might have dozens of restock events over months or years, and the application typically does not need this data when displaying the inventory list — only when viewing a specific item's detail page. A subcollection keeps the parent inventory document lean, and the history is fetched on-demand only when needed.

---

## 2. Cybersecurity — RBAC & Authentication

### What Role-Based Access Control Is

Role-Based Access Control (RBAC) is a security model in which permissions are assigned to roles rather than to individual users directly. A user is granted a role, and that role carries a defined set of permissions. When the user attempts an action, the system checks whether their role permits it — not whether that specific user has been individually granted access. RBAC scales cleanly: adding a new user means assigning them a role; changing what a role can do updates permissions for all users with that role simultaneously.

The principle of least privilege is RBAC's operating philosophy: every user should have access to exactly what they need to do their job, and nothing more.

### How RBAC Is Implemented in SGA Software

SGA Software implements RBAC at two independent, non-redundant layers.

**Layer 1 — React Application Routing.** The `ProtectedRoute` component wraps every authenticated route in the React Router configuration. When a user navigates to a URL, `ProtectedRoute` reads their role from the Zustand `authStore` and checks it against the `ROUTE_ACCESS` table in `src/lib/rbac.js`. If the role is not listed as having access to the requested route, the user is redirected to `/unauthorized`. Navigation elements (the bottom nav tabs on mobile and the sidebar on desktop) are also filtered by role — links that a role cannot access are not rendered at all, so users never see options they can't use.

**Layer 2 — Firestore Security Rules.** Independent of anything happening in the React application, Firestore evaluates a set of security rules on every database read and write request. These rules check `request.auth.token.role` — a value embedded in the JWT by the Firebase Auth server, not something the client can modify. Collection-specific rules define what each role can read, write, update, and delete. The invoice collection rules include an additional check against the `systemConfig/main` document — if `invoiceDbLocked` is true, all invoice operations are denied regardless of role.

The independence of these two layers is the critical security property. If a bug in the React routing layer allowed an Employee to reach a page they shouldn't, the Firestore rules would still reject any data request that exceeded their permissions. The database layer is the authoritative boundary.

### The Authentication Flow

1. User submits email and password on the login screen.
2. Firebase Authentication verifies the credentials. On failure, a descriptive error message is returned (invalid credentials, account disabled, etc.).
3. On success, Firebase issues a signed JWT (ID token) containing the user's UID, email, and — crucially — the custom role claim (`role: "owner"` or `"employee"` or `"superadmin"`).
4. The Firebase SDK stores this token in the browser's local storage and automatically refreshes it before expiry.
5. On every Firestore request, the SDK attaches the current token to the request header. Firestore's server-side rules evaluate the token's claims before processing the request.
6. The `authStore` fetches the user's Firestore profile document (`/users/{uid}`) and populates the React application with the user's name, role, theme preference, and language preference.
7. The application routes to the Dashboard.

Custom role claims are set exclusively by a Cloud Function triggered when a new user document is created in `/users`. This means the role cannot be changed by the client — only by an authenticated Cloud Function call made by the SuperAdmin through the user management interface.

### Data Protection Measures

**Encryption in transit:** All client-server communication uses HTTPS with TLS, enforced at the Firebase Hosting CDN level. The raw Firebase SDK calls use the Firebase Realtime Protocol over HTTPS. No data travels unencrypted.

**Encryption at rest:** All Firestore data, Firebase Storage files, and Firebase Auth user records are encrypted at rest by Google Cloud's managed AES-256 encryption. No additional configuration is required.

**API credentials:** All external API keys (WhatsApp, Meta Graph, Google Translation) are stored as server-side environment variables in Firebase Cloud Functions configuration. They are never included in client-side JavaScript bundles, never committed to version control, and never visible in network traffic.

**Audit log as a security primitive.** The `/auditLog` collection is append-only for all roles except SuperAdmin. Every significant action — invoice approval, user account changes, database lock events, invoice deletion — creates an audit log entry. This means the history of who did what and when is a recoverable record, not just an observable event.

---

## 3. Human-Computer Interaction & UI/UX Design

### Design Philosophy in Practice

The HCI course covered Nielsen's 10 Usability Heuristics — a foundational framework for evaluating interface quality. What was interesting about applying this to SGA Software was that several of these heuristics directly shaped specific design decisions, sometimes in non-obvious ways.

**Heuristic 1 — Visibility of System Status.** Every asynchronous operation in SGA Software provides visible feedback. Invoice submission shows a loading state on the Submit button. PDF generation shows a spinner. Firestore writes update the UI optimistically with a loading indicator. No action completes silently — if something is happening, the user sees it. If something fails, the user sees an error toast. This required building a consistent toast notification system and a disciplined approach to loading states across all eight Zustand stores.

**Heuristic 5 — Error Prevention.** The invoice creation wizard prevents errors before they occur rather than correcting them after. The selling price auto-fills from inventory — the employee doesn't have to type a price and potentially enter the wrong one. The Zod schema validates each step before allowing progression to the next. The approval workflow prevents an invoice from affecting inventory until a second person (the Owner) has reviewed it. These are all error prevention mechanisms, not error recovery mechanisms.

**Heuristic 7 — Flexibility and Efficiency of Use.** The three-panel desktop layout of the messaging module is a direct implementation of this heuristic: experienced users who use the messaging feature daily get the full context of conversation, notes, and documents visible simultaneously without any navigation. On mobile, the same functionality is accessible through tab switching. The more experienced the user, the more they can leverage the denser desktop layout.

### Mobile-First as a UX Requirement, Not a Technical Choice

Mobile-first was not a design trend decision for SGA Software — it was a genuine requirement derived from observing how the business actually operates. The Owner and Employees are at the shop counter or in the workshop. Their primary device is a phone. The desktop layout exists for administrative tasks at a desk; the mobile layout is where the product has to perform.

Every screen was designed for 360px first. The minimum touch target size of 44px × 44px — the standard for accessible touch interfaces — was enforced across all tappable elements. The bottom navigation bar was chosen specifically because it places the four most-used modules (Home, Customers, Invoices, Inventory) in the thumb-reachable zone at the bottom of the screen, not at the top where a single-handed reach requires shifting the grip.

### Colour Psychology in the Design System

The choice of Deep Burgundy (`#661F1F`) as the brand primary was an application of colour psychology to a business tool context. Burgundy communicates authority, precision, and maturity — qualities that are appropriate for a platform used to manage financial transactions and customer data. The deliberate departure from the blue palette dominant in business software creates a memorable, distinctive identity that reinforces the idea that this is a tool made specifically for this business.

The status colour system — green/amber/red for inventory stock levels, and a parallel set of hues for invoice status badges — applies the psychological convention of traffic light signalling to at-a-glance status recognition. An Owner scanning the inventory list can identify which items need attention without reading a single number.

---

## 4. Computer Networks & APIs

### How the Client Communicates with Firebase

The Firebase SDK is the client's primary communication layer with all backend services. Under the hood, the SDK communicates with Firebase over HTTPS using REST and WebSocket connections — the same application layer protocols studied in the Networks course.

**Firestore real-time listeners** use a persistent WebSocket connection. When a Firestore listener is active on a collection (for example, the invoice list), the client maintains an open connection to Firebase's Firestore servers. When a document in that collection changes — from any write, anywhere — the server pushes the update over the existing connection. This is how the dashboard summary cards update in real-time without the user refreshing the page.

**One-time reads** use HTTPS GET requests under the hood. When the application fetches a specific customer profile, it makes a single request to Firestore's REST endpoint and receives the document in the response.

**Cloud Functions HTTP endpoints** are invoked over HTTPS POST requests from the client. For example, the user management functions (creating a new user, resetting a password) are called as HTTPS callable functions — the SDK wraps the network request in a standardised format that includes the caller's authentication token.

### The Webhook Architecture for Messaging

A webhook is a server-to-server HTTP callback mechanism — rather than the client polling a remote server for new messages, the remote server (Meta's messaging platform) sends an HTTP POST request to a specified endpoint when a new event occurs. For the Unified Messaging module, the Cloud Functions deployment includes registered webhook handlers at specific HTTPS endpoints:

- `/whatsappWebhook` — receives incoming WhatsApp Business messages
- `/instagramWebhook` — receives incoming Instagram DMs
- `/facebookWebhook` — receives incoming Facebook Messenger messages

Each webhook handler verifies the request signature (to confirm it originates from Meta and not a spoofed source), parses the message payload, and writes a new entry to the `/conversations` collection in Firestore. This is a classic event-driven architecture pattern — the infrastructure for receiving and storing inbound messages is independent of the client and fully deployed.

### The CNG Reminder System as a Scheduled Process

The daily reminder Cloud Function is a server-side scheduled process — conceptually equivalent to a cron job on a Unix system, except running on Google's serverless infrastructure. The function is configured with a cron schedule expression that tells Firebase to invoke it once per day. When invoked, it executes a complete scan-and-dispatch cycle:

1. Reads all customer documents from Firestore
2. For each customer, computes the number of months since their most recent re-test or installation date
3. Identifies customers who are at any of the defined reminder milestones
4. Dispatches the appropriate WhatsApp message template for each milestone
5. Writes a record to `/reminderLog`
6. Sends an in-app notification to the Owner

This is a pure backend process — it has no dependency on any client being active. It runs on Google's servers, and the Owner only discovers it has run when they receive the push notification or check the Reminder Log.

---

## 5. Operating Systems — Scheduling & Concurrency

The Operating Systems course covered process scheduling — the mechanisms by which an OS decides which processes run, when, and for how long. The CNG reminder Cloud Function is a direct practical application of the scheduling concepts in that course, at a different abstraction level.

The reminder function is a scheduled process: it has a defined trigger (a cron expression), a defined execution duration, and a resource allocation managed by Firebase's infrastructure rather than a local OS kernel. The conceptual model is the same — a scheduler invokes the process at the specified time, allocates compute resources, runs the function to completion, and releases the resources. The difference is that the "OS" is Google's Cloud Functions runtime, the "resource allocation" is serverless auto-scaling, and the "process" is a Node.js function rather than a compiled binary.

The invoice approval workflow also touches on concurrency concepts. When the Owner approves an invoice, a Firestore `runTransaction` is used to atomically read the invoice status, update it to APPROVED, and decrement inventory quantities across multiple documents. Without the transaction, two concurrent approval operations could produce a race condition — both read inventory quantities simultaneously, both deduct them, and the final quantity is wrong. The transaction ensures that the read-modify-write sequence is atomic: no other write can interleave with it. This is exactly the critical section problem and its solution through mutual exclusion, studied in the context of OS scheduling.

---

## 6. Data Structures & Algorithms

### Efficient Search in Customer Records

The customer list implements real-time search across three fields: customer name, primary phone number, and vehicle registration number. The search algorithm is a client-side filter on the array of customer documents returned by Firestore. For a business with hundreds of customers, this array is loaded once (with Firestore's real-time listener keeping it current) and then filtered locally on every keystroke. The filter function iterates over the array with `Array.filter()` — linear time, O(n) — which is entirely appropriate for this scale.

Firestore also supports server-side indexed queries for more complex search requirements. An `arrayContains` query on a compound field or a `startsWith` pattern on a text field could push the filtering to the database layer for very large datasets. For SGA's scale, the client-side approach is sufficient and reduces the number of Firestore read operations.

### State as a Data Structure

The Zustand stores are, at their core, data structures. The `invoiceStore` maintains an array of invoice objects as its primary state. Every render that depends on the invoice list — the invoice list page, the pending invoices dashboard, the profit/loss report — derives its displayed data from this single array by filtering and sorting it. This is the principle of a single source of truth: derived views are computed from the authoritative state, not maintained as separate state copies.

The `themeStore` uses localStorage as a hash map — `localStorage.getItem("sga_theme")` is a key-value lookup, O(1), reading from the browser's internal storage implementation (which is typically a hash table or a B-tree structure depending on the browser engine).

---

*[← Technical Architecture](./Technical-Architecture) | [→ Next: Feature Deep-Dive & Demo Guide](./Feature-Deep-Dive-and-Demo-Guide)*
