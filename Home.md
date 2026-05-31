# SGA Software

### Custom Business Management Software for Shree Ganesh Automobile
**Built by Yug Bangoriya | Live at [sga-software.web.app](https://sga-software.web.app)**

---

This Wiki is the complete documentation suite for the SGA Software project — a twelve-module, role-controlled Progressive Web Application built for a real CNG kit installation business and shipped as a solo development project through prompt engineering.

It covers everything: the business problem, the full technical architecture, every CS concept that appeared in production code, a screen-by-screen demo guide, honest reflections on the build process, a direct mapping of coursework to product decisions, and a full retrospective.

If you're here for a specific thing, use the index below to go straight to it.

---

## Pages

---

### [1. Project Overview](./1. Project-Overview)

The starting point. Covers who Shree Ganesh Automobile is, what problem the software was built to solve, why custom software was the right answer over any off-the-shelf tool, a complete feature map of every module and every feature shipped, the full product scope and its boundaries, and detailed profiles of each user role — SuperAdmin, Owner, Employee — with their real use cases and permission boundaries.

**Read this if:** You want to understand what the software is, why it exists, and what it does in full.

---

### [2. Technical Architecture](./2. Technical-Architecture)

A deep-dive into every technology in the stack, with the reasoning behind each choice stated plainly against its alternatives. Covers the full system architecture (client tier, Firebase tier, external APIs) with a visual diagram, and three annotated data flow walkthroughs — how an invoice goes from employee submission to Owner approval and inventory deduction, how dark mode preference syncs across devices without a flash, and how a user action moves from form validation through Firestore security rules to permanent storage.

**Read this if:** You want to understand how the system is architected, why Firebase over a custom backend, why Zustand over Redux, and how the data actually flows through the application.

---

### [3. CS Concepts in Practice](./3. CS-Concepts-in-Practice)

Seven computer science domains mapped directly to specific code-level decisions in SGA Software — not explained at a textbook level, but shown exactly where they appear in a real deployed product. Covers database design and normalisation trade-offs in the Firestore data model, the two-layer RBAC implementation and how JWT custom claims work in Firestore security rules, HCI principles behind every major UI decision, the networking model behind Firebase and the webhook architecture for messaging, software engineering principles in the modular codebase structure, OS scheduling concepts in the Cloud Functions reminder system, and DSA choices in search and state management.

**Read this if:** You want to see how academic CS concepts translate into real product decisions — not in theory, but in an actual codebase.

---

### [4. Feature Deep-Dive & Demo Guide](./4. Feature-Deep-Dive-and-Demo-Guide)

A complete screen-by-screen walkthrough of every feature in the application, written in place of a live demo. Covers every screen across all twelve modules — Login, Dashboard, Customer Records, Inventory, Invoice Wizard, Return Invoices, Pending Payments, Quotations, Car Repository, Docs Repository, Unified Messaging (both mobile and desktop layouts), CNG Reminder Log, Profit/Loss Report, Audit Log, User Management, and Settings. Each screen entry covers its purpose, every interactive element, which roles can access it, and specific screenshot guidance for what to capture and why.

**Read this if:** You want to see exactly what the application looks like and does, screen by screen.

---

### [5. The Build Process — Reflections](./5. The-Build-Process-Reflections)

The most personal page in the Wiki. A first-person account of how SGA Software was actually built — what prompt engineering at this scale genuinely required, what it didn't require, and what that reveals about where software development is heading. Covers the new era of building, what the CS and Entrepreneurship combination produces that neither discipline produces alone, why execution over planning is a principled position and not recklessness, and a direct argument about AI, the future of builders, and why the people who will be most capable with AI are the ones who bring judgment the AI cannot supply.

**Read this if:** You want to understand the thinking behind how this was built, not just what was built.

---

### [6. Challenges & Problem Solving](./6. Challenges-and-Problem-Solving)

Eight real bugs documented from the testing phase and post-deployment period — each with the exact symptom observed, the root cause identified through reasoning (not guessing), the specific fix applied, and the generalised lesson each bug produced. Covers an auth hook mismatch that produced five simultaneous symptoms from one root cause, a silent Firestore query drop that made documents disappear with no error, a store field name inconsistency that rendered entire permission checks always false, a route mismatch that resolved a creation path as a lookup, a data contract violation that caused messages to send with empty content, a missing RBAC entry that made a fully built screen unreachable through normal navigation, and a dark mode race condition that reset user preferences silently on every session.

**Read this if:** You want to see what real debugging looks like — the reasoning process, the root causes, and what they teach about building systems that hold up.

---

### [7. Academic-to-Product Bridge](./7. Academic-to-Product-Bridge)

A direct mapping of every relevant completed course to the specific features, decisions, and implementations it produced in SGA Software. Covers fourteen courses across Computer Science, Mathematics, Supply Chain, Entrepreneurship, and Ethics — each mapped with the specificity the relationship deserves. DBMS maps to the 14-collection data model, normalisation trade-offs, the Firestore transaction in the invoice approval workflow, and the append-only audit log. Cyber Security maps to the two-layer RBAC implementation and JWT claim enforcement. Networks maps to the webhook architecture and TLS in transit. HCI maps to specific UI decisions traceable to Nielsen's heuristics. And more.

**Read this if:** You want to see how academic foundations translate into product decisions — or if you want evidence that a CS degree and the software that came out of it are actually connected.

---

### [8. Project Retrospective](./8. Project-Retrospective)

The final page. Written after shipping, after testing, after the client started using the product every day. Covers four things honestly: what I would do differently if I started this project again (and why those changes matter architecturally, not just practically), what I am most proud of and the reasoning behind those choices, what this project revealed about how I think and work as a builder, and what comes next for the product — the natural extensions that the architecture was deliberately built to support. Ends with a direct accounting of the business impact delivered: what Shree Ganesh Automobile could not do before, and what it can do now.

**Read this if:** You want the full picture — the learnings, the honest self-assessment, and what a shipped product actually delivered to the people it was built for.

---

*Built by Yug Bangoriya · 2026 · [sga-software.web.app](https://sga-software.web.app)*
