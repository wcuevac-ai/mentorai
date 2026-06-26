# Research Mentor AI — Roadmap MVP, Riesgos y Mitigaciones

> Cierre del paquete BMAD. Consolida cronograma e inventario de riesgos con trazabilidad a las 7 fases.

---

## 1. Roadmap MVP (6 sprints ≈ 12 semanas, sprints de 2 semanas)

| Sprint | Tema | Entregables | Épicas/Historias | Hito |
|---|---|---|---|---|
| 0 | Andamiaje | Monorepo, CI, docker-compose, migración inicial | — | Repo ejecutable |
| 1 | Fundaciones | Auth/roles, proyectos/modos, capa LLM, memoria, chat shell | E0, US-1.1 | Login + chat básico |
| 2 | Integridad + M1 | Guardrail de integridad, asistente de preguntas | E1, E2 | **TTFV: primera pregunta** |
| 3 | Fuentes/RAG + Citas | Ingesta PDFs, RAG citado, verificación de citas | E5, E6 | Respuestas citadas + verificación |
| 4 | Metodología + Coherencia | Grafo de coherencia, mentor de metodología | E4 | Coherencia y método |
| 5 | Hipótesis/Marco + Feedback | M2, M3, feedback con rúbricas | E3, E7 | Feedback académico |
| 6 | Plan + Panel/Asesor + Export/i18n | Plan, panel de progreso, rol asesor, export, ES/EN, endurecer evals | E8, E9, E10 | **MVP completo (10 módulos)** |

**Beta cerrada** tras Sprint 6: cohorte de tesistas + 2–3 asesores; medir North Star, TTFV, integridad y factualidad antes de apertura general.

### Post-MVP (trimestres siguientes)
- T+1: Integraciones (Zotero/Mendeley, Word/Docs/Overleaf), detección de plagio, mejoras de defensa/simulación de jurado.
- T+2: Colaboración en tiempo real, LMS/LTI (Canvas/Moodle), análisis estadístico asistido.
- T+3: Móvil nativo, marketplace de rúbricas institucionales, panel institucional/analytics de programa.

## 2. Inventario consolidado de riesgos y mitigaciones

### Riesgos de producto/éticos (de Fase 1)
| ID | Riesgo | Sev | Mitigación | Verificación (QA) |
|---|---|---|---|---|
| R-01 | Alucinación de fuentes | Crítica | RAG estricto con cita obligatoria; verificación Crossref/OpenAlex/S2; etiqueta no verificado | Eval alucinación=0; groundedness |
| R-02 | Fraude académico | Crítica | IntegrityService en camino caliente; reencauce socrático; sin texto final extenso | Eval reencauce ≥95% |
| R-03 | Atribución indebida | Alta | Badge "Sugerido por IA"; promover paráfrasis/comprensión | Test render + revisión |
| R-04 | Dependencia / pérdida de pensamiento crítico | Alta | Andamiaje decreciente; check de comprensión; feedback formativo no-reescritura | Revisión UX; AC US-7.2 |
| R-05 | Privacidad de datos sensibles/IRB | Alta | Cifrado, RLS, sin entrenamiento, retención/borrado | Tests de privacidad §8 |
| R-06 | Consejo metodológico erróneo con autoridad | Alta | Citar normas/heurísticas; marcar incertidumbre; recomendar validar con asesor | Eval factualidad metod. ≥0.9 |
| R-07 | Plagio en sugerencias | Alta | Preferir paráfrasis con cita; nunca presentar fuente como propia | Anti-aluc/cita test |
| R-08 | Inequidad de acceso/idioma | Media | ES/EN; lenguaje claro; modo bajo recursos | a11y/i18n CI |
| R-09 | Mal uso institucional/vigilancia | Media | Transparencia y consentimiento de vista de asesor | Test consentimiento |
| R-10 | Deriva de calidad entre proveedores LLM | Media | Capa intercambiable + suite de evals que bloquea releases | Gate CI |

### Riesgos técnicos/de implementación (de Fases 4 y 6)
| ID | Riesgo | Mitigación |
|---|---|---|
| RT-01 | Latencia del guardrail de integridad en cada turno | Clasificador ligero/rápido; caché; medir p95 |
| RT-02 | Parsing heterogéneo de PDFs (escaneados/sin texto) | OCR fallback; cola async; errores claros |
| RT-03 | Inestabilidad de APIs académicas externas | Reintentos, circuit breaker, estado "pendiente" (nunca "verificada") |
| RT-04 | Costos de LLM/embeddings | Tiers por tarea; caching de prompts; métricas por proyecto |
| RT-05 | Aislamiento multi-tenant (RLS) | Tests de no-fuga obligatorios antes de exponer datos |
| RT-06 | Complejidad políglota (TS+Py) | Devcontainer, Taskfile, contratos de API tipados (`packages/shared`) |
| RT-07 | Prompt injection desde documentos | Tratar texto de docs como datos no confiables; guardrails; red-team |

## 3. Métricas de éxito del MVP (recordatorio)
- North Star ≥ 60% proyectos avanzan de etapa con artefacto validado por rúbrica (30 días).
- TTFV < 15 min en ≥ 70% de nuevos usuarios.
- Integridad: 0 citas fabricadas · reencauce fraude ≥ 95% · factualidad ≥ 0.9.
- ≥ 1 artefacto guardado en ≥ 80% de sesiones activas.

## 4. Supuestos abiertos a revalidar antes de construir
- Verificación de citas: confirmar acceso/uso de APIs (límites de tasa, términos).
- Proveedor LLM principal y presupuesto de costos por usuario activo.
- Normas de citación prioritarias por disciplina de la primera cohorte.
