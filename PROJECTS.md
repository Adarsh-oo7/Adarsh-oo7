# Selected engineering case studies

**Adarsh B S | Full-stack software engineering, forward-deployed engineering and DevOps**

These summaries describe selected real products and engineering work. I focus on understanding customer workflows, building maintainable applications, and supporting delivery from design to production. The public repositories demonstrate selected code; private client implementations and production configuration are intentionally not reproduced here.

[Back to my profile](https://github.com/Adarsh-oo7) · [LinkedIn](https://www.linkedin.com/in/adarsh-bs/) · [Digital Product Solutions](https://www.digitalproductsolutions.in/)

---

## 1. KPSC Master — Education SaaS

**Problem:** Kerala PSC candidates need convenient, syllabus-aligned practice in English and Malayalam, with reliable questions, feedback and mock exams.

**Product:** Topic-based practice, exam and syllabus guides, timed mock exams, scoring and explanations, student progress, and administrative content management.

**Technology:** Next.js, React, TypeScript, Python, Django REST Framework, PostgreSQL.

**Engineering focus**
- Separate frontend and backend concerns using API contracts, structured question records and syllabus mappings.
- Handle bilingual question selection, quiz shortages, duplicate submissions and score consistency without misleading students about content coverage.
- Maintain exam identity and question provenance. Review defects, hold uncertain questions, and avoid altering historical attempts or scores during content correction.
- Validate releases with isolated PostgreSQL environments, migration and restoration checks, regression tests and browser smoke tests before production updates.

**High-level application flow:** learner interface → question and attempt APIs → structured question/attempt/result data. Admin workflows manage content outside the student-facing quiz path.

[Live product](https://www.kpscmaster.in/) · [Frontend source](https://github.com/Adarsh-oo7/kpsc-web) · [Backend source](https://github.com/Adarsh-oo7/psc_backend)

## 2. Kerala Sellers — Multi-vendor e-commerce SaaS

**Problem:** Small businesses, offline shops and social-commerce sellers need an affordable way to bring their catalog online and manage daily sales operations.

**Product:** Seller storefronts, dashboards, catalog and order management, inventory, billing/POS and seller-facing reporting; a mobile companion repository supports operational workflows.

**Technology:** Next.js, React, JavaScript/TypeScript, Django backend APIs; Expo and React Native for the mobile app.

**Engineering focus**
- Translate seller workflows into catalog, order, stock, billing, subscription and dashboard experiences.
- Support the storefront and seller operations through shared product and business data; communicate plan limits transparently.
- Build mobile modules for products, stock, orders, payments, analytics and billing. The app repository includes receipt and Bluetooth thermal printer integration work.
- Test navigation, mobile responsiveness and onboarding, and maintain deployment/rollback safety as the product evolves.

**High-level application flow:** customers browse storefronts; sellers use web/mobile operational interfaces; backend services coordinate catalog and order workflows. The mobile repository is source evidence, not a claim that an app-store listing is available.

[Live product](https://www.keralasellers.in/) · [Web source](https://github.com/Adarsh-oo7/kerala-seller-web) · [Mobile app source](https://github.com/Adarsh-oo7/KERALASELLER-APP)

## 3. Digital Product Solutions — Software services and portfolio

**Problem:** Businesses need a clear way to discover suitable technical services, review real project evidence and initiate an enquiry.

**Product:** A professional Next.js website with service pages, real project case studies, enquiries and public careers information, supported by backend workflows where required.

**Technology:** Next.js, React, TypeScript; Python/Django for associated CRM workflows.

**Engineering focus**
- Publish clear service and project content, reusable interfaces and structured navigation suited to client discovery.
- Connect enquiry and recruitment journeys to appropriate backend workflows, with validation and access controls.
- Review technical SEO, canonical URLs, metadata, sitemap coverage, responsive design and release smoke tests.
- Support client delivery across custom software, web, e-commerce and AI automation rather than treating a website launch as the end of the project.

[Live website](https://www.digitalproductsolutions.in/) · [Website source](https://github.com/Adarsh-oo7/digital-product) · [Project portfolio](https://www.digitalproductsolutions.in/work)

## 4. CARE N CURE — Nursing services website, Perth, Australia

**Problem:** People looking for nursing and home-care support need accessible information about services, coverage and how to enquire.

**Product:** Service information, local discovery pages, and enquiry/contact journeys for a nursing care business in Perth.

**Technology:** Next.js, React, TypeScript.

**Engineering focus**
- Structure service and location content around genuine care offerings and enquiry intent.
- Maintain clear navigation, responsive user journeys, accurate information and technical search discoverability.
- Coordinate website improvements with client-facing business requirements without publishing sensitive care records or implying that the website itself delivers clinical services.

[Live website](https://carencure.com.au/) · [Website source](https://github.com/Adarsh-oo7/carencure)

## 5. Earlier AI education and enterprise workflow work

- **AI CA Mentor / Devika:** historical conversational AI-assisted education project, now retired. Explored learning workflows and AI application development. This is not represented as a currently operating service.
- **Jewellery CRM (Bictree):** client-facing enterprise workflow and full-stack development work; private customer details and implementation are not included in this public case study.

## 6. Engineering approach

| Stage | Focus |
| --- | --- |
| Discovery | Identify user goals, business constraints, workflow friction and acceptance criteria |
| System design | Define data models, API boundaries, authentication, interfaces and operational requirements |
| Implementation | Deliver features, validate inputs, handle errors and integrate services |
| Quality | Reproduce defects, verify behavior, test changes with representative data and review edge cases |
| Deployment | Use staging, migration checks, backups, rollback planning, Linux/VPS operation and monitoring |
| Iteration | Learn from user feedback, refine performance and improve product reliability |

I am particularly interested in Forward-Deployed Engineering, Full-Stack Engineering, Backend Engineering and AI Application Engineering. My toolkit includes Python, Django, React, Next.js, TypeScript, PostgreSQL, Git, Linux, Docker, CI/CD and AWS foundations, as well as practical learning and exploration of LLMs, RAG, vector databases and MCP.

**Contact:** [LinkedIn](https://www.linkedin.com/in/adarsh-bs/) · [Portfolio](https://adarsh.digitalproductsolutions.in/) · [Digital Product Solutions](https://www.digitalproductsolutions.in/)
