# Research Mentor AI — Fase 4: Architecture Document (Architect Agent)

> Artefacto BMAD · Fase 4/7 · Trazabilidad: RF/RNF de Fase 2, pantallas de Fase 3.

---

## 1. Tech Stack recomendado
| Capa | Elección | Justificación / trade-off |
|---|---|---|
| Frontend | **Next.js 14+ (App Router) + TypeScript + Tailwind + shadcn/ui** | SSR/streaming para chat, ecosistema maduro. |
| Estado/datos cliente | TanStack Query + Zustand | Cache de servidor + estado UI ligero. |
| Backend | **FastAPI (Python 3.12)** | Ecosistema IA/RAG (LangChain/LlamaIndex, pgvector, parsing de PDFs) más rico en Python; tipado con Pydantic. *Trade-off:* dos lenguajes (TS+Py) vs. un solo Node — se acepta por el peso del stack de IA. |
| Cola/async | Celery + Redis (o Arq) | Ingesta de documentos, embeddings y verificación de citas en background. |
| DB | **PostgreSQL 16** | Relacional + JSONB; una sola base para datos y vectores. |
| Vector DB | **pgvector** (MVP) → Qdrant (si escala) | Empezar en Postgres reduce ops; migración a Qdrant si el corpus crece. *Trade-off:* pgvector más simple, Qdrant mejor a gran escala. |
| Auth | **Clerk** (MVP) o Auth.js | Roles, orgs, MFA listos; menos código de seguridad propio. *Trade-off:* vendor vs. control. |
| Storage | **S3-compatible** (AWS S3 / Cloudflare R2 / MinIO) | PDFs y exportables. |
| LLM layer | **Capa de proveedor intercambiable** (interfaz `LLMProvider`); **Claude (Opus/Sonnet) como principal** | RNF-07: sin acoplamiento; fallback de proveedor (RNF-06). |
| Embeddings | Proveedor configurable (p. ej. Voyage/OpenAI/local) detrás de interfaz | Portabilidad; coste/calidad ajustables. |
| Verificación de citas | Crossref + OpenAlex + Semantic Scholar APIs | Fuentes abiertas; sin scraping con copyright (A2). |
| Evals/CI | Suite propia + pytest + Promptfoo/Ragas-style harness | Gate de calidad/factualidad/seguridad (Fase 7). |
| Observabilidad | OpenTelemetry + Langfuse (trazas LLM) + Sentry | RNF-09. |
| Infra | Docker + (Fly.io/Render/AWS ECS) ; IaC con Terraform | Portable, multi-tenant. |

## 2. Diagrama textual de arquitectura
```
┌──────────────────────────────────────────────────────────────────────┐
│                         Cliente (Next.js)                              │
│  Chat (stream)  Fuentes  Artefactos  Coherencia  Feedback  Citas  Panel│
└───────────────┬───────────────────────────────────────────────────────┘
                │ HTTPS (JWT de Clerk)
┌───────────────▼───────────────────────────────────────────────────────┐
│                        API Gateway (FastAPI)                           │
│  AuthN/Z · Rate limit · Validación (Pydantic) · Routing                │
├────────────────────────────────────────────────────────────────────────┤
│  Servicios de dominio                                                  │
│  ├─ ProjectService / ArtifactService (memoria de proyecto)            │
│  ├─ MentorService  ──▶ Orquestador de IA (agentes por módulo M1–M10)  │
│  ├─ RAGService     ──▶ ingest, chunk, embed, retrieve (cita obligada) │
│  ├─ CitationService──▶ Crossref/OpenAlex/SemanticScholar + formato    │
│  ├─ CoherenceService──▶ grafo pregunta↔objetivos↔método↔resultados    │
│  ├─ RubricService / FeedbackService                                   │
│  └─ IntegrityService──▶ clasificador intención + reencauce + log      │
├────────────────────────────────────────────────────────────────────────┤
│  Plataforma de IA                                                      │
│  ├─ LLMProvider (interfaz)  ─▶ Claude (principal) | fallback          │
│  ├─ EmbeddingProvider (interfaz)                                       │
│  ├─ Guardrails (input/output): anti prompt-injection, anti-aluc.,     │
│  │   integridad, PII                                                    │
│  └─ Quality Evaluator (LLM-as-judge + reglas) → acepta/rechaza         │
├──────────────┬─────────────────────┬───────────────┬───────────────────┤
│  PostgreSQL  │  pgvector            │  Redis/Celery │  S3 (PDFs/export) │
│ (relacional) │ (embeddings/proyecto)│  (jobs async) │                   │
└──────────────┴─────────────────────┴───────────────┴───────────────────┘
        │                                   ▲
        └─ APIs externas: Crossref · OpenAlex · Semantic Scholar ─┘
```

