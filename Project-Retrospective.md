# Wiki Page 8: Project Retrospective

*[← Academic-to-Product Bridge](./Academic-to-Product-Bridge) | [↑ Back to Wiki Home](./Home)*

---

## What I Would Do Differently

**I would define a shared naming convention before writing the first module.**

The most expensive class of bug in this project — measured not by how long it took to fix, but by how unnecessary it was — was the naming inconsistency category. Auth store fields named `firebaseUser` and `role` in one place, expected as `user` and `userRole` in another. Template content stored as `bodyEn` in Settings, expected as `messageEn` in the scheduler. These bugs were entirely preventable. A single session at the start of the project to define the naming conventions for all store fields, all Firestore document keys, and all component prop interfaces — and to document those conventions as a reference for every build phase — would have prevented multiple debugging sessions, each of which took an hour to diagnose what should have been caught immediately.

The lesson generalises: in a multi-phase, multi-module build, the interfaces between modules are the most fragile part of the system. Designing those interfaces explicitly, before implementation, and maintaining them as a reference throughout, is as important as designing the modules themselves.

**I would write a comprehensive test for each module immediately after building it, not weeks later.**

The testing phase happened after all twelve build phases were complete. At that point, any bug in Phase 2 existed in the context of a codebase that had grown significantly since Phase 2 was written. Diagnosing a bug in customer records required understanding how customer records interacted with authentication, routing, and state management — none of which existed yet when Phase 2 was written.

Testing each module immediately after it was built, in isolation, before moving to the next phase, would have caught integration bugs earlier (when they were simpler to diagnose) and produced a more reliable baseline to build subsequent phases on. The cost of delayed testing compounds.

**I would invest in a more structured component library at the start.**

By Phase 8 or 9, the repeated patterns were obvious: every list screen had the same search bar, the same empty state component, the same loading skeleton, the same card layout, the same Home Button. I built variations of these components multiple times — once per module — rather than once, properly parameterised, for the entire application.

The refactoring cost of abstracting these into a shared component library mid-build was high enough that I continued duplicating rather than consolidating. If I had identified the common patterns after Phase 2 or Phase 3 and extracted them into a shared library before continuing, the build would have been faster and more consistent for the remaining ten phases.

**I would plan the deployment process earlier.**

I treated deployment as the final step — something to figure out when the build was done. In practice, the Firebase project setup, the environment variable management, the Cloud Functions deployment dependencies, and the GitHub repository configuration each required problem-solving time that I had not budgeted for. None of it was technically difficult, but it was unfamiliar and sequential — you cannot deploy the Cloud Functions until the Firebase project is configured, and you cannot configure the Firebase project until you have navigated the billing setup, and so on.

Doing a dry run of the deployment process earlier — even on an empty project — would have front-loaded the learning and made the final deployment a repeated process rather than a first encounter.

---

## What I Am Most Proud Of

**The security architecture.**

The decision to implement RBAC at two independent, non-redundant enforcement layers — the React routing layer and the Firestore security rules layer — was the most consequential security decision in the project, and I think it was the right one. The property it produces is genuine defense-in-depth: no single failure point can expose sensitive data. A routing bug cannot bypass the database rules. An attempt to manipulate the client-side role claim cannot succeed because the rules evaluate the server-issued JWT, not anything the client supplies.

Getting this right required understanding both the threat model (what can an adversary do if they bypass the UI?) and the enforcement mechanism (how does Firestore evaluate the JWT claims?). The result is a system where the security guarantees are structural, not behavioural — they hold not because every component happens to do the right thing, but because the architecture makes the wrong thing impossible.

**The CNG Re-Testing Reminder System.**

This module is the one that solves the problem that no off-the-shelf tool would have solved at all. The combination of the scheduled Cloud Function, the escalating reminder milestone logic, the WhatsApp dispatch integration, the owner notification, and the re-test recording cycle that resets the next reminder — all of it working together as a coherent, automated lifecycle — is the feature I would point to as the clearest evidence that this was a product built with deep understanding of the business's actual needs, not a generic template with the business's name on it.

A CNG cylinder has a 15-year lifespan with re-testing required every three years. The reminder system handles the full 15-year lifecycle for every customer automatically, from the day of installation. The business does not have to think about it. That is what good automation looks like.

**Shipping it.**

This is not a self-congratulatory point. It is a recognition of a specific fact: most software projects that begin with ambition and detailed documentation do not ship. They stall in the gap between "almost ready" and "actually used by real people." SGA Software crossed that gap. It is deployed. It is live. The client is using it. That transition — from a working prototype on localhost to a production deployment serving a real business — required a different kind of effort than writing the features. It required pushing through the messy, unglamorous work of debugging deployment failures and environment mismatches, and not stopping until the thing was genuinely done.

Shipping is its own skill. I am glad to have exercised it.

---

## What This Project Revealed About How I Think and Work

**I am a systems thinker first.**

Every decision I made with confidence in this project was a systems-level decision: how should the data model be structured? What are the access control boundaries? How should the user's mental model of the application match the application's actual structure? These are questions about the whole before the parts.

