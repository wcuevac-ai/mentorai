# Research Mentor AI — Fase 6: Implementation Plan (Developer Agent)

> Artefacto BMAD · Fase 6/7 · Plan técnico por sprint (sin escribir todo el código aún).
> Convención de repo (monorepo): `apps/web` (Next.js) · `apps/api` (FastAPI) · `packages/shared` (tipos) · `infra` (IaC) · `evals`.

---

## Sprint 0 — Andamiaje del repo (pre-MVP, 2–3 días)
- **Crear/Modificar:** `apps/web` (Next 14, TS, Tailwind, shadcn), `apps/api` (FastAPI, Pydantic, SQLModel/SQLAlchemy, Alembic), `docker-compose.yml` (Postgres+pgvector, Redis, MinIO), CI (lint+test+evals stub), `.env.example`.
- **DB:** migración inicial Alembic con tablas núcleo (User, Project, Artifact, ChatThread, Message).
- **Tests:** smoke de arranque API/web; healthcheck.
- **Riesgos:** complejidad políglota → fijar Makefile/Taskfile y devcontainer.

## Sprint 1 — Fundaciones (E0 + chat shell)
| Historia | Archivos / componentes | Endpoints | Esquema | Validaciones | Tests | Riesgos |
|---|---|---|---|---|---|---|
| US-0.1 Auth/roles | `apps/web/app/(auth)`, Clerk provider; `api/auth/deps.py` | (Clerk) | User, Membership | rol válido; JWT | authz unit/integration | config Clerk multi-tenant |
| US-0.2 Proyectos/modos | `web/app/projects/*`; `api/routers/projects.py`, `services/project.py` | `POST/GET/PATCH /projects` | Project, ProjectMember | modo enum; ownership | CRUD + RLS isolation | RLS mal configurada |
| US-0.3 Capa LLM | `api/ai/provider.py` (interfaz), `providers/claude.py`, `registry.py` | — | — | timeouts/retry; fallback | unit con doble; fallback test | costos/latencia |
| US-0.4 Memoria proyecto | `api/services/memory.py` (context builder) | — | Artifact, Message | aislamiento por project_id | test de no-fuga | crecimiento de contexto |
| US-1.1 Chat shell | `web/app/projects/[id]/mentor`; `api/routers/chat.py` (SSE) | `POST /projects/{id}/chat` (SSE) | ChatThread, Message(reasoning_json) | rate limit | streaming e2e | backpressure SSE |

## Sprint 2 — Integridad + M1 (E1, E2)
| Historia | Archivos / componentes | Endpoints | Esquema | Validaciones | Tests |
|---|---|---|---|---|---|
| US-1.2 Integridad | `api/ai/integrity.py` (clasificador+política), `services/integrity.py` | `POST /integrity/classify` (interno) | IntegrityEvent | umbral; acción [reframe/allow] | eval set ≥95%; unit política |
| US-1.3 Badge IA | `web/components/AiBadge`; flag en Message | — | Message.ai_generated_flag | — | render test |
| US-1.4 Guardrails salida | `api/ai/guardrails.py` (anti-aluc/anti-injection) | — | — | sanitización | red-team unit |
| US-2.1 Preguntas (M1) | `api/ai/agents/question.py` (FINER/PICO prompts), `web/.../mentor` UI | `POST /chat` (módulo=M1) | Artifact(type=question) | candidatas 2–4 | eval calidad pregunta |
| US-2.2 Guardar artefacto | `api/routers/artifacts.py`, `services/artifact.py` | `POST/GET /projects/{id}/artifacts` | Artifact(version) | versionado | versioning test |

