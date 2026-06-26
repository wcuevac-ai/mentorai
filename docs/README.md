# Research Mentor AI — Paquete de Planificación BMAD

Mentor de investigación conversacional que acompaña a estudiantes, tesistas, investigadores y equipos académicos en todo el ciclo de investigación —pregunta, literatura, metodología, evidencia, escritura, rigor y planificación— priorizando **aprendizaje, integridad académica, citación responsable, reproducibilidad y pensamiento crítico**. Enseña a investigar; no produce trabajo para entregar como propio.

## Estado del proyecto
Planificación completa (Fases 1–7 BMAD). Decisiones clave aprobadas:
- **MVP = los 10 módulos** · ES primario + EN · verificación híbrida de fuentes · panel de asesor incluido · guardrail de integridad estricto por defecto.

## Índice del paquete (artefactos)
| # | Documento | Fase / Agente |
|---|---|---|
| 1 | [Product Brief, Personas, Problemas, Métricas, Riesgos](./phase-1-product-brief.md) | F1 · Analyst |
| 2 | [PRD](./phase-2-prd.md) | F2 · Product Manager |
| 3 | [UX Specification](./phase-3-ux-spec.md) | F3 · UX |
| 4 | [Architecture Document](./phase-4-architecture.md) | F4 · Architect |
| 5 | [Épicas e Historias de Usuario](./phase-5-epics-stories.md) | F5 · Scrum Master |
| 6 | [Implementation Plan](./phase-6-implementation-plan.md) | F6 · Developer |
| 7 | [QA / Test Strategy](./phase-7-qa-strategy.md) | F7 · QA/Test Architect |
| 8 | [Roadmap MVP + Riesgos y Mitigaciones](./roadmap-and-risks.md) | Cierre |

## Trazabilidad
Problemas (F1) → Casos de uso (F1) → Requisitos RF/RNF (F2) → Componentes (F4) → Épicas/Historias (F5) → Tareas (F6) → Pruebas (F7). Riesgos R-01…R-10 (F1) → RNF (F2) + estrategia QA (F7).

## Invariantes del producto (no negociables)
1. **Nunca inventar fuentes.** Citar al corpus/API o etiquetar "no verificado".
2. **Mentoría, no sustitución.** Reencauzar solicitudes de redacción fraudulenta.
3. **Razonamiento visible** en cada recomendación.
4. **Privacidad y aislamiento** por proyecto; sin entrenamiento con datos del usuario.
5. **Gate de evals**: ninguna release degrada factualidad ni integridad.

## Stack (resumen)
Next.js · FastAPI (Python) · PostgreSQL + pgvector · Clerk · S3-compatible · capa LLM intercambiable (Claude principal) · Crossref/OpenAlex/Semantic Scholar para verificación · suite de evals como gate de CI.
