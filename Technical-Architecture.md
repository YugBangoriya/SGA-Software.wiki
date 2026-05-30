# Technical Architecture

*[← Project Overview](./Project-Overview) | [→ Next: CS Concepts in Practice](./CS-Concepts-in-Practice)*

---

## 1. Tech Stack Deep Dive

### Frontend

**React v19** is the foundation of the entire client-side application. I chose React because its component model maps naturally onto the modular feature structure of SGA Software — every module (Customer Records, Inventory, Invoices, Messaging) is a subtree of components that can be built, tested, and iterated on independently. React's hooks-based architecture made integrating the Zustand state stores clean and predictable across twelve distinct modules.

**Vite v8** is the build tool. When you're iterating rapidly across a large codebase, the difference between a build tool that takes six seconds and one that takes under a second is the difference between staying in flow and constantly losing it. Vite's native ES module approach and Hot Module Replacement made the development cycle fast. Its first-class PWA plugin integration was the deciding factor over Create React App, which required significant configuration overhead to produce a production-quality service worker.

**Tailwind CSS v3** handles all visual styling. I deliberately avoided writing a single line of custom CSS class definitions — every visual property in the application is expressed through Tailwind's utility classes combined with the CSS Custom Properties defined in `globals.css`. This approach has a specific advantage for a dark mode implementation: because all colour values are CSS variables that Tailwind reads from the DOM, toggling the `dark` class on the root element updates every colour in the entire application simultaneously, without any component-level logic.

**Zustand v5** manages all global application state. The application has eight distinct Zustand stores covering authentication, invoices, inventory, customers, messaging, quotations, car repository, and theme/language preferences. I chose Zustand over Redux because Redux's boilerplate-heavy architecture would have significantly increased the complexity of twelve modules without adding proportional value. Zustand's minimal API — create a store, call it anywhere, get or set state — suited the structure of this application well.

**React Hook Form v7 + Zod v4** handle all form management and validation. The combination is powerful: React Hook Form manages form state at the DOM level (avoiding unnecessary re-renders), while Zod provides schema-based runtime validation that validates exactly the shape and type of data before it ever reaches a Firestore write. Every form in the application — invoice creation, customer creation, inventory management, settings — has a Zod schema that defines what valid input looks like. When a schema fails, React Hook Form surfaces the error at the specific field level.

**@react-pdf/renderer v4** generates all invoice and quotation PDFs client-side. This was the most technically demanding frontend library in the stack. The invoice PDF is a complex multi-section document — business logo, header, itemised table, GST breakdown (conditional), payment section, terms and conditions — and `@react-pdf/renderer` renders React component trees to PDF using a custom layout engine that interprets a flexbox-like model. Building the invoice PDF required understanding the library's layout model in depth and translating the visual design system into it. I chose client-side PDF generation specifically to avoid any server dependency for a core business function — invoices can be generated and downloaded even if Cloud Functions are temporarily unavailable.

**react-i18next v17 + i18next v26** provide the full internationalisation layer for English and Gujarati. Translation strings are stored in JSON locale files under `src/locales/`, and every visible text string in the UI that isn't dynamically fetched from the database is passed through the `useTranslation` hook. Gujarati support was a non-negotiable client requirement — the Owner and Employees are more comfortable reading interface labels in their native language.

**Recharts v3** powers the Profit/Loss Report and other analytics visualisations. It was not in the original tech stack and was added when the reporting module was being built and it became clear that raw tables were insufficient for communicating margin trends across time periods.

---

### Backend & Database

**Cloud Firestore** is the primary database for all application data. I chose Firestore — a NoSQL document store — over a relational database (PostgreSQL, MySQL) for three reasons. First, the schema of CNG customer records is genuinely variable: the dynamic custom fields system means the customer document's shape is controlled at runtime by the SuperAdmin, not at design time. A relational schema would require ALTER TABLE operations and migration scripts for every new field; Firestore accepts new keys on any document without any configuration. Second, Firestore's real-time listeners power the live dashboard summary cards without any polling — the dashboard updates the moment any relevant document changes. Third, Firestore's security rules system allows me to enforce role-based access at the database layer independently of the React application, which is a genuine security requirement rather than an architectural preference.

**Firebase Authentication** manages all user identity. The most important architectural decision here was the use of custom JWT claims to carry the user's role. Firebase's default behaviour provides a user ID and email; custom claims allow arbitrary key-value pairs to be added to the token server-side. By setting `role: "owner"` as a custom claim via a Cloud Function — rather than storing the role only in a Firestore document — the role is available to Firestore security rules directly through `request.auth.token.role`. This means role checks happen at the database server level, not just at the React client level. A user who bypasses the React routing layer still hits a Firestore rule that rejects the request.

