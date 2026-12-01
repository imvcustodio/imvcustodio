# Isac Marlei Vicente Custódio

Computer Science student at FURB (Regional University of Blumenau) and IT Technician (IFC).
I build full-stack products with LLM features built in, and I'm specializing in **Forward Deployed Engineering (FDE)**: working directly on a client's domain, turning their real workflows into software that ships to production.

- Studying AI-assisted development and how to build applications on top of LLMs
- Research fellow at LDTT (Laboratory of Development and Technology Transfer, FURB)
- English: professional working proficiency (reading, writing and technical communication)

## Current work: MovSegura, NR-01 Psychosocial Risk Module

An occupational health and safety platform module for Brazil's NR-01 regulation: psychosocial risk assessment (AEP/DRPS), employee surveys, risk matrix, action plans and compliance reports. It is split into three services:

| Service | Stack |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite, TanStack Router and Query, Zustand, React Hook Form + Zod, Tailwind CSS v4, Socket.IO, Vitest, deployed on Vercel |
| **API** | NestJS 11, TypeScript, PostgreSQL with row-level security (multi-tenant), JWT auth and per-action permissions, background job queue and worker, rate limiting, audit log, Vitest + Supertest |
| **AI service** | Python, FastAPI, Pydantic, an LLM orchestration layer with Anthropic Claude and Google Gemini, per-task model config with provider fallback, cost and latency tracking per call, structured JSON logging, pytest |
| **Infra** | Docker, Docker Compose, Caddy, service-to-service JWT |

What I focus on here: keeping business rules in the API and using the LLM only to generate text, validating every model output against a schema, idempotent AI jobs with progress, token and cost tracking, and LGPD-compliant anonymous surveys.

## Tech stack

- **Languages:** TypeScript, JavaScript, Python, Java, SQL
- **Frontend:** React, Vite, Tailwind CSS, TanStack, Zustand, React Native (Expo), Vue
- **Backend:** NestJS, Node.js, FastAPI, REST, SOAP, serverless
- **Data:** PostgreSQL, MySQL
- **AI / LLM:** Anthropic Claude API, Google Gemini API, prompt engineering, structured outputs, multi-provider fallback, LLM observability
- **Tooling:** Docker, Git, Vercel, Vitest, pytest, Figma

## Other projects

- **Vereda**: multi-tenant serverless SaaS with an AI devotional feature (React + Vite frontend, serverless backend)
- **AppNutri**: React Native (Expo) nutrition app built from Figma designs
- **Compilers** ([compiladores](https://github.com/imvcustodio/compiladores), [semantico-compilador](https://github.com/imvcustodio/semantico-compilador)): lexical, syntactic and semantic analysis in Java
- **SOAP web services** ([SOAP_web2](https://github.com/imvcustodio/SOAP_web2)): Java SOAP services
- **Connect Four AI**: game-playing agent in Python (Artificial Intelligence course)

## Contact

- LinkedIn: [isac-marlei-vicente-custódio](https://www.linkedin.com/in/isac-marlei-vicente-custódio-853824340)
- Email: isac28011986@gmail.com