## Sprint 3 — Fuentes/RAG + Citas (E5, E6)
| Historia | Archivos / componentes | Endpoints | Esquema | Validaciones | Tests |
|---|---|---|---|---|---|
| US-5.1 Ingesta | `api/rag/ingest.py` (PDF parse+OCR), Celery tasks, `services/source.py` | `POST /projects/{id}/sources` (job) | Source, SourceChunk | tipo archivo; tamaño | parse/OCR fixtures |
| US-5.2 RAG citado | `api/rag/retrieve.py`, `ai/agents/rag_answer.py` | `POST /sources/query` | SourceChunk(embedding) | **cita obligatoria** o "sin evidencia" | anti-aluc eval; cita-presente test |
| US-5.3 Notas | `web/.../sources`; `api/routers/notes.py` | `POST /notes` | Note | anchor válido | unit |
| US-6.1 Verificación citas | `api/citation/verify.py` (Crossref/OpenAlex/S2 clients) | `POST /citations/verify` | Citation, Source.verification_status | estados; rate limit ext | mock APIs; estados |
| US-6.3 No-verificado etiquetado | UI estados; reglas en CitationService | — | — | nunca "verificada" sin match | guardrail test |

## Sprint 4 — Metodología + Coherencia (E4)
| Historia | Archivos / componentes | Endpoints | Esquema | Validaciones | Tests |
|---|---|---|---|---|---|
| US-4.4 Coherencia | `api/services/coherence.py` (reglas+grafo), `ai/agents/coherence.py`; `web/.../coherence` (grafo) | `POST/GET /coherence` | CoherenceGraph(nodes/edges/alerts) | reglas (obj→método) | reglas unit; alertas |
| US-4.1 Metodología | `api/ai/agents/methodology.py` | `POST /chat` (M4) | Artifact(type=methodology) | justificación citada | eval factualidad metod. |
| US-4.2 Amenazas validez | mismo agente + checklist | — | — | tipologías validez | eval checklist |

## Sprint 5 — Hipótesis/Marco + Feedback (E3, E7)
| Historia | Archivos / componentes | Endpoints | Esquema | Validaciones | Tests |
|---|---|---|---|---|---|
| US-3.1/3.2 Hipótesis | `api/ai/agents/hypothesis.py` | `POST /chat` (M2) | Artifact(type=hypothesis) | criterios; no redacción | eval rúbrica hipótesis |
| US-3.3 Marco teórico | `api/ai/agents/framework.py` (usa RAG) | `POST /chat` (M3) | Artifact(type=framework) | sin afirmación sin fuente | anti-aluc eval |
| US-7.1/7.2 Feedback | `api/services/feedback.py`, `ai/agents/rubric_eval.py`; `web/.../feedback` | `POST /feedback` | Evaluation, Rubric | formativo, no reescribe | rúbrica scoring test |
| US-7.3 Rúbricas | `api/routers/rubrics.py` | `POST/GET /rubrics` | Rubric(scope) | scope/authz | authz test |

## Sprint 6 — Plan + Panel/Asesor + Export/i18n (E8, E9, E10)
| Historia | Archivos / componentes | Endpoints | Esquema | Validaciones | Tests |
|---|---|---|---|---|---|
| US-8.1/8.2 Plan | `api/ai/agents/plan.py`, export | `POST /plan`, `GET /export` | Artifact(type=plan) | fechas/deps | plan gen test; export |
| US-9.1 Panel | `web/.../progress`; `api/services/progress.py` | `GET /progress` | (derivado) | estados etapa | render + agg test |
| US-9.2 Asesor | invitaciones, authz; `web` vista asesor | `POST /projects/{id}/members` | ProjectMember(role=advisor) | authz asesor | authz/visibility |
| US-10.1 Export | `api/export/*` | `GET /export` | — | formatos | snapshot |
| US-10.2 i18n/a11y | `web/i18n`, audit AA | — | — | ES/EN; ARIA | a11y CI |

## Riesgos de implementación (transversales) y mitigaciones
- **Calidad/alucinación del LLM:** mitigar con RAG estricto, guardrails de salida y gate de evals (Fase 7) bloqueando releases.
- **Latencia del IntegrityService en camino caliente:** usar clasificador rápido/ligero; cachear; medir p95.
- **Parsing de PDFs heterogéneos:** OCR fallback; cola async; mensajes de error claros (UX §7).
- **Costos LLM/embeddings:** métricas por proyecto; modelos por tier; caching de prompts.
- **RLS/aislamiento:** tests de no-fuga obligatorios antes de exponer datos.
- **APIs externas inestables (Crossref/OpenAlex/S2):** reintentos, circuit breaker, estado "pendiente" nunca "verificada".