**Firebase Cloud Functions v2** (Node.js) handle all backend logic that either requires server authority or must run outside the client request/response cycle. This includes: setting custom claims when a user is created, the daily CNG reminder scan, WhatsApp message dispatch, Meta Graph API webhook processing, invoice backup operations, and writing certain audit log entries that must be server-authoritative. The v2 generation of Cloud Functions offers HTTP/2 multiplexing, better cold start times, and region configuration (asia-south1 for India proximity).

**Firebase Storage** stores all binary files: generated invoice PDFs, uploaded Docs Repository files, and the business logo. The business logo is uploaded once through the Business Info settings panel and referenced by URL in the invoice and quotation PDFs.

---

### External APIs

**Meta Cloud API (WhatsApp Business)** is the outbound channel for CNG re-testing reminder messages, invoice and quotation PDF delivery, and follow-up messages. The Cloud Function infrastructure for dispatching, handling delivery receipts, and managing message status is fully deployed. What is not yet active is the Phone Number ID and API access token, which require the client to register and activate their WhatsApp Business account on the Meta Developer platform — a decision that involves a recurring usage cost for business-initiated conversations.

**Meta Graph API (Instagram + Facebook Messenger)** is the inbound/outbound channel for the Unified Messaging inbox. Webhook handlers for receiving incoming messages from both platforms are deployed and registered. The live activation path requires Page Access Tokens and webhook verification secrets configured per the client's Meta Business account.

**Google Cloud Translation API** provides auto-translation for follow-up message drafts between English, Hindi, and Gujarati. The `translationService.js` file is implemented and wired into the messaging module's template composer. Activation requires a Google Cloud project API key.

---

## 2. Why This Stack

Every major technology choice was made against a specific alternative. Here is the reasoning behind the most consequential ones.

**Firebase over a custom backend:** Running a dedicated Express/Node server on a VPS or cloud VM for an application used by 2–10 people would introduce infrastructure overhead — server management, uptime monitoring, security patching, and a recurring fixed cost — without any proportional benefit. Firebase's serverless model means there is no server to manage, the infrastructure scales automatically, and the cost is usage-based (the entire application currently runs within Firebase's free tier limits, with the exception of the Mumbai-region Storage bucket which incurs a nominal charge). The trade-off is being dependent on Google's platform and its NoSQL data model. That trade-off is appropriate for this application's scale and operational requirements.

**Firestore over a relational database:** Covered in the Firestore section above. The key insight is that the data model for CNG customer records is not fixed — the dynamic custom fields requirement makes a relational schema impractical. Firestore's document model handles arbitrary key addition gracefully.

**Zustand over Redux:** Redux's architectural overhead (actions, reducers, selectors, middleware) is justified when the state management requirements are complex enough to benefit from the enforced structure. For SGA Software, where each module's state is relatively self-contained and the primary operations are Firestore reads/writes with loading and error states, Zustand's minimal API produces cleaner code with less indirection.

**PWA over native mobile app:** A native app would require either maintaining two codebases (iOS and Android) or using a cross-platform tool (React Native, Flutter) with its own complexity overhead. A PWA installed via the browser delivers a near-native experience on both Android and iOS, ships via the existing Firebase Hosting deployment pipeline (under 60 seconds), and requires no App Store review cycle. For an internal business tool used by a known set of users who can be instructed to install it once, a PWA is the right choice.

**Tailwind CSS over styled components or CSS modules:** Tailwind's utility-first approach trades the ability to write semantic class names for the ability to style everything without leaving the component file. For a design system that is fully token-driven (all colours and spacing values defined in `tokens.js`), this approach meant every component could be built and visually adjusted without touching a separate stylesheet.

---

## 3. System Architecture Overview

SGA Software is a three-tier application with no custom-managed server tier.

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT TIER                          │
│                                                             │
│   React PWA (Vite build, served from Firebase Hosting CDN)  │
│                                                             │
│   ┌──────────┐  ┌──────────┐  ┌────────────┐  ┌────────┐    │
│   │  React   │  │ Zustand  │  │  React     │  │  Vite  │    │
│   │ v19 UI   │  │  Stores  │  │ Router DOM │  │  PWA   │    │
│   └──────────┘  └──────────┘  └────────────┘  └────────┘    │
│                                                             │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS / Firebase SDK
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    FIREBASE TIER                            │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │  Firebase    │  │  Cloud       │  │  Firebase        │   │
│  │  Auth        │  │  Firestore   │  │  Storage         │   │
│  │  (JWT +      │  │  (14         │  │  (PDFs,          │   │
│  │  Custom      │  │  collections)│  │  Documents,      │   │
│  │  Claims)     │  │  + Security  │  │  Logo)           │   │
│  │              │  │  Rules       │  │                  │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │  Cloud       │  │  Firebase    │  │  Firebase        │   │
│  │  Functions   │  │  Hosting     │  │  Cloud           │   │
│  │  v2 (Node.js)│  │  (CDN /      │  │  Messaging       │   │
│  │  Business    │  │  HTTPS)      │  │  (Push Notif.)   │   │
│  │  Logic +     │  │              │  │                  │   │
│  │  Scheduler   │  │              │  │                  │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
│                                                             │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS (API calls)
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    EXTERNAL APIs                            │
│                                                             │
│   Meta Cloud API        Meta Graph API      Google Cloud    │
│   (WhatsApp Business)   (IG / FB Messenger) (Translation)   │
│   [Infrastructure       [Infrastructure     [Integrated;    │
│    deployed;             deployed;           pending key]   │
│    pending activation]   pending activation]                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Key architectural principles:**

