# Project case studies

These case studies describe the original project features and link to independent browser demos. Each demo uses fictional records and requires no account.

## REVOCH CRM

Manage leads, supplier pricing, and quotations in one workspace.

I built a CRM that brings sales follow-up, requests for supplier pricing, and quotation status into one workflow.

**Original stack** Python, Flask, SQLite

**Design decision** Keep pricing and follow-up state close to the lead to reduce inconsistent handoffs.

**Try it** [Mark quote ready](https://vengadeshanv1-bit.github.io/#project/revoch-crm) using the first matching sample row. The source implementation uses a Flask backend and SQLite. This public walkthrough uses in-memory sample leads.

## VHENIX AI

Review how a multilingual Android assistant interprets reminders and daily requests.

I built a personal Android assistant with Tamil, Thanglish, and English conversation features, offline responses, reminders, and a PC companion connection.

**Original stack** Kotlin Multiplatform, Compose

**Design decision** Keep reminder intent visible for review before any device action.

**Try it** [Confirm sample intent](https://vengadeshanv1-bit.github.io/#project/vhenix-ai) using the first matching sample row. The Android source uses Kotlin and Compose. This demo illustrates prepared examples without speech recognition or device connections.

## Market Ultra Pro

Desktop quotation workspace for comparing supplier offers, calculating totals, and reviewing quote history.

Built the desktop flow for teams that need to review pricing history while preparing a new quotation. The walkthrough focuses on selecting an offer and carrying it forward into a draft.

**Original stack** Python, CustomTkinter, Flask, pandas

**Design decision** Keeping price history visible accelerates comparisons. A draft still needs fresh confirmation when lead times or terms change.

**Try it** [Select offer for draft](https://vengadeshanv1-bit.github.io/#project/market-ultra-pro) using the first matching sample row. The original combines a desktop interaction layer and supplementary provider adapters. This preview uses sample supplier offers and local state.

## LeadSphere Books

Accounting workspace for reviewing daily vouchers, ledger totals, and operating KPIs.

Built a daily accounting workspace that brings voucher review and ledger context into the same queue. The demo follows a reviewer checking an expense entry against the daily ledger before marking it reviewed.

**Original stack** Python, Flask, SQLite, JavaScript

**Design decision** The review step records a workflow decision. Posting and reconciliation require separate accounting controls.

**Try it** [Mark voucher reviewed](https://vengadeshanv1-bit.github.io/#project/leadsphere-books) using the first matching sample row. The original accounting workspace includes a Tally capture adapter. The public demo uses fictional vouchers and browser-only state.

## LeadSphere CRM

Sales workspace that connects lead assignment, quote preparation, callbacks, and pipeline review.

Built a CRM in which a lead becomes an actionable sales record with a stage, owner, and next step. The demo lets a reviewer pick a qualified lead and advance its quotation without losing context from the queue.

**Original stack** Python, Flask, SQLite, JavaScript

**Design decision** A shared record makes sales handoffs traceable. Quote approvals and customer communications remain distinct workflow steps.

**Try it** [Advance to quote review](https://vengadeshanv1-bit.github.io/#project/leadsphere-crm) using the first matching sample row. LeadSphere Books and LeadSphere Calls are related components. The public demo uses synthetic leads and local changes.

## Fireblade Workspace

Web workspace for customer enquiries, callback queues, product catalog review, and audit context.

Built a web interface that keeps enquiry queues and callback context visible to operations staff. The demo shows a reviewer opening a sample enquiry and marking it ready for the next handoff.

**Original stack** Next.js, React, TypeScript, FastAPI, SQL

**Design decision** A fast queue view can stay focused on operational status. Ownership and audit history remain available for investigation.

**Try it** [Mark ready for handoff](https://vengadeshanv1-bit.github.io/#project/fireblade-workspace) using the first matching sample row. The original Next.js and FastAPI components use backend services and schema migrations. The public preview uses example case records.

## LeadSphere Calls

Android companion for managing assigned callbacks and tracking follow-up progress.

Built a mobile companion that organizes callbacks into records with context and status. The browser demo models closing a callback task after a fictional conversation.

**Original stack** Kotlin, Android SDK, Gradle, Room

**Design decision** A queue can capture the next action with minimal data. Recording and device permissions are separate product decisions.

**Try it** [Complete callback](https://vengadeshanv1-bit.github.io/#project/leadsphere-calls) using the first matching sample row. This browser walkthrough represents the Android task flow using placeholder cases. It runs with browser-only state and zero device permissions.

## Operations Hub

A common entry point for operations tools covering stock, order forms, inventory movement, and visitor workflows.

Built a unified portal that gives teams one place to reach independent business tools and see their next tasks. The sample queue demonstrates triage across stock, order, and visitor modules.

**Original stack** Node.js, Next.js, React, Python, Flask

**Design decision** A shared entry point simplifies discovery. Independent modules can keep storage and access rules scoped to their workflow.

**Try it** [Acknowledge work item](https://vengadeshanv1-bit.github.io/#project/operations-hub) using the first matching sample row. The original portal combines independently served modules. The demo provides a synthetic shared queue and local-only walkthrough.

**Workflows in this suite** [Warehouse Stock Desk](https://vengadeshanv1-bit.github.io/#project/warehouse-stock-desk) · [Asset Movement Ledger](https://vengadeshanv1-bit.github.io/#project/asset-movement-ledger) · [Order Fulfilment Desk](https://vengadeshanv1-bit.github.io/#project/order-fulfilment-desk) · [Visitor Log Desk](https://vengadeshanv1-bit.github.io/#project/visitor-log-desk) · [Inbox Review Desk](https://vengadeshanv1-bit.github.io/#project/inbox-review-desk) · [Service Jobs Desk](https://vengadeshanv1-bit.github.io/#project/service-jobs-desk) · [Product Research Desk](https://vengadeshanv1-bit.github.io/#project/product-research-desk) · [Payment Follow-up Ledger](https://vengadeshanv1-bit.github.io/#project/payment-follow-up-ledger) · [Team Records Desk](https://vengadeshanv1-bit.github.io/#project/team-records-desk)

## Warehouse Stock Desk

Review stock counts by product and storage location before signing off a discrepancy.

Built a stock workspace around product lookup, bin-level counts, and a history of inventory movements. The walkthrough lets an operator verify a sample count while keeping the product and storage bin in view.

**Original stack** Python, Flask, SQLite, Streamlit

**Design decision** A location-level count identifies where a discrepancy originated. A stock adjustment can then be reviewed independently of the count itself.

**Try it** [Record count review](https://vengadeshanv1-bit.github.io/#project/warehouse-stock-desk) using the first matching sample row. This is the stock module of Operations Hub. The browser case uses fictional SKUs and bin counts.

## Asset Movement Ledger

Review equipment received for service, calibration, and dispatch.

Built an equipment movement register that captures inward and outward records, retains document context, and produces a spreadsheet report. The demo follows a desk operator checking an example movement entry before handoff.

**Original stack** Python, SQLite, HTML, JavaScript

**Design decision** Keeping movement as a ledger preserves the history of an individual item through intake, service, and dispatch.

**Try it** [Confirm movement](https://vengadeshanv1-bit.github.io/#project/asset-movement-ledger) using the first matching sample row. The source module includes attachment handling and Excel export. The browser example uses synthetic movement entries.

## Order Fulfilment Desk

Track an order from intake and approval through the dispatch handoff.

Built an order-form workflow with an inbox, order details, role-aware steps, and reporting. The demo shows a reviewer confirming a sample order is ready for a dispatch review.

**Original stack** Python, Flask, SQLite, openpyxl

**Design decision** A structured status is useful only when the next person can see which review is complete and which handoff remains.

**Try it** [Mark for dispatch review](https://vengadeshanv1-bit.github.io/#project/order-fulfilment-desk) using the first matching sample row. This Operations Hub module originally uses role-aware workflow rules. Public records and approvals are simulated.

## Visitor Log Desk

See open visits, their purpose, and their check-out status in one desk view.

Built a reception workspace that brings visit purpose, arrivals, departures, and duration into a daily log. The demo follows the final check-out step of an example visit.

**Original stack** Node.js, PostgreSQL, JavaScript, HTML

**Design decision** A useful reception log records the scope and timing of a visit while keeping unrelated personal information out of the queue.

**Try it** [Check out sample visit](https://vengadeshanv1-bit.github.io/#project/visitor-log-desk) using the first matching sample row. The original visitor module has database-backed sessions and logs. This browser case shows synthetic visit IDs only.

## Inbox Review Desk

Inspect example inbox records and decide what should be retained.

Built a mailbox review workflow that uses classification signals, dates, and attachment information to present candidates for human review. This preview focuses on preserving a sample record that may still be needed.

**Original stack** Python, Flask, JavaScript

**Design decision** Classification can help prioritize review. A deliberate retention decision is safer for records with attachments or ongoing work.

**Try it** [Flag to retain](https://vengadeshanv1-bit.github.io/#project/inbox-review-desk) using the first matching sample row. The original inbox module has provider integrations. The demo uses invented labels and performs no mailbox changes.

## Service Jobs Desk

Review technical service jobs and prepare the next estimate handoff.

Built a service operations workspace with job detail, estimates, product context, and report exports. The demo lets an operator review an open service job and prepare it for an estimate review.

**Original stack** Next.js, React, TypeScript, ExcelJS

**Design decision** Handling diagnosis and estimate review as separate steps helps keep technical findings available when a quote is prepared.

**Try it** [Queue estimate review](https://vengadeshanv1-bit.github.io/#project/service-jobs-desk) using the first matching sample row. The original service workspace includes document exports and communication adapters. This simulation uses local sample jobs.

## Product Research Desk

Check product specification claims against their evidence and confidence signals.

Built a product research module that normalizes candidate specifications into a common shape and tracks evidence and confidence. The browser case follows a reviewer checking a prepared specification claim.

**Original stack** Node.js, JavaScript, JSON

**Design decision** Showing where a specification came from helps reviewers resolve disagreements between two plausible candidate values.

**Try it** [Review evidence](https://vengadeshanv1-bit.github.io/#project/product-research-desk) using the first matching sample row. The source research module supports model-backed research providers. The case uses prepared synthetic evidence and no model calls.

## Payment Follow-up Ledger

Track follow-ups against example ledger entries and their due dates.

Built a payment log with follow-up records, a filterable ledger, and summary charts. The browser workflow shows how an admin can select an outstanding example record and queue a review.

**Original stack** HTML, CSS, JavaScript

**Design decision** A follow-up status is useful for coordination. It is separate from confirming whether money was actually received or sent.

**Try it** [Queue follow-up review](https://vengadeshanv1-bit.github.io/#project/payment-follow-up-ledger) using the first matching sample row. The original is a client-side operations module. This preview uses fictional references and amounts.

## Team Records Desk

Review administrative checklist items for example team records.

Built team record views with department filters, record editing, attachment context, and audit activity. The demo follows a basic records review using fictional team codes and checklist items.

**Original stack** HTML, CSS, JavaScript

**Design decision** Showing checklist status gives operators a clear next step without exposing the documents or personal details behind each record.

**Try it** [Complete sample review](https://vengadeshanv1-bit.github.io/#project/team-records-desk) using the first matching sample row. Grouped from related staff-record screens. The demo contains no applicant or personal records and makes no eligibility decisions.

## Price Finder

Document and spreadsheet lookup workflow that helps compare candidate price records for a product.

Built a lookup workflow that brings possible price matches together for review. The walkthrough shows how a user selects a candidate and flags its source for checking before reuse.

**Original stack** Python, PyMuPDF, openpyxl, Google Apps Script

**Design decision** A candidate match speeds discovery. A current quotation or verified supplier record is still needed for commitment.

**Try it** [Flag source for review](https://vengadeshanv1-bit.github.io/#project/price-finder) using the first matching sample row. The original includes document and Apps Script connectors. This preview uses fixed synthetic matches and browser-only state.

## Product Share Desk

Catalog search and share-pack review workspace for selecting product information and supporting materials.

Built a workflow for turning selected catalog items and materials into a reviewable package. The demo shows a reviewer selecting a synthetic product and adding it to a share pack.

**Original stack** Next.js, React, TypeScript, Python

**Design decision** Packaging materials as a review step gives the sender a chance to confirm relevance and access before delivery.

**Try it** [Add product to sample pack](https://vengadeshanv1-bit.github.io/#project/product-share-desk) using the first matching sample row. The original includes a backend and recipient workflow. This preview uses fictional catalog records and local pack state.

## Price Desk Cloud

Pricing and quotation workspace with a web interface, connector-aware views, and a worker-backed variant.

Built a browser workspace for assembling pricing inputs into quotations. This walkthrough focuses on reviewing an item price and carrying it into a quote-ready state.

**Original stack** Next.js, React, TypeScript, Drizzle ORM, Cloudflare Workers

**Design decision** A split web and worker architecture can isolate provider controls. The portfolio walkthrough keeps the pricing decision visible in browser state.

**Try it** [Mark price quote-ready](https://vengadeshanv1-bit.github.io/#project/price-desk-cloud) using the first matching sample row. The original source includes worker code, provider adapters, and schema migrations. This preview is a local simulation of the quotation flow.

## Price Request Desk

Price request intake queue paired with a local runtime of the pricing workspace.

Built a request intake flow for gathering the product, quantity, and follow-up needed by a pricing team. The demo covers the request lifecycle up to review.

**Original stack** Node.js, JavaScript, Next.js, TypeScript, Drizzle ORM

**Design decision** A compact request form keeps intake fast. Complex requests require a separate clarification step before a price is approved.

**Try it** [Send request to review](https://vengadeshanv1-bit.github.io/#project/price-request-desk) using the first matching sample row. The request server and the local Price Desk runtime share a project archive. This preview uses fictional request records and browser-only state.

## Catalog Review Studio

A catalog quality workflow for reviewing inconsistent units, duplicate rows, and incomplete product records.

Catalog inputs often describe the same part in several ways. The source organizes validation, normalization, and export as separate steps. This demo puts the original and standardized values side by side so a reviewer can check the result before marking a row reviewed.

**Original stack** Python, Flask, SQLite, JavaScript, OpenPyXL

**Design decision** Human review adds a step to preparation and gives the reviewer a chance to catch an incorrect merge or unit conversion before export.

**Try it** [Mark reviewed](https://vengadeshanv1-bit.github.io/#project/catalog-review-studio) using the first matching sample row. Based on the archived result-quality, normalization, and export components. This public workflow uses preloaded synthetic rows and local browser state.

## Supplier Quote Workbench

A procurement workbench for reviewing supplier quotes and staging purchasing decisions for approval.

A quote can look attractive until its lead time, quantity, and terms are compared. The source organizes procurement around request, quote, drafting, and approval steps. The public walkthrough starts with comparable sample quotes and lets a reviewer queue a selected option for internal review.

**Original stack** Python, FastAPI, SQLite, Pydantic, JavaScript

**Design decision** The approval step keeps a human responsible for supplier selection and makes the decision visible before anyone commits to a purchase.

**Try it** [Queue for review](https://vengadeshanv1-bit.github.io/#project/supplier-quote-workbench) using the first matching sample row. Based on the archived procurement engine’s quote, drafting, and approval components. The portfolio shows a self-contained, simulated approval step.

## Market Price Lens

A price benchmarking interface that makes quantity and currency context visible alongside a reference range.

A market range is easier to interpret when buyers can see the basis for comparison. The source separates a Python analysis backend from a TypeScript interface and includes a reusable price widget. The demo lets a reviewer triage three example price snapshots.

**Original stack** Python, FastAPI, SQLite, React, TypeScript, Vite

**Design decision** A range and a clearly stated quantity make variation visible. The reviewer can flag a snapshot when comparable units or context are missing.

**Try it** [Flag for review](https://vengadeshanv1-bit.github.io/#project/market-price-lens) using the first matching sample row. Based on the archived price analysis service, React interface, and widget. All ranges and item codes shown here are fictional.

## Scene Studio

A scene-based production tool for arranging timed storyboards and preparing render handoffs.

A video concept is easier to revise when timing, captions, and individual scenes can be reviewed in sequence. The source pairs a Python engine with a browser editor and renderer. The demo shows a short fictional launch storyboard and lets an editor approve a scene for handoff.

**Original stack** Python, Pillow, HTML, CSS, JavaScript, FFmpeg

**Design decision** Separating storyboard review from rendering makes timing and copy easier to revise before spending time on an export.

**Try it** [Approve scene](https://vengadeshanv1-bit.github.io/#project/scene-studio) using the first matching sample row. Based on the archived scene engine, browser renderer, and export logic. This public workflow simulates storyboard review in the browser.

## Storefront Lab

A storefront case study covering a browsable catalog, stock context, and the handoff from selection to checkout.

A storefront connects what shoppers see to the back-office records people maintain. The source contains catalog, cart, checkout, inventory, and administration components. The public demo isolates one shopper task: adding an item from a small fictional catalog to a sample cart.

**Original stack** PHP, SQL, HTML, CSS, JavaScript

**Design decision** The browser demo keeps checkout at the selection step. Recruiters can inspect the storefront workflow without connecting a payment provider or an inventory system.

**Try it** [Add to demo cart](https://vengadeshanv1-bit.github.io/#project/storefront-lab) using the first matching sample row. Based on the archived PHP storefront and admin modules. Products, prices, and cart state in this demonstration are synthetic.

## Product Showcase Collection

A collection of responsive page patterns for product listings, product detail pages, and campaign landing pages.

The source contains several brochure-style websites and product pages. This collection brings their reusable patterns into a single case study. A sample review queue covers how a product grid, specification page, and campaign hero handle different kinds of content.

**Original stack** HTML, CSS, JavaScript

**Design decision** Static pages keep publishing and loading simple. A structured review step helps editors catch issues with copy, images, and mobile layout before publishing.

**Try it** [Mark reviewed](https://vengadeshanv1-bit.github.io/#project/product-showcase-collection) using the first matching sample row. Based on the layout patterns in the archived static web pages. The public collection uses generic templates, fictional copy, and synthetic examples.

## Sentinel Event Review

A defensive triage dashboard for reviewing endpoint activity, health signals, and alert timelines.

Analysts need to see which events warrant attention and what context is available for each. The source separates a monitoring agent, an API, and a review interface. The public demo presents fictional events and lets a viewer mark a row reviewed in local browser state.

**Original stack** Python, FastAPI, SQLite, React, TypeScript

**Design decision** The browser example emphasizes the review interface and analyst judgment. It operates on static events so there are no connected devices or system actions.

**Try it** [Mark event reviewed](https://vengadeshanv1-bit.github.io/#project/sentinel-event-review) using the first matching sample row. Based on the archived defensive monitoring and event-review components. The public workflow displays fictional telemetry only.

## Document Evidence Lab

A document question-and-answer case study that puts proposed answers beside supporting evidence for review.

A search-assisted answer becomes more useful when a reviewer can check the supporting passage. This walkthrough recasts the source’s retrieval and evidence-review patterns around fictional equipment manuals. The reviewer checks whether each sample answer is supported by its cited excerpt.

**Original stack** Next.js, React, TypeScript, Python, SQLite

**Design decision** Showing supporting text beside an answer adds review effort and gives reviewers a direct way to catch unsupported conclusions before accepting them.

**Try it** [Approve evidence match](https://vengadeshanv1-bit.github.io/#project/document-evidence-lab) using the first matching sample row. Based on the archived document and evidence workflow. This is a simulated evaluation using invented manuals, questions, and excerpts.

## Export Reply Desk

Triage correspondence and prepare an export reply from one work queue.

I built a workspace for export correspondence with thread views, attachment context, and in-app replies.

**Original stack** JavaScript, Google Apps Script

**Design decision** Keep message review and draft approval explicit so sending can remain a deliberate step.

**Try it** [Prepare sample draft](https://vengadeshanv1-bit.github.io/#project/export-reply-desk) using the first matching sample row. The source version uses a mail service. The demo contains fictional subjects and runs without mailbox access.

## Lead Purchase Guard

Review lead purchase candidates against budget and duplicate checks.

I built a workflow for reviewing incoming lead purchase candidates, verifying recorded purchases, and preventing duplicate spend.

**Original stack** JavaScript, Google Apps Script, Google Sheets

**Design decision** Show the duplicate and budget evidence before letting a reviewer update the checklist.

**Try it** [Record review](https://vengadeshanv1-bit.github.io/#project/lead-purchase-guard) using the first matching sample row. This walkthrough uses prepared results and performs no marketplace or spreadsheet operations.

## Contact Validation Workbench

Find formatting issues and duplicate rows in a fictional contact list.

I built a dashboard for batch contact validation, deduplication, and CSV-ready review.

**Original stack** Python, Streamlit, pandas, SQLite

**Design decision** Separate list quality checks from delivery or personal-data enrichment.

**Try it** [Resolve sample row](https://vengadeshanv1-bit.github.io/#project/contact-validation-workbench) using the first matching sample row. The demo is limited to fictional review rows. It makes no lookups and sends no communications.

## Endpoint Response Lab

Review fictional assets and security events in a defensive incident queue.

I built an endpoint-protection prototype with device inventory, event monitoring, and health diagnostics. This public case study shows defensive review only.

**Original stack** Python, Tkinter, FastAPI, SQLite

**Design decision** Keep analyst acknowledgement distinct from device changes and remediation.

**Try it** [Acknowledge event](https://vengadeshanv1-bit.github.io/#project/endpoint-response-lab) using the first matching sample row. This public walkthrough uses synthetic events and cannot inspect or access a device.

## Repair Services Studio

Explore repair services and assemble a sample service request.

I built a responsive repair-service and shopping site with interactive 3D demonstrations, a product catalogue, and an enquiry flow.

**Original stack** Next.js, React, TypeScript, Three.js, Tailwind CSS

**Design decision** Make the required service information clear before handing an enquiry to a provider.

**Try it** [Draft service request](https://vengadeshanv1-bit.github.io/#project/repair-services-studio) using the first matching sample row. The source site includes 3D content. This portfolio walkthrough demonstrates the enquiry state only.

## React E-Commerce

Inspect a storefront catalogue and update a sample cart.

I built a React storefront frontend with category filtering, price sorting, product details, and shared cart state.

**Original stack** React, React Router, Context

**Design decision** Keep storefront browse and cart interactions available without a customer account.

**Try it** [Add sample item](https://vengadeshanv1-bit.github.io/#project/react-ecommerce) using the first matching sample row. This public walkthrough illustrates catalogue and cart state using fictional merchandise.
