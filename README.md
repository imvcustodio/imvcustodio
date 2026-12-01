# Isac Marlei Vicente Custódio

Computer Science student at FURB (Regional University of Blumenau) and IT Technician (IFC).
I build full-stack products with LLM features built in, and I'm specializing in **Forward Deployed Engineering (FDE)**: working directly on a client's domain, turning their real workflows into software that ships to production.

- Studying AI-assisted development and how to build applications on top of LLMs
- Research fellow at LDTT (Laboratory of Development and Technology Transfer, FURB)
- English: professional working proficiency (reading, writing and technical communication)

## Featured project: VINCE maker

A management platform for a 3D printing business that I design and build end to end. A pricing engine sits at the center, and filament inventory, products, orders, finances and a public storefront are built around it.

- **AI-generated 3D models (VINCE Lab):** text-to-3D and image-to-3D generation through an async job pipeline. Results are copied to object storage as soon as they're ready and previewed in the browser with Three.js / model-viewer
- **AI market radar:** a weekly cron pipeline that collects web search results, ranks and deduplicates them, then runs two Claude steps. The first extracts trend signals that must cite their sources. The second writes niche, packaging and sales recommendations from those signals only, and the output is validated against a schema
- **Business core:** cost and pricing engine written as tested pure functions, server-generated PDF quotes that never expose cost or margin, an order calendar with a production queue, partner profit split and cash flow
- **Integrations:** headless catalog API (CMS) consumed by a separate Next.js storefront, WhatsApp notifications, scheduled reminders with Vercel Cron
- **Stack:** Next.js 16 (App Router, Server Actions), React 19, TypeScript, Tailwind CSS v4, Supabase (PostgreSQL, Auth, row-level security, Storage), Anthropic SDK, Zod, pdf-lib, Playwright, Vercel

## What I build

Experience designing and delivering production-grade systems like:

- **Multi-service architectures:** React frontend, NestJS API and a Python FastAPI AI service, talking over service-to-service JWT and shipped with Docker and Caddy
- **Multi-tenant backends:** PostgreSQL row-level security, per-action permissions, background job queues with workers, rate limiting, audit logs and LGPD-compliant data handling
- **LLM services:** per-task model configuration with fallback between providers (Anthropic Claude and Google Gemini), schema-validated outputs, idempotent AI jobs with progress tracking, and logging of cost, tokens and latency per call
- **Design principle:** business rules live in the application; the LLM generates content, and its output is always validated before use

## Tech stack

- **Languages:** TypeScript, JavaScript, Python, Java, SQL
- **Frontend:** React, Next.js, Vite, Tailwind CSS, TanStack Router and Query, Zustand, Three.js, React Native (Expo), Vue
- **Backend:** Node.js, NestJS, FastAPI, REST, SOAP, serverless
- **Data:** PostgreSQL, Supabase, MySQL
- **AI / LLM:** Anthropic Claude API, Google Gemini API, prompt engineering, structured outputs, multi-provider fallback, LLM pipelines, 3D generation APIs
- **Tooling:** Docker, Git, Vercel, Vitest, pytest, Playwright, Figma

## Other projects

- **Vereda**: multi-tenant serverless SaaS with an AI devotional feature (React + Vite frontend, serverless backend)
- **AppNutri**: React Native (Expo) nutrition app built from Figma designs
- **Compilers** ([compiladores](https://github.com/imvcustodio/compiladores), [semantico-compilador](https://github.com/imvcustodio/semantico-compilador)): lexical, syntactic and semantic analysis in Java
- **SOAP web services** ([SOAP_web2](https://github.com/imvcustodio/SOAP_web2)): Java SOAP services
- **Connect Four AI**: game-playing agent in Python (Artificial Intelligence course)

## Contact

- LinkedIn: [isac-marlei-vicente-custódio](https://www.linkedin.com/in/isac-marlei-vicente-custódio-853824340)
- Email: isac28011986@gmail.com