## 3. Componentes principales
- **MentorService / Orquestador de IA:** enruta cada turno al "agente de módulo" (M1–M10) según módulo y modo activos; compone prompt con memoria de proyecto + artefactos + (si aplica) contexto RAG. Aplica guardrails de entrada y salida.
- **RAGService:** pipeline ingest → extracción de texto (PDF parser + OCR fallback) → chunking → embeddings → pgvector; recuperación con re-ranking; **regla dura: respuestas con cita a documento/página o declaración de "sin evidencia"** (RF-15/17).
- **CitationService:** resuelve DOIs/metadatos contra APIs; estados Verificada/No encontrada/Ambigua; formateo APA7/IEEE/Vancouver/ISO690.
- **CoherenceService:** mantiene el grafo de coherencia; valida reglas (todo objetivo→método, etc.) y emite alertas con severidad.
- **IntegrityService:** clasificador de intención (apoyo vs. fraude) + política de reencauce + integrity log; corre en cada turno (RF-27/28).
- **Quality Evaluator:** evalúa salidas (factualidad, seguridad, formato) antes de mostrarlas en flujos sensibles; en CI alimenta el gate de release.
- **LLMProvider / EmbeddingProvider:** interfaces con implementaciones por vendor; selección y fallback configurables.

## 4. Modelo de datos (entidades núcleo)
```
User(id, email, role[student|researcher|advisor], locale, created_at)
Organization(id, name)                         -- futuro institucional
Membership(user_id, org_id, role)
Project(id, owner_id, title, mode[exploration|thesis|paper|project|review|defense],
        discipline, citation_style, created_at, updated_at)
ProjectMember(project_id, user_id, role[owner|advisor|collaborator])
Artifact(id, project_id, type[question|hypothesis|framework|methodology|plan|...],
         content_json, version, created_by, created_at)          -- versionado
ChatThread(id, project_id, module, mode)
Message(id, thread_id, role[user|mentor|system], content, reasoning_json,
        ai_generated_flag, created_at)
Source(id, project_id, title, authors, year, doi, url, file_key, meta_json,
       verification_status[verified|not_found|ambiguous|pending])
SourceChunk(id, source_id, project_id, text, page, embedding vector)   -- pgvector
Note(id, source_id, project_id, text, anchor, tags[])
Rubric(id, scope[system|org|project], name, criteria_json)
Evaluation(id, project_id, artifact_id|message_id, rubric_id, scores_json,
           rationale, created_at)
CoherenceGraph(id, project_id, nodes_json, edges_json, alerts_json, updated_at)
Citation(id, project_id, source_id|raw, style, formatted, status)
IntegrityEvent(id, project_id, user_id, message_id, classification,
               action[reframed|allowed|blocked], created_at)
EvalRun(id, suite, model, metrics_json, passed, created_at)   -- gate de CI
AuditLog(id, actor_id, action, target, created_at)
```
Índices: `SourceChunk.embedding` (ivfflat/hnsw), claves foráneas por `project_id` para aislamiento; RLS de Postgres por tenant.

