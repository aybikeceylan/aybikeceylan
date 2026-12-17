# Aybike Ceylan Demircan

Full stack software engineer in Ankara, Türkiye. I spent 3+ years building SaaS products for municipalities, schools and businesses in Norway, working across the front end and the API.

**Open to full stack and frontend roles, remote or hybrid.** [LinkedIn](https://www.linkedin.com/in/aybike-demircan/)

## Now building: Readandchill

A book tracking app for building a reading habit, in Turkish and English. It is in early development and the repository is private for now. I'm happy to walk through the code in an interview.

- **Apps:** Expo (React Native) for mobile, Next.js for web, a NestJS API and a Python service, in one pnpm and Turborepo monorepo
- **Data:** PostgreSQL with pgvector, Drizzle migrations, Redis and Meilisearch
- **Quality:** shared TypeScript packages, automated tests, accessibility lint rules and CI
- **Workflow:** I build it with Claude Code, using written project rules, small pull requests and tests for the logic

## Selected projects

### [SentinelAI](https://github.com/aybikeceylan/sentinel-ai)

An API that investigates production incidents with retrieval-augmented generation. It collects logs and metrics, finds the evidence most relevant to a question, and returns a structured root cause analysis.

- Layered FastAPI backend with routers, services and repositories
- Retrieval with ChromaDB, filtered per incident, with hit rate and MRR evaluation
- 41 automated tests that run without calling the OpenAI API

`Python` `FastAPI` `ChromaDB` `OpenAI` `SQLite` `pytest`

### [DB Relations](https://github.com/aybikeceylan/db-relations)

A REST API for study groups, tasks and comments, with a relational data model and JWT authentication.

`TypeScript` `Express` `Prisma` `PostgreSQL`

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Redux Toolkit, RTK Query, TanStack Query, Material UI |
| Backend | Node.js, Express, REST APIs, Python, FastAPI |
| Data | MongoDB, PostgreSQL, Redis |
| Testing | Jest, Supertest, pytest |
| Tools | Git, Docker, Swagger/OpenAPI, Stripe |

## At work

At DAXAP I built full stack features for a business workflow platform: REST APIs, Stripe payments, background jobs with Bull and Redis, real-time updates with Server-Sent Events, and automated tests with Jest and Supertest.
