<div align="center">

# Daniel Montecillo

**Software Engineer &nbsp;·&nbsp; Systems Architect &nbsp;·&nbsp; Former Trauma and ICU Nurse**

`Python` &nbsp; `Rust` &nbsp; `Swift` &nbsp; `C#`

Calgary, Alberta &nbsp;·&nbsp; Founder, [Armontsys](https://www.armontsys.com) &nbsp;·&nbsp; Open to collaboration

[![Website](https://img.shields.io/badge/armontsys.com-0A0A0A?style=flat-square&logo=googlechrome&logoColor=white)](https://www.armontsys.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/danielmontecillo/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:daniel.montecillo@armontsys.com)

</div>

---

### About

I'm a software engineer and systems architect with extensive professional experience building production software, and a former trauma and ICU nurse. I design and ship production systems end to end, from the architecture and database schema through to the APIs, the apps and the infrastructure underneath. I build B2B platforms where a transaction is never one SKU and one price. It's a measurement, a quote, a price matrix, freight and an invoice that has to match the accounting system.

My years in critical care still shape how I engineer. Systems should fail safely, surface problems early and stay clear for the people relying on them under pressure.

- **Systems architecture.** Multi-service platforms with clear boundaries between APIs, storefronts, admin apps and back-office systems. Multi-tenant data isolation, offline-first mobile sync, and infrastructure defined as code.
- **Field-to-quote platforms.** At [Prezizion](https://www.prezizion.com), I architected a multi-tenant platform for window-shutter dealers. It spans a native iPad app that measures openings on site and works offline, a dealer and admin web portal, and a backend that turns measurements into make sizes, product selections, price lists and quotes.
- **Commerce platforms.** Django REST APIs, Next.js storefronts and admin apps, and a back-office CRM. Rule-driven pricing engines with tiered and area-based rates, quote lifecycles, and rounding and tax rules that hold up to an accountant.
- **Integrations.** Freight (MachShip), accounting (Xero), payments, FileMaker and third-party APIs, each behind typed boundaries with tests at the seams.
- **Engineering discipline.** Strict type checking, coverage gates that only ratchet up, CI on every change, and security defaults like HSTS and brute-force lockout configured from day one.

### Core languages

| Language | Where I use it |
|---|---|
| **Python** | Production Django and Django REST Framework platforms: pricing engines, order and quote pipelines, Celery workloads, and typed SDKs like [machship-sdk](https://github.com/Leggendario12/machship-sdk). Strictly type-checked, with coverage held at 100%. |
| **Rust** | High-throughput API services on Axum and Tokio, ported from Python with behaviour held identical by tests, plus data-processing tools where speed and correctness both matter. |
| **Swift** | Native iPad apps for field work, built to measure on site, work fully offline and sync reliably once they're back online. |
| **C#** | ASP.NET Core and .NET backends with PostgreSQL through EF Core, OpenAPI-first contracts, and integration tests against real infrastructure. |

### Featured

<table>
<tr>
<td width="50%" valign="top">

#### [machship-sdk](https://github.com/Leggendario12/machship-sdk)
Unofficial Python SDK for the MachShip freight platform, with sync and async clients, typed Pydantic models, and FusedShip support for live pricing and e-commerce sessions.

`Python` `Pydantic` `httpx` `MIT`

</td>
<td width="50%" valign="top">

#### [django-now-ui-dashboard-pro](https://github.com/Leggendario12/django-now-ui-dashboard-pro)
Django admin dashboard template built on the Now UI design system, a starting point for internal tools.

`Django` `Bootstrap` `CSS`

</td>
</tr>
</table>

### Stack

| | |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white) |
| **Backend** | ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![DRF](https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Axum](https://img.shields.io/badge/Axum-000000?style=flat-square&logo=rust&logoColor=white) ![Tokio](https://img.shields.io/badge/Tokio-000000?style=flat-square&logo=rust&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Directus](https://img.shields.io/badge/Directus-263238?style=flat-square&logo=directus&logoColor=white) |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white) ![SwiftUI](https://img.shields.io/badge/iOS_/_iPadOS-000000?style=flat-square&logo=apple&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Infrastructure** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?style=flat-square&logo=opentofu&logoColor=black) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |
| **Quality** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black) ![Pyright](https://img.shields.io/badge/Pyright-1F6FEB?style=flat-square&logoColor=white) ![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white) |

### Currently

- Taking a multi-service commerce platform to production on Kubernetes, managed PostgreSQL and infrastructure as code.
- Porting latency-sensitive API paths from Python to Rust.
- Growing **machship-sdk** toward a stable 1.0 release on PyPI.

### Working with me

I take on platform builds, integration work and technical audits through [Armontsys](https://www.armontsys.com). For anything about my open-source projects, open an issue on the repository. For everything else, reach me through the links above.

<!--
Optional: GitHub activity cards. These are third-party services and are sometimes rate-limited; remove them if they render blank.

<div align="center">
<img height="160" src="https://github-readme-stats.vercel.app/api?username=Leggendario12&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Leggendario12&layout=compact&hide_border=true" alt="Top languages" />
</div>
-->
