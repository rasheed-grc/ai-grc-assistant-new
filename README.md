# رشيد | Rasheed

**مساعد حوكمة ومخاطر وامتثال (GRC) مفتوح المصدر، عربي أولًا، مبني للبيئة التنظيمية السعودية.**
**An open-source, Arabic-first GRC (Governance, Risk & Compliance) assistant built for the Saudi regulatory environment.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](./CONTRIBUTING.md)

🌐 [rasheedgrc.com](https://rasheedgrc.com)

---

## لماذا رشيد؟

أغلب أدوات الحوكمة والامتثال مفتوحة المصدر تتجاهل اللغة العربية والأنظمة السعودية. لذلك تبني فرق الامتثال والمراجعة في المملكة جداول الضوابط وربطها بين الأطر يدويًا من ملفات PDF، أو تعتمد على منصات أجنبية مكلفة.

رشيد يبني هذا الأساس **بشكل مفتوح ومشترك**: بيانات أطر تنظيمية قابلة للقراءة آليًا، وربط بين الضوابط، ومحرك معرفة وذكاء اصطناعي يجيب استنادًا إلى أدلة الجهة نفسها.

## Why Rasheed?

Open-source GRC tooling largely ignores Arabic and Saudi regulations. Compliance and audit teams in Saudi Arabia rebuild control libraries and cross-framework mappings by hand from PDFs, or depend on expensive foreign platforms.

Rasheed builds that foundation **in the open**: machine-readable regulatory frameworks, control mappings, and a knowledge + AI engine that answers from an organization's own evidence.

---

## ما الموجود اليوم | What's in the repo today

| المكوّن / Component | المسار / Path | الحالة / Status |
|---|---|---|
| NCA ECC v2.0 — machine-readable definition | `frameworks/nca-ecc/` | 🟡 Schema + 2 sample controls · [#88](https://github.com/rasheed-grc/ai-grc-assistant-new/issues/88), [#89](https://github.com/rasheed-grc/ai-grc-assistant-new/issues/89) |
| ISO/IEC 27001:2022 — machine-readable definition | `frameworks/iso-27001/` | 🟡 2 sample controls |
| ISO 27001 → NCA ECC control mapping | `frameworks/mappings/` | 🟡 2 sample mappings · [#92](https://github.com/rasheed-grc/ai-grc-assistant-new/issues/92) |
| Saudi regulatory sources registry (NCA, SAMA, SDAIA, CMA, ZATCA, MHRSD) | `regulatory-sources/sa/` | ✅ Available |
| GRC knowledge catalog (governance, risk, data protection, audit, …) | `knowledge-catalog/` | ✅ Available |
| Knowledge extraction, framework engine, knowledge graph, RAG, agents | `packages/` | 🧪 Implemented, evolving |
| PDPL, SAMA CSF, NIST CSF, CIS, COBIT, COSO framework data | `frameworks/*` | 🙋 **Help wanted** · [#90](https://github.com/rasheed-grc/ai-grc-assistant-new/issues/90), [#91](https://github.com/rasheed-grc/ai-grc-assistant-new/issues/91) |

Detailed, evidence-based project status lives in [`PROJECT_STATE.md`](./PROJECT_STATE.md).

---

## كيف تساهم | How to contribute

نرحّب بمساهمة **المختصين في الحوكمة والامتثال** وليس المبرمجين فقط: تعبئة ضوابط نظام حماية البيانات الشخصية (PDPL) أو إطار ساما، أو مراجعة الترجمة، أو اقتراح ربط بين الأطر، كلها مساهمات قيّمة.

We welcome contributions from **GRC practitioners, not only developers**: filling in PDPL or SAMA controls, reviewing Arabic/English translations, or proposing cross-framework mappings are all valuable.

👉 Start with [`CONTRIBUTING.md`](./CONTRIBUTING.md) and issues labeled [`good first issue`](https://github.com/rasheed-grc/ai-grc-assistant-new/labels/good%20first%20issue).

---

## للمطورين | For developers

### Stack

Next.js (App Router, TypeScript) · FastAPI (Python 3.12) · PostgreSQL + pgvector · monorepo (pnpm + turbo for JS, uv for Python). Node 22.

### Layout

```
apps/               deployable units: web, api, orchestrator, workflow, worker
packages/           reusable capability: domain, services, tools, agents, rag, framework-engine, …
frameworks/         compliance frameworks as data (NCA ECC, ISO 27001, mappings, …)
regulatory-sources/ registry of Saudi regulators and their official sources
knowledge-catalog/  GRC knowledge catalog
prompts/            versioned prompt artifacts
docs/               architecture, ADRs, runbooks, onboarding
infra/              Infrastructure as Code
docker/             Dockerfiles & compose (Postgres + pgvector)
config/             configuration as data (no secrets)
scripts/            dev/ops automation
tests/              cross-cutting e2e, mission, and AI evaluation suites
```

### Getting started

The running application is `apps/web` (Next.js + PostgreSQL/pgvector):

```bash
pnpm install
docker compose -f docker/compose/docker-compose.deps.yml up -d   # Postgres + pgvector
cp apps/web/.env.example apps/web/.env.local                     # then fill in the values
pnpm --filter @grc/web db:migrate                                 # schema + demo tenant
pnpm --filter @grc/web dev                                        # http://localhost:3000
```

Full setup (required env vars, first admin account, the `grc-api` backend) is in [`CLAUDE.md` §26](./CLAUDE.md). Open `ai-grc-assistant.code-workspace` in VS Code and install the recommended extensions.

### Quality gates

`make lint` · `make typecheck` · `make test` · `make format`, enforced in CI (`.github/workflows/ci.yml`).

Architecture and engineering principles: [`CLAUDE.md`](./CLAUDE.md) · [`docs/architecture/PROJECT_SKELETON.md`](./docs/architecture/PROJECT_SKELETON.md) · [`ARCHITECTURE_DECISION_LOG.md`](./ARCHITECTURE_DECISION_LOG.md).

---

## تنبيه | Disclaimer

رشيد أداة مساعدة، ولا يُعد مخرجه استشارة قانونية أو رأيًا امتثاليًا ملزمًا. المرجع النهائي هو النصوص الرسمية الصادرة عن الجهات التنظيمية.

Rasheed is an assistive tool. Its output is not legal advice or a binding compliance opinion. Official texts published by the regulators remain the authoritative source.

## الرخصة | License

Licensed under the [Apache License 2.0](./LICENSE).
