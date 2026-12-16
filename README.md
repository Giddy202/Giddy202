# Gideon Kipruto

### Software Developer · Technology Consultant · Founder & Co-Lead at Twhip

I design and build practical digital products that solve operational and business problems. My work spans enterprise platforms, school management systems, rental software, web applications, payment integrations and digital transformation.

I enjoy taking a problem from requirements and system design through implementation, testing and deployment — with a focus on usable interfaces, maintainable code and systems that work in real operating environments.

**Contact & Links**

- **Phone:** [+254 799 335 245](tel:+254799335245)
- **Professional email:** [gk@twhip.co.ke](mailto:gk@twhip.co.ke)
- **Email:** [kiprutogideon@gmail.com](mailto:kiprutogideon@gmail.com)
- **Website:** [twhip.co.ke](https://twhip.co.ke/)
- **GitHub:** [github.com/Giddy202](https://github.com/Giddy202)

---

## About

- Software Developer and Technology Consultant.
- Founder & Co-Lead at **Twhip**.
- Educator by professional background, with a strong interest in technology and AI.
- Build solutions across enterprise software, education technology, property operations and business automation.
- Interested in the full software lifecycle: understanding requirements, designing systems, building interfaces and services, integrating APIs, testing and deployment.

## Technology Stack

The languages, frameworks, databases and tools I use across my development work.

### Languages

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

### Frontend & UI

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat&logo=alpinedotjs&logoColor=black)
![Blade](https://img.shields.io/badge/Blade-FF2D20?style=flat&logo=laravel&logoColor=white)

### Backend & Frameworks

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![REST API](https://img.shields.io/badge/REST-02569B?style=flat&logo=fastapi&logoColor=white)

### Mobile & Android Development

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat&logo=androidstudio&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)

### Databases, Cache & Queues

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Laravel Queues](https://img.shields.io/badge/Laravel_Queues-FF2D20?style=flat&logo=laravel&logoColor=white)

### DevOps, Infrastructure & Developer Tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-885630?style=flat&logo=composer&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

### Testing & Quality

![PHPUnit](https://img.shields.io/badge/PHPUnit-366488?style=flat&logo=php&logoColor=white)

### Engineering & Integration Practices

- REST API development and third-party service integration
- M-Pesa payment integration workflows
- Authentication, authorisation and role-based access control
- Multi-tenant application design and data separation
- Background processing, queues, caching and scheduled jobs
- Containerised development and deployment with Docker
- Version control, collaborative development and CI/CD workflows

---

## Selected Projects

### 1. Twhip — Business Software & Digital Products

**Website:** [twhip.co.ke](https://twhip.co.ke/)

Twhip is a business software ecosystem developed by TWHIP 360 PARTNERS LIMITED. Its products cover commerce, communications, payments, website publishing, ISP operations, workforce administration, learning, monitoring and evaluation, group finance and retail operations.

**Repository architecture:** The 11 core products are registered in the shared Twhip platform repository rather than maintained as 11 independent repositories. The main platform is a Laravel monolith with product-specific modules and a shared application foundation. The stack shown under each product below is therefore the verified shared platform stack, not a claim that every product has a separate codebase.

**Shared platform stack**
- **Backend:** PHP 8.4; Laravel 13.
- **Frontend:** Laravel Blade, Tailwind CSS 4.3, Vite 7.
- **Database:** PostgreSQL, with a platform schema and tenant-schema architecture.
- **Cache, sessions and queues:** Redis is configured for these services.
- **Authentication and security:** Laravel Fortify and passkey support; tenant-aware access and permissions.
- **Testing and quality:** PHPUnit 12, Laravel Pint and project-specific architecture/governance checks.
- **Infrastructure:** Docker-based service components and Linux deployment.

#### Twhip applications

##### Twhip Commerce
**Website:** [shop.twhip.co.ke](https://shop.twhip.co.ke/)

Commerce capabilities for businesses selling online: storefronts, product catalogues, customer carts, order management and checkout. It is designed to connect commerce workflows with shared product, contact and payment capabilities.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Redis is configured for caching, sessions and queues.

##### Twhip Mail
**Website:** [mail.twhip.co.ke](https://mail.twhip.co.ke/)

Business email hosting and webmail, including mailbox administration, custom-domain email and developer email-delivery services. The mail service integrates with the Stalwart mail server.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Stalwart provides the mail-server layer, with Redis configured for platform services.

##### Twhip Pay
**Website:** [pay.twhip.co.ke](https://pay.twhip.co.ke/)

A merchant payment platform for payment onboarding and processing workflows. Its product scope includes merchant accounts, checkout sessions, API keys, hosted payment links, transactions, refunds, webhooks and payout tracking, with M-Pesa Daraja integration work.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Redis is configured for platform services.

##### Twhip Sites
**Website:** [sites.twhip.co.ke](https://sites.twhip.co.ke/)

A website builder and content-management product for creating and publishing multi-page websites, managing content and lead-capture forms, and connecting domains through Twhip's publishing infrastructure.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Redis is configured for platform services.

##### Twhip ISPs
**Website:** [isp.twhip.co.ke](https://isp.twhip.co.ke/)

An ISP management and network-operations product focused on MikroTik-first router orchestration, RADIUS, QoS and bandwidth enforcement, subscriber management, connectivity services and ISP billing workflows.

**Codebase stack:** Dedicated ISP application package in the Twhip repository — PHP 8.3+, Laravel 13 and PHPUnit 12, integrated with the shared Twhip platform repository.

##### Twhip Sap
**Website:** [sap.twhip.co.ke](https://sap.twhip.co.ke/)

Business WhatsApp messaging through a third-party WhatsApp service provider. The product is intended for message templates, automated interactive replies, webhook notifications and customer communication workflows.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; WhatsApp connectivity is provided through a third-party service integration.

##### Twhip HRMS
**Website:** [hrms.twhip.co.ke](https://hrms.twhip.co.ke/)

Human-resource management covering employee lifecycle administration, leave workflows, attendance and Kenyan statutory payroll processes.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Redis is configured for platform services.

##### Twhip Learn
**Website:** [learn.twhip.co.ke](https://learn.twhip.co.ke/)

A learning-management product for course creation, structured curriculum and lessons, learner quizzes, course progress and certifications.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Redis is configured for platform services.

##### Twhip M&E
**Website:** [me.twhip.co.ke](https://me.twhip.co.ke/)

Monitoring and evaluation for strategic plans, results frameworks, key indicators, compliance audits and organisational performance tracking.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Redis is configured for platform services.

##### Twhip Chama
**Website:** [chama.twhip.co.ke](https://chama.twhip.co.ke/)

Digital management for chamas and member-based groups, including merry-go-round cycles, table-banking contributions, member welfare funds and micro-loan repayment workflows.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Redis is configured for platform services.

##### Twhip POS
**Website:** [pos.twhip.co.ke](https://pos.twhip.co.ke/)

A point-of-sale product for retail checkout, cashier shifts, balancing, receipts, returns and offline-capable sales workflows, with mobile-first use and optional retail peripherals.

**Codebase stack:** Shared Twhip platform — PHP 8.4, Laravel 13, Blade, Tailwind CSS 4.3, Vite 7 and PostgreSQL; Redis is configured for platform services.

#### Engineering and product focus

- Multi-product SaaS and multi-tenant application architecture.
- Commerce, payment and third-party API integrations.
- Business email and messaging infrastructure.
- Website publishing and domain management.
- ISP network operations and subscriber services.
- Education, workforce, group-finance and monitoring workflows.
- Automated testing, architecture governance and deployment.

**My contribution:** Founder & Co-Lead, involved in product direction, architecture, software development, integrations and technical delivery across the Twhip ecosystem.

*The product catalogue and product domains are represented in the platform repository. Individual product capabilities have different implementation maturity; the shared framework stack should not be read as a statement that every listed feature is complete or generally available.*

### 2. Twhip for Schools — School Management Platform

**Website:** [schools.twhip.co.ke](https://schools.twhip.co.ke/)

Twhip for Schools is a school management platform built to support the day-to-day academic, administrative and financial operations of educational institutions. It brings different school responsibilities into a coordinated digital environment, helping authorised users access the information and tools relevant to their roles.

The platform supports distinct school user experiences, including administration, teaching, departmental and student-facing workflows. It also extends beyond internal management through school-facing web capabilities and document services.

**Key capabilities**
- Role-based portals for school administrators, departments, heads of department, staff, teachers and students.
- Attendance and academic administration workflows.
- Finance-related documents, including fee structures, invoices, statements and financial PDFs.
- Certificate generation and public certificate verification.
- Document access and school information services.
- Public school websites and website content management.
- Responsive interfaces and progressive web app capabilities.

**Technology stack (verified from repository configuration):** PHP 8.2+, Laravel 12, Blade, Tailwind CSS 4, Alpine.js 3, Hotwire Turbo 8, Vite 7 and Quill 2. Backend packages include DomPDF, PhpSpreadsheet and QR-code generation. Database configuration supports SQLite, MySQL/MariaDB and PostgreSQL; the active production database is environment-configured.

**My contribution:** Software development, product engineering, interface implementation and system integration.

*This is a separate product from the main Twhip ERP platform.*

### 3. Twhip for Estates — Property & Estate Management

**Website:** [estates.twhip.co.ke](https://estates.twhip.co.ke/)

Twhip for Estates is a property and estate management product within the Twhip ecosystem. It is the rebranded evolution of the former **Jirani Agent** project.

The product has its own web application and API deployment, with the public frontend available at the live website above.

**Project focus**
- Property and estate management workflows.
- A dedicated web application for estate stakeholders.
- Product development and deployment within the Twhip ecosystem.

**Technology stack (verified from repository configuration):**
- **Frontend:** React 18, TypeScript, Vite 8, Tailwind CSS 3, React Router 7, TanStack Query, Zustand and PWA tooling.
- **Backend:** Node.js, TypeScript and Express 4.
- **Data and background jobs:** PostgreSQL (`pg`), Redis and BullMQ; Supabase client integration is also present in the backend dependencies.
- **Operations and observability:** Docker/deployment configuration, Sentry and OpenTelemetry instrumentation.

**Product identity:** Twhip for Estates (formerly Jirani Agent).

### 4. Humble Homecare Services — Service Business Website

**Website:** [humblehcsnj.com](https://www.humblehcsnj.com/)

A web project for Humble Homecare Services, a homecare services provider based in New Jersey, USA. The website establishes the organisation's digital presence and gives visitors a central place to learn about the provider and its services.

The project demonstrates business-focused website development for a service organisation, with attention to presenting information clearly and making the organisation accessible to prospective clients.

**Technology stack:** Not listed because the corresponding source repository and build configuration are not available in the connected GitHub repositories; no stack has been guessed.

**Project focus**
- Public-facing business website.
- Clear presentation of the organisation and its services.
- Digital presence for a US-based homecare provider.

### 5. FKE Monitoring, Evaluation & Compliance System

A monitoring, evaluation and compliance platform being developed for the Federation of Kenyan Employers (FKE). The system is intended to support structured tracking of strategic performance and compliance activities through defined indicators and organised reporting.

The project is built around a framework of **76 strategic indicators**, giving the organisation a structured basis for monitoring progress, reviewing performance and supporting evidence-based management.

**Project focus**
- Strategic indicator tracking.
- Monitoring and evaluation workflows.
- Compliance monitoring.
- Performance reporting and management visibility.

**Technology stack:** Not listed because the FKE project repository/build configuration is not available in the connected GitHub repositories; no stack has been guessed.

**Status:** Advanced development; not presented as a completed production release.

---

### 6. Imeldahwear — Fashion & Lifestyle E-commerce Store

**Website:** [imeldahwear.co.ke](https://imeldahwear.co.ke/)  
**Repository:** [Giddy202/imeldahwear-ke](https://github.com/Giddy202/imeldahwear-ke)

An e-commerce website for Imeldahwear, an online retail brand offering fashion and lifestyle products. The platform provides a digital storefront for presenting products and supporting the customer shopping journey, with payment and order-related integrations represented in the project codebase.

**Project focus**
- Online product catalogue and storefront experience.
- Customer-facing shopping and product discovery.
- E-commerce workflows and payment integration support.
- Responsive web experience for customers.

**Technology stack (verified from repository configuration):**
- **Application:** React 19, TypeScript 5.8 and TanStack Start.
- **Routing and data:** TanStack Router and TanStack Query.
- **Frontend tooling:** Vite 7, Tailwind CSS 4 and Radix UI.
- **Forms and validation:** React Hook Form and Zod.
- **Backend/data integration:** Supabase JavaScript client and PostgreSQL driver.
- **Supporting libraries:** Recharts, React QR Code, jsPDF and Lucide React.
- **Build and quality tools:** Bun/npm lockfiles, ESLint and Prettier.

**My contribution:** Software development and implementation of the e-commerce application, integrations and customer-facing experience.

---

### 7. FarmIQ — Farm Management Application

**Repository:** [Giddy202/FarmIQ](https://github.com/Giddy202/FarmIQ)

FarmIQ is a farm-focused software project intended to bring farming operations into a digital application. The repository contains a Laravel application foundation; its project README is still the default Laravel documentation, so detailed modules and implemented farm workflows are not claimed here.

**Technology stack (verified from repository configuration):**
- **Backend:** PHP 8.2+ and Laravel 12.
- **API authentication:** Laravel Sanctum.
- **Frontend/build tooling:** Laravel's Vite-based frontend build setup.
- **Testing:** PHPUnit 11.

**My contribution:** Application development and project implementation.

### 8. BigG's Laundromat — Laundry & Cleaning Services Platform

**Repositories:**
- [BigG-s-Laundromat](https://github.com/Giddy202/BigG-s-Laundromat) — initial laundry service management system.
- [BigG-s-Laundromat-001](https://github.com/Giddy202/BigG-s-Laundromat-001) — customer-facing website and service catalogue.
- [BigG-s-Laundromat-Runda](https://github.com/Giddy202/BigG-s-Laundromat-Runda) — Runda-branded website and modernised application.

A digital platform for a laundry and cleaning services business offering laundry, dry cleaning, upholstery cleaning, hotel and office services, and auto detailing. The project work covers the public service website as well as customer booking and operational management concepts, including order tracking, staff assignment and customer notifications.

**Technology stack (verified across the repositories):**
- **Frontend:** HTML5, CSS3, JavaScript ES modules and Bootstrap 5.
- **Modern build tooling:** Vite.
- **Backend/API:** PHP in the earlier application; Node.js and Express in the Runda project's notification backend.
- **Services and data:** Firebase Authentication, Firestore, Firebase Hosting/Storage and Firebase Admin SDK.
- **Earlier database implementation:** MySQL.

**My contribution:** Website and application development, customer-facing service experience and supporting backend integrations.

### 9. HIDA — Humanitarian and Integrated Development Alliance

**Repository:** [Giddy202/HIDA](https://github.com/Giddy202/HIDA)

A public-facing website for the Humanitarian and Integrated Development Alliance, a community-rooted organisation working across emergency response and sustainable development in South Sudan. The site presents the organisation's background, development priorities, programme approach, governance, target communities and partnership opportunities.

**Technology stack (verified from repository configuration):**
- **Application:** React 19 and TypeScript.
- **Build tooling:** Vite 8.
- **Styling:** Tailwind CSS 3 with a custom design system.
- **UI:** Lucide React, custom layouts, animations and responsive components.

**My contribution:** Website design and development, frontend implementation and presentation of organisational information.

### 10. WDGA — Regional Community & Development Platform

**Repository:** [Giddy202/WDGA](https://github.com/Giddy202/WDGA)

A regional organisation platform with public-facing information and administration tools. The application supports separate Kenya and USA regional experiences, programme information, family resources, news, events, galleries, donations and online applications. Its administration area includes management of families and members, cohorts and students, sponsors, regional content, newsletters, resources and website pages.

**Technology stack (verified from repository configuration):**
- **Backend:** PHP 8.3+ and Laravel 13.
- **Frontend:** Blade, Alpine.js and Tailwind CSS tooling.
- **Database and application services:** Laravel's database and authentication facilities.
- **Media and content:** Spatie Media Library, Intervention Image and Browsershot.
- **Access control:** Spatie Laravel Permission.
- **Build tooling:** Vite 8.

**My contribution:** Application engineering, backend and frontend implementation, content-management workflows and regional platform functionality.

---

## Areas of Interest

- SaaS and enterprise application development
- ERP and business management systems
- Fintech and payment integrations
- Education technology
- AI-enabled products and workflow automation
- Scalable application architecture and DevOps

## Let's Connect

- **Professional:** [gk@twhip.co.ke](mailto:gk@twhip.co.ke)
- **Personal:** [kiprutogideon202@gmail.com](mailto:kiprutogideon202@gmail.com)
- **Website:** [twhip.co.ke](https://twhip.co.ke/)
- **GitHub:** [@Giddy202](https://github.com/Giddy202)

---

*Building useful technology, one solution at a time.*