The decisions I made with less confidence were the implementation-level decisions: which specific Zod validator for this edge case, which specific Tailwind class for this spacing. Those are decisions that can be made adequately without deep expertise; the systems decisions require a clarity of model that either you have or you don't.

This is a useful thing to know about yourself. It tells you where to put your energy, what to develop further, and what to delegate or defer.

**I am most effective when I understand the why completely.**

Every phase of this build began with a requirements summary — me reading the PRD sections and narrating my understanding of the intent back before any implementation began. This was not a formality. It was the step that consistently produced the most accurate implementations and the fewest misunderstandings.

When I understood what a feature was for — not just what it should do, but why it existed, what problem it was solving, what the user's mental model of it would be — the implementation was coherent from the start. When I tried to implement something without that clarity, the result was technically correct but behaviorally wrong. The invoice approval workflow's decision to delete (rather than reject-and-save) a rejected invoice is a good example: the correct behaviour came from understanding the Owner's mental model of the process ("a rejected invoice is a mistake, not a record") rather than from a technically complete spec.

**I am comfortable with ambiguity, as long as I can reason my way toward clarity.**

There were many moments in this project where the right answer was not immediately obvious. The Firestore data model for the re-test reminder cycle — how to structure the escalating milestones, where to store the next reminder date, how to handle the re-test cycle restart — was genuinely ambiguous when I first approached it. I did not find the right answer by researching it. I found it by reasoning through the requirements: what invariants must hold? What are the edge cases at the boundaries? What structure makes those invariants easiest to enforce?

That reasoning process — from ambiguous requirements to a principled design — is the skill I feel most confident in and most interested in developing further.

---

## The Business Impact Delivered to SGA

The most honest measure of this project is not the code quality, the architecture decisions, or the academic concepts it demonstrates. It is what Shree Ganesh Automobile can now do that it could not do before.

**Before SGA Software:**
- Customer records maintained across Excel, WhatsApp, and memory — unsearchable, inconsistent, incomplete
- No connection between customer records and invoices, or between invoices and inventory
- CNG re-testing reminders tracked manually, frequently missed
- Quotations sent as plain WhatsApp messages with no record-keeping and no standard format
- Stock levels tracked by physical counting with no alerts and no purchase history
- Inbound customer inquiries across three platforms (WhatsApp, Instagram, Facebook) managed in three separate apps
- No financial reporting — no way to know, in aggregate, whether the business was profitable on any given product line
- No access control — any device could access all business data

**After SGA Software:**
- Every customer's full profile — including their complete CNG installation record, re-test history, and reminder timeline — accessible in under three seconds from any device
- Invoices created and approved with automatic inventory deduction, PDF generation, and payment tracking
- CNG re-testing reminders automated across the full 15-year lifecycle per customer, without any manual effort after the initial setup
- Quotations generated as branded PDFs with vehicle-specific media, delivered directly via WhatsApp, with a permanent record of every quotation issued
- Stock levels monitored in real-time with colour-coded alerts and restock history
- Business messaging unified into a single inbox with private notes, follow-up scheduling, and template management
- Profit/loss reporting at the line-item level, making it possible to see which products generate margin and which are sold at a loss
- Role-based access control ensuring that Employees have exactly the access their role requires, and no more

None of these improvements required the client to change how they think about their business. They required building a system that understood how the business actually works and supported it without friction. That is the correct definition of a successful software product: not technically impressive to the person who built it, but genuinely useful to the person who uses it.

---

## 5. What Comes Next

Without revealing specific business plans, there are a set of natural extensions to what has been built that would increase the application's value significantly.

**External API activation.** The most immediate and highest-impact next step is activating the WhatsApp Business API, Instagram, and Facebook Messenger connections that are already fully built and deployed. The moment those APIs are active, the Unified Messaging module becomes live, the automated reminder dispatch to customers begins working end-to-end, and the follow-up automation starts reducing manual follow-up overhead. The infrastructure is complete. This is a business activation decision, not a technical one.

**The Accountant role.** The placeholder in the permission system exists for a reason. As the business grows and potentially brings on dedicated accounting support, a role with read access to financial data — invoices, payment reports, profit/loss — without write access to any operational data would serve a real need.

**Customer portal.** A lightweight customer-facing PWA — allowing customers to view their installation record, their re-test history, and their upcoming reminder dates — would turn a currently internal system into a customer-facing value-add. Customers who can see their own re-test timeline are more likely to act on reminders; customers who trust the business to track their safety obligations are more likely to return for related services.

**Notification expansion.** Firebase Cloud Messaging is configured for Owner and Employee devices. Extending push notifications to cover more events — invoice approval confirmations to the creating employee, re-stock reminders to the Owner when items drop below threshold, follow-up reminders at scheduled times — would reduce the cognitive overhead of monitoring the application for updates.

Every one of these is a natural extension of what exists. The architecture is modular enough that adding them does not require rethinking what is already built. The infrastructure is serverless enough that adding them does not require managing additional servers. The foundation was built to support the future, not just the present.

---

*This project was built by Yug Bangoriya*

*[← Academic-to-Product Bridge](./Academic-to-Product-Bridge) | [↑ Back to Wiki Home](./Home)*
