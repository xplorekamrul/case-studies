![Orrery Timepieces case study](./assets/hero.svg)

<sub>[← EduPlus](../07-eduplus/README.md) · [All case studies](../README.md) · Case study 08 of 12 · [Obokash →](../09-obokash/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# ⌚ Orrery Timepieces

> Luxury watch commerce with CMS-grade content and SEO-first catalogue pages

## 🎯 At a glance

| | |
|---|---|
| **Status** | Live demo |
| **Live** | https://orrery.thebangladeshstandard.com/ |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | Next.js · TypeScript · Prisma · MariaDB · Redis · S3 · Lexical |
| **Users** | Watch retailers, their customers, store admin |
| **Domain** | Luxury watch e-commerce storefront with CMS-grade catalogue content |
| **Core promise** | A storefront that feels luxury and loads fast, with catalogue content the retailer can edit like a CMS |
| **Case-study scope** | Sanitised engineering case study — architecture and decisions only, no client code or data |

---

## ⚠️ The problem

Watch sellers need a storefront that feels luxury and loads fast, with catalogue content they can edit like a CMS — without enterprise commerce complexity or cost.

### Why watch retail is a hard storefront problem

- **The product is the image.** A luxury watch is sold on detail and finish; heavy, poorly sized media makes pages feel cheap and load slowly at the same time.
- **Catalogue content changes constantly.** Models, collections and stories are edited by the retailer, so content must be CMS-editable without a developer in the loop.
- **Free-form editing destroys design.** Unstructured HTML pasted into product pages breaks layout, typography and SEO within months.
- **Discovery is search-led.** Customers arrive from search on product and category pages, so those pages must be SEO-first, not app-shell afterthoughts.
- **Enterprise commerce is overkill.** Full enterprise platforms bring cost and complexity a watch retailer does not need to sell a curated catalogue.

### Constraints that shape the design

- Luxury feel and page speed are both requirements; neither can be traded away for the other.
- Retailers edit content themselves, so the editing model must make breaking the design difficult.
- Media lives on S3 with Redis caching, keeping the application lean while images stay rich.
- Enquiries and orders, plus catalogue exports, are operational outputs the retailer relies on. Export scope: `[Md to confirm]`

---

## 👤 Users and personas

| Persona | Goal | Main frustrations today | What the system must give them |
|---|---|---|---|
| **Watch retailer** | Present a luxury catalogue and receive enquiries/orders | Slow generic storefronts, developer-dependent content changes, enterprise cost | CMS-grade editing, SEO-first catalogue pages, admin panel for products/content/enquiries |
| **Retailer's customer** | Discover a watch, trust its presentation, enquire or order | Slow image-heavy pages, thin product storytelling | Fast, rich product pages with clear storytelling |
| **Store admin** | Keep products, pages and media correct and current | Broken layouts from free HTML, media chaos, stale cached pages | Structured Lexical blocks, S3 media management, Redis-cached catalogue pages |

---

## 🛠️ What was built

### 🛍️ Storefront

- Watch catalogue with rich product storytelling
- SEO-first product/category pages
- Collection-based browsing so customers shop by line and story, not only by SKU
- Lean pages despite rich media: images are cached and sized with discipline instead of shipped raw

### ✍️ Admin/CMS

- Lexical rich-text editing for pages and products
- Media management on S3 with Redis caching
- Structured content blocks instead of free HTML, rendered by the theme (see ADR 0001)
- Admin panel for products, content and enquiries in one place

### 🧾 Operations

- PDF / XLSX exports for catalogue and orders [Md to confirm]
- Admin panel for products, content and enquiries
- Enquiry/order handling that starts from the catalogue page the customer was viewing
- Cached catalogue pages so retailer edits and customer traffic do not fight over the database

---

## 🎬 Use cases

### 1. Customer discovers a watch through search

- **Actor:** Retailer's customer
- **Precondition:** Product and category pages are published and indexable.
- **Flow:**
  1. Customer lands from search on a product or category page.
  2. Page loads fast with rich product storytelling and media.
  3. Customer explores the collection and related watches.
  4. Customer sends an enquiry or places an order from the catalogue context.
- **Edge cases:**
  - Product media is large — sized/cached delivery keeps the page feeling luxury without shipping originals.
  - Product was recently edited — cached pages must not serve stale catalogue content indefinitely. `[Md to confirm cache invalidation detail to publish]`
  - Customer arrives on a category with many watches — browsing stays fast through cached catalogue reads.

### 2. Retailer publishes a new watch

- **Actor:** Watch retailer / store admin
- **Precondition:** Admin access to the panel; product details and media ready.
- **Flow:**
  1. Admin creates the product in the admin panel.
  2. Storytelling content is composed with Lexical structured blocks.
  3. Media is uploaded and managed on S3.
  4. Product is placed in its collection and published to the SEO-first catalogue.
- **Edge cases:**
  - Editor pastes formatted content from elsewhere — structured blocks keep layout and typography coherent.
  - A desired layout has no block type yet — that is deliberate dev work, not an HTML workaround (ADR 0001).
  - Media upload is oversized — pipeline discipline sizes it for placement instead of slowing every page.

### 3. Admin edits a content page

- **Actor:** Store admin
- **Precondition:** Page exists in the CMS.
- **Flow:**
  1. Admin opens the page in the Lexical editor.
  2. Content is edited as typed blocks.
  3. Theme renders the blocks; design and SEO structure stay intact.
  4. Updated page is served through the cached catalogue/content path.
- **Edge cases:**
  - Edit would break heading structure — block model constrains it, protecting SEO.
  - Page references removed media — media management must surface the problem rather than render broken luxury imagery. `[Md to confirm behaviour to publish]`

### 4. Retailer handles an enquiry or order

- **Actor:** Watch retailer / store admin
- **Precondition:** Customer submitted an enquiry/order from the storefront.
- **Flow:**
  1. Enquiry/order appears in the admin panel with its product context.
  2. Retailer reviews and follows up with the customer.
  3. Catalogue/order information can be exported where supported. `[Md to confirm]`
- **Edge cases:**
  - Enquiry concerns a watch whose page has since changed — product context at enquiry time remains identifiable.
  - Export is requested for a large catalogue — PDF/XLSX generation must not degrade the storefront. `[Md to confirm]`

### 5. Retailer exports the catalogue

- **Actor:** Watch retailer
- **Precondition:** Catalogue is published in the admin panel. Export scope: `[Md to confirm]`
- **Flow:**
  1. Retailer requests a catalogue export from admin.
  2. System generates PDF or XLSX from current product/collection data.
  3. Retailer uses the file for sharing, print or offline selling.
- **Edge cases:**
  - Catalogue changes after export — the file is a snapshot; the live catalogue remains the truth.
  - Products lack media or story content — export surfaces gaps instead of silently producing a broken catalogue. `[Md to confirm]`

---

## 🏗️ Architecture

![Orrery Timepieces architecture](./assets/architecture.svg)

**Core flow:** Admin edits content → cached catalogue pages → customer enquiry/order → export/report

### Architecture layers

| Layer | Responsibility | Notes |
|---|---|---|
| **Storefront** | Catalogue, collection, product and content pages | Next.js + TypeScript; SEO-first pages, lean despite rich media |
| **Admin/CMS** | Products, pages, media and enquiries management | Lexical structured-block editing; one panel for operations |
| **Application / domain** | Catalogue and content rules, enquiry/order handling, export generation | Typed blocks rendered by the theme, never free HTML |
| **Persistence** | Products, collections, pages, media assets, enquiries, admin users | Prisma-modelled core on MariaDB |
| **Cache & media** | Redis caching for catalogue reads; S3 media storage | Speed and luxury imagery without a heavy application server |

---

## 🔄 Data flow, step by step

1. Admin creates or edits a product, collection or page in the admin panel.
2. Storytelling content is stored as structured Lexical blocks, not free HTML.
3. Media is uploaded to S3 and recorded as media assets tied to products/pages.
4. Published catalogue data is served to storefront pages through Redis-cached reads.
5. Customers discover product/category pages through search and browse collections.
6. A customer enquiry or order is captured with its product context.
7. Retailer reviews enquiries/orders in the same admin panel used for content.
8. Catalogue/order exports generate PDF/XLSX from current data where supported. `[Md to confirm]`
9. Subsequent edits flow through the same block, media and cache path, keeping design coherent over time.

---

## 🗂️ Key entities and data model

**Key entities:** Product · Collection · Page · MediaAsset · Enquiry · AdminUser

| Entity | Represents | Important relationships / invariants |
|---|---|---|
| **Product** | A watch in the catalogue, with storytelling content | Belongs to collections; content is structured blocks; page is SEO-first |
| **Collection** | A curated grouping/line of watches | Organises browsing and category discovery |
| **Page** | CMS-managed content page | Composed of typed Lexical blocks rendered by the theme |
| **MediaAsset** | An image/media item managed on S3 | Sized and cached for placement; referenced by products/pages |
| **Enquiry** | A customer enquiry/order originating from the catalogue | Carries product context for retailer follow-up |
| **AdminUser** | A retailer/admin account for the panel | Edits products, content and enquiries; no public customer account implied |

### Data-model invariants worth protecting

- No product or page content is stored as free HTML that can break layout or SEO structure.
- Cached catalogue reads never become a second source of truth over the database.
- Every enquiry remains traceable to the product context it came from.
- Media referenced by published pages resolves to managed S3 assets.

---

## ⚔️ Engineering conflicts — and how they were resolved

| Conflict | Resolution | Trade-off accepted |
|---|---|---|
| Luxury feel vs page speed | Media cached and sized at the edge of the app; pages stay lean. | Image pipeline discipline required. |
| CMS freedom vs design consistency | Structured Lexical blocks instead of free HTML. | Editors can't break layout; some layouts need new blocks. |

### Conflict 1: Luxury feel vs page speed

- **Options considered:**
  - Ship original high-resolution media everywhere — luxurious detail, slow pages that feel anything but luxury.
  - Compress aggressively and simplify pages — fast, but the boutique feel and product detail suffer.
  - Cache and size media at the edge of the app (S3 + Redis) with lean pages — rich imagery, disciplined delivery.
- **Resolution:** Media is cached and sized for placement; catalogue pages stay lean and SEO-first.
- **Trade-off accepted:** Image-pipeline discipline is required on every upload and placement.

### Conflict 2: CMS freedom vs design consistency

- **Options considered:**
  - Free HTML editing — total freedom, and design/SEO destroyed within months (ADR 0001 context).
  - Developer-only content changes — perfect consistency, retailer blocked on every catalogue update.
  - Structured Lexical blocks rendered by the theme — retailer edits freely inside a design that cannot be broken.
- **Resolution:** Typed content blocks for pages and products; new layouts mean new block types.
- **Trade-off accepted:** Editors can't break layout; some layouts need new blocks and therefore dev work.

### Related decision record

- [ADR 0001 — Structured content over free HTML](docs/adr/0001-structured-content-over-free-html.md) — typed content blocks rendered by the theme, so the site stays coherent.

---

## 🔐 Security

- **Admin boundary:** products, content, media and enquiries are managed through the admin panel; storefront visitors only see published catalogue content.
- **Structured content as a safety property:** typed blocks remove the free-HTML path that enables broken markup and injected content in pages.
- **Media handling:** uploads are managed assets on S3, referenced by the catalogue rather than hot-linked or pasted in.
- **Customer data:** enquiries/orders are retailer operational data; none appear in this case study.
- **Secrets handling:** credentials and connection details stay in environment configuration, never in the repository or case-study material. `[Md to confirm any additional controls to publish]`
- **Demo note:** the live link is a demo storefront; no private contact details are published in this document.

---

## 🧪 Testing

The highest-value test areas protect the catalogue, the editor and page performance:

- **Structured-block rendering:** every Lexical block type renders through the theme with layout and heading structure intact.
- **Catalogue correctness:** products appear in their collections and category pages exactly as published in admin.
- **Cache behaviour:** catalogue edits become visible to customers without stale pages persisting. `[Md to confirm invalidation approach to publish]`
- **Media pipeline:** uploaded media is stored on S3, sized for placement and referenced correctly by products/pages.
- **Enquiry flow:** an enquiry/order submitted from a product page arrives in admin with the right product context.
- **Export generation:** PDF/XLSX catalogue/order exports match current data. `[Md to confirm export scope]`
- **SEO surface:** product/category pages expose the intended metadata and structure.
- Test counts, coverage and CI details: `[Md to confirm]`

---

## 🚀 Deployment and operations

- **Status:** live demo at https://orrery.thebangladeshstandard.com/.
- **Role:** solo full-stack — architecture, build, deploy, operate.
- **Runtime shape:** Next.js application with Prisma over MariaDB, Redis caching and S3 media storage.
- **Operational concerns:** cache freshness after catalogue edits, media-pipeline discipline, admin access control, and export generation load.
- **Releases and backups:** `[Md to confirm deployment platform, release process and backup cadence to publish]`
- **Retailer operations:** day-to-day catalogue and content changes happen in the admin panel without deploys; new block types are the deliberate exception.

---

## 📈 Observability and failure handling

| Failure | Expected behaviour | Why it matters |
|---|---|---|
| Redis cache unavailable | Catalogue reads fall back to source data, slower but correct `[Md to confirm]` | Correctness outranks speed during an outage |
| Stale cached catalogue page | Edit visibility is bounded and checkable, not indefinite `[Md to confirm]` | Retailers must trust that publishing worked |
| Media asset missing or broken | Problem surfaces in admin instead of a broken luxury page `[Md to confirm]` | Imagery is the product presentation |
| Editor attempts layout-breaking content | Block model constrains it; theme rendering stays coherent | Design and SEO survive months of editing |
| Export generation fails | Explicit failure with retry; storefront unaffected `[Md to confirm]` | Operational output must not take down selling pages |

- **What to watch:** page load/LCP on product pages, cache hit behaviour, media delivery errors, enquiry submission failures. `[Md to confirm monitoring tooling to publish]`
- **Guiding rule:** degrade speed before correctness, and never degrade design coherence for editing freedom.

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics.

| Metric | Value |
|---|---|
| Products in catalogue | `[Md to confirm]` |
| Page load (LCP) | `[Md to confirm]` |
| Enquiries / month | `[Md to confirm]` |
| Collections published | `[Md to confirm]` |
| Catalogue exports / month | `[Md to confirm]` |

---

## 📸 Screenshots

Capture sanitised screens only: demo/test data, no real names, phone numbers, payments or credentials.

| Screen | File | Status |
|---|---|---|
| Storefront home | `screenshots/01.png` | To capture — sanitised, no real user data |
| Product page | `screenshots/02.png` | To capture — sanitised, no real user data |
| Admin CMS | `screenshots/03.png` | To capture — sanitised, no real user data |
| Catalogue export | `screenshots/04.png` | To capture — sanitised, no real user data |

### Screenshot checklist

- [ ] Storefront home showing luxury catalogue presentation
- [ ] Product page with rich storytelling and media
- [ ] Admin CMS showing Lexical structured-block editing
- [ ] Catalogue export output from demo data
- [ ] Confirm no real customer enquiries, credentials or private contact details are visible
- [ ] Use consistent width and crop browser chrome, per [screenshots/README.md](screenshots/README.md)

---

## 🗺️ Roadmap

- [Md to confirm roadmap items]
- Candidate themes to confirm before publishing: `[Md to confirm]` — including confirmed export scope and which retailer-facing features are ready to name publicly.

---

## 📐 Architecture decisions

- [ADR 0001 — Structured content over free HTML](docs/adr/0001-structured-content-over-free-html.md)

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← EduPlus](../07-eduplus/README.md) · [All case studies](../README.md) · [Obokash →](../09-obokash/README.md)</sub>