## 5. API endpoints (representativos, REST + SSE para streaming)
```
Auth via Clerk (JWT); todos los endpoints validan pertenencia al proyecto.

POST   /projects                         crear proyecto (modo, disciplina, estilo)
GET    /projects / GET /projects/{id}
PATCH  /projects/{id}                     cambiar modo, etc.

POST   /projects/{id}/chat                enviar turno  (SSE stream de respuesta)
GET    /projects/{id}/threads/{tid}/messages

GET    /projects/{id}/artifacts           listar/versionar artefactos
POST   /projects/{id}/artifacts           guardar artefacto (pregunta, hipótesis…)

POST   /projects/{id}/sources             importar PDF (multipart) / DOI / URL  -> job
GET    /projects/{id}/sources             estado de ingesta + metadatos
POST   /projects/{id}/sources/query       consulta RAG (respuesta citada)
POST   /projects/{id}/notes

POST   /projects/{id}/coherence/evaluate  recomputar grafo + alertas
GET    /projects/{id}/coherence

POST   /projects/{id}/feedback            evaluar texto/sección con rúbrica
GET    /projects/{id}/rubrics  POST /rubrics

POST   /projects/{id}/citations/verify    verificar contra Crossref/OpenAlex/S2
POST   /projects/{id}/citations/format    formatear estilo

GET    /projects/{id}/progress            panel (estados por etapa)
POST   /projects/{id}/plan                generar/exportar plan

POST   /integrity/classify                (interno) intención del turno
GET    /projects/{id}/export              Markdown/PDF
```

## 6. Motor de IA, RAG y memoria
- **Orquestación:** un agente por módulo con system-prompt especializado (rol mentor + reglas de integridad + reglas de citación). Patrón: *retrieve → reason → cite → critique (self-check) → respond*.
- **RAG (alcance estricto):** solo recupera del corpus del proyecto; cada afirmación factual referenciada a `SourceChunk` (documento + página). Si la recuperación no respalda la afirmación → respuesta declara la ausencia de evidencia (RF-17). Anti prompt-injection: el texto de documentos se trata como datos no confiables (delimitado, sin ejecutar instrucciones embebidas).
- **Memoria por proyecto:** artefactos versionados + resumen acumulativo del hilo + grafo de coherencia se inyectan como contexto; no se mezcla memoria entre proyectos/usuarios (aislamiento RNF-03).
- **Evaluación de calidad de respuestas:** capa `Quality Evaluator` (reglas + LLM-judge) verifica factualidad/seguridad/formato; respuestas que no pasan se regeneran o se degradan a "necesito más información".

## 7. Seguridad y privacidad
- AuthZ por proyecto/rol; **RLS en Postgres** por tenant; aislamiento de corpus por proyecto.
- Cifrado TLS en tránsito y en reposo (DB + S3); secretos en gestor (no en repo).
- **Sin entrenamiento con datos del usuario**; retención configurable y borrado a solicitud (RNF-03).
- Guardrails contra prompt injection desde documentos; sanitización de salidas; rate limiting; auditoría (AuditLog).
- PII minimizada en trazas de observabilidad; consentimiento y transparencia para vista de asesor (R-09).

## 8. Decisiones técnicas y trade-offs (ADR resumidos)
- **ADR-01 FastAPI (Python) sobre Node** para backend: prioriza ecosistema IA/RAG; coste = políglota TS+Py.
- **ADR-02 pgvector primero, Qdrant después:** menos infra al inicio; plan de migración si el corpus/QPS crece.
- **ADR-03 Capa LLM intercambiable con Claude principal:** evita lock-in (RNF-07) y habilita fallback (RNF-06).
- **ADR-04 Citación como servicio de primera clase con estados explícitos:** convierte la honestidad de fuentes en invariante del sistema (R-01).
- **ADR-05 IntegrityService en el camino caliente de cada turno:** la integridad es requisito, no plugin (R-02); coste = latencia, mitigada con clasificador ligero/rápido.
- **ADR-06 Gate de evals en CI:** ninguna release degrada factualidad/integridad (Fase 7).