**No single point of failure in the client.** The PWA's service worker caches the application shell. If the network is temporarily unavailable, the application loads. Read operations on cached Firestore data work offline. Write operations queue and sync when connectivity is restored.

**Security at two independent layers.** Every data access is checked twice: once at the React route level (does this role have access to this page?) and once at the Firestore rules level (does this role have permission to read or write this collection?). These two checks are independent — a bug in the React routing layer does not create a data exposure risk.

**Backend logic is server-authoritative where it matters.** The daily reminder scan, audit log writes for sensitive operations, and custom claim setting all run in Cloud Functions — not in the client. A client-side implementation of these would be bypassable; a server-side implementation is not.

---

## 4. Data Flow — From User Action to Data Persistence

### Example: Employee creates an invoice

1. **User interaction:** Employee fills the 5-step invoice wizard and taps Submit on the Review screen.
2. **Form validation:** React Hook Form runs the Zod schema against the form data. If any field is invalid, the submission is blocked and inline errors are displayed.
3. **Store action called:** The Submit handler calls `invoiceStore.createInvoice(invoiceData)`.
4. **Optimistic UI:** The store sets `isLoading: true`, triggering a loading state in the UI.
5. **Firestore write:** The store calls the Firestore SDK's `addDoc` with the validated invoice object. The invoice document is written with `status: "PENDING"` and the Employee's `uid` and role as `createdBy`.
6. **Firestore security rules evaluated (server-side):** Firestore evaluates whether `request.auth.token.role` permits a write to `/invoices`. Employees are permitted to write invoices with `status: "PENDING"` only.
7. **Audit log write:** A Cloud Function trigger (`onDocumentCreated`) fires, writes an audit log entry to `/auditLog` recording the creation event with the user ID, role, and invoice ID.
8. **Store state updated:** The `addDoc` promise resolves. The store sets `isLoading: false` and appends the new invoice to the local invoice list.
9. **Toast notification:** The UI displays a success toast: "Invoice submitted for approval."
10. **Owner notification:** A Cloud Function sends a push notification via Firebase Cloud Messaging to the Owner's device.

### Example: Owner approves an invoice

1. **User interaction:** Owner taps Approve on a PENDING invoice.
2. **Firestore transaction:** The store initiates a Firestore `runTransaction` — an atomic operation that reads the current invoice state, verifies it is still PENDING, updates the status to APPROVED, and deducts the invoiced item quantities from their respective inventory documents. All reads and writes happen atomically — if any step fails, none of them commit.
3. **Firestore security rules evaluated:** Rules verify `request.auth.token.role` is `owner` or `superadmin` before permitting the invoice status update.
4. **Inventory update:** The transaction atomically decrements the `quantity` field on each referenced inventory item document.
5. **Audit log write:** Cloud Function records the approval event.
6. **PDF available:** The invoice detail view now shows the PDF download button, which triggers client-side rendering by `@react-pdf/renderer`.

### Example: Dark mode toggle

1. **User taps toggle** in the settings bar.
2. **themeStore action:** `toggleTheme()` is called in the Zustand store.
3. **localStorage write (synchronous):** `sga_theme: "dark"` written to localStorage immediately — this is instant and requires no network.
4. **DOM class update:** `document.documentElement.classList.add("dark")` — Tailwind reads this class and CSS Custom Properties override to their dark mode values. Every colour in the application updates without a re-render.
5. **Firestore write (async, fire-and-forget):** `updateUserPreference("theme", "dark")` is called via dynamic import to prevent a circular dependency between `themeStore` and `authStore`. This persists the preference to Firestore so the same setting applies on a different device.

---

*[← Project Overview](./Project-Overview) | [→ Next: CS Concepts in Practice](./CS-Concepts-in-Practice)*
