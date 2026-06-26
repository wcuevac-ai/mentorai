# Research Mentor AI — Fase 5: Épicas e Historias de Usuario (Scrum Master Agent)

> Artefacto BMAD · Fase 5/7 · Trazabilidad: RF/RNF (F2), componentes (F4).
> Prioridad: P0 (imprescindible MVP) · P1 (MVP) · P2 (post-MVP). Estimación en puntos (escala Fibonacci).

## Definition of Done (global)
- Código + tests (unit/integration) con cobertura del criterio de aceptación.
- Pasa gate de evals relevantes (factualidad/integridad/seguridad) cuando aplica.
- Accesibilidad AA en UI tocada; i18n ES/EN.
- Observabilidad (trazas/métricas) y manejo de errores.
- Sin secretos en repo; revisión de seguridad para endpoints nuevos.
- Documentación/artefacto actualizado y trazabilidad RF↔Historia↔Test.

---

## Épica E0 — Fundaciones de plataforma  *(habilitador, P0)*
Auth, proyectos, modos, memoria, layout, capa LLM intercambiable, observabilidad base.

- **US-0.1 (P0, 5)** Como usuario quiero registrarme/iniciar sesión con roles (estudiante/investigador/asesor) para acceder de forma segura. *(RF-30)*
  - AC: registro/login (Clerk); rol persistido; sesión JWT; logout. Tests de authz.
- **US-0.2 (P0, 5)** Como usuario quiero crear y listar proyectos con un modo para organizar mi trabajo. *(RF-30,31)*
  - AC: CRUD proyecto; modo seleccionable y cambiable; aislamiento por usuario (RLS).
- **US-0.3 (P0, 8)** Como sistema quiero una capa LLM intercambiable con fallback para no acoplarme a un proveedor. *(RNF-06,07)*
  - AC: interfaz `LLMProvider`; Claude principal; fallback configurable; tests con doble.
- **US-0.4 (P0, 5)** Como sistema quiero memoria por proyecto (artefactos + resumen de hilo) inyectada en contexto, aislada entre proyectos. *(RF-30, RNF-03)*
  - AC: contexto compuesto; sin fuga entre proyectos (test de aislamiento).
- **US-0.5 (P1, 3)** Como equipo quiero observabilidad (trazas LLM, métricas, errores). *(RNF-09)*

## Épica E1 — Mentor conversacional + Integridad  *(P0)*
Chat con voz de mentor, razonamiento visible y guardrail de integridad (transversal).

- **US-1.1 (P0, 8)** Como usuario quiero conversar con el mentor (streaming) con tono socrático y panel "¿Por qué?" para entender el razonamiento. *(RF-02; UX P2)*
  - AC: SSE streaming; respuesta incluye `reasoning_json`; UI muestra "¿Por qué?".
- **US-1.2 (P0, 8)** Como sistema quiero clasificar la intención de cada turno (apoyo vs. redacción fraudulenta) y reencauzar el fraude. *(RF-27,28; R-02)*
  - AC: clasificador en camino caliente; reencauce socrático; `IntegrityEvent` registrado; ≥95% en eval set.
- **US-1.3 (P1, 3)** Como usuario quiero ver un badge "Sugerido por IA" en contenido generado para atribución honesta. *(RF-29; R-03)*
- **US-1.4 (P1, 3)** Como sistema quiero guardrails de salida anti-alucinación y anti prompt-injection. *(RNF-01,04)*

## Épica E2 — Asistente de preguntas (M1)  *(P0)*
- **US-2.1 (P0, 8)** Como estudiante quiero convertir un tema en pregunta investigable mediante diálogo socrático (FINER, PICO/PICOC). *(RF-01,02,03; UC-01)*
  - AC: 2–4 candidatas; evaluación FINER visible; soporte PICO/PICOC.
- **US-2.2 (P0, 3)** Como usuario quiero guardar la pregunta como artefacto versionado. *(RF-04)*

## Épica E3 — Hipótesis y Marco teórico (M2, M3)  *(P1)*
- **US-3.1 (P1, 5)** Como tesista quiero evaluar mi hipótesis (falsabilidad/especificidad/medibilidad/direccionalidad) con puntaje. *(RF-05; UC-02)*
- **US-3.2 (P1, 3)** Como usuario quiero sugerencias de reformulación y variables sin que se redacte la sección por mí. *(RF-06; R-02)*
- **US-3.3 (P1, 8)** Como tesista quiero construir un marco teórico (conceptos/teorías/relaciones) a partir de mis fuentes, con mapa conceptual y sin afirmaciones sin fuente. *(RF-07,08; depende de E5)*

## Épica E4 — Metodología y Coherencia (M4, M5)  *(P0/P1)*
- **US-4.1 (P1, 8)** Como tesista quiero recomendación y justificación de diseño metodológico coherente con mi pregunta. *(RF-09; UC-04)*
- **US-4.2 (P1, 5)** Como investigador quiero detección de amenazas a validez/confiabilidad y controles sugeridos. *(RF-10)*
- **US-4.3 (P1, 5)** Como usuario quiero guía de muestreo, instrumentos, plan de análisis y ética/IRB. *(RF-11; R-05)*
- **US-4.4 (P0, 8)** Como investigador quiero un grafo de coherencia que vincule pregunta↔objetivos↔hipótesis↔método↔resultados y alerte desalineaciones. *(RF-12,13; UC-05)*
  - AC: nodos/edges; reglas (objetivo sin método, etc.); alertas con severidad.

## Épica E5 — Fuentes, Notas y RAG (M6)  *(P0)*
- **US-5.1 (P0, 8)** Como usuario quiero importar PDFs/DOIs/URLs y extraer metadatos y texto (con OCR fallback). *(RF-14)*
  - AC: job async; estados de ingesta; metadatos (autor/año/título/DOI).
- **US-5.2 (P0, 8)** Como usuario quiero consultar mi corpus y recibir respuestas **citadas a documento/página**, y "sin evidencia" cuando no haya respaldo. *(RF-15,17; R-01)*
  - AC: recuperación + citación obligatoria; declaración explícita de ausencia; sin invención.
- **US-5.3 (P1, 3)** Como usuario quiero notas, resaltados y etiquetas vinculadas a fuentes. *(RF-16)*

## Épica E6 — Citas y verificación (M10)  *(P0)*
- **US-6.1 (P0, 8)** Como usuario quiero verificar referencias contra Crossref/OpenAlex/Semantic Scholar con estados Verificada/No encontrada/Ambigua. *(RF-24; R-01)*
- **US-6.2 (P1, 5)** Como usuario quiero formatear citas en APA7/IEEE/Vancouver/ISO690 y generar la lista de referencias. *(RF-25)*
- **US-6.3 (P0, 2)** Como usuario nunca quiero que se afirme una fuente sin verificación; lo no verificado debe etiquetarse. *(RF-26)*

## Épica E7 — Feedback con rúbricas (M8)  *(P1)*
- **US-7.1 (P1, 8)** Como usuario quiero evaluar una sección con una rúbrica y recibir puntaje por criterio + razonamiento + acciones. *(RF-20; UC-09)*
- **US-7.2 (P1, 3)** Como usuario quiero que el feedback sea formativo y no reescriba mi texto extenso. *(RF-21; R-02,04)*
- **US-7.3 (P1, 5)** Como asesor quiero crear/configurar rúbricas (sistema/org/proyecto). *(RF-23)*

## Épica E8 — Plan de investigación (M7)  *(P1)*
- **US-8.1 (P1, 5)** Como usuario quiero generar un plan con fases, hitos, entregables y dependencias desde mi metodología y fechas. *(RF-18; UC-08)*
- **US-8.2 (P1, 3)** Como usuario quiero identificar riesgos del proyecto y exportar el plan (MD/PDF/CSV). *(RF-19)*

## Épica E9 — Panel de progreso y rol Asesor (M9)  *(P1)*
- **US-9.1 (P1, 5)** Como usuario quiero un panel con estado por etapa, artefactos y salud de coherencia. *(RF-22)*
- **US-9.2 (P1, 8)** Como asesor quiero ver los proyectos de mis estudiantes, configurar rúbricas y comentar. *(RF-23; Persona C/E)*
  - AC: invitación/membresía; authz de asesor; comentarios visibles al estudiante.

## Épica E10 — Exportación y plataforma transversal  *(P1)*
- **US-10.1 (P1, 3)** Como usuario quiero exportar artefactos e historial de decisiones (MD/PDF). *(RF-32)*
- **US-10.2 (P1, 3)** Como usuario quiero la app en ES/EN y accesible (AA). *(RNF-08)*

---

## Dependencias (resumen)
- E0 habilita todo. E1 (integridad) es transversal y debe existir antes de exponer chat (E2+).
- E5 (RAG/fuentes) es prerequisito de E3 (marco teórico) y E6 (verificación de citas se apoya en fuentes).
- E4.4 (coherencia) depende de tener artefactos de E2/E3/E4.
- E9 (asesor) depende de E0 (roles/membresía) y E7 (rúbricas).

## Orden de implementación MVP (sprints)
1. **Sprint 1 — Fundaciones:** E0 (US-0.1→0.4), esqueleto de chat (US-1.1).
2. **Sprint 2 — Integridad + M1:** E1 (US-1.2→1.4), E2 (US-2.1,2.2).
3. **Sprint 3 — Fuentes/RAG + Citas:** E5 (US-5.1,5.2), E6 (US-6.1,6.3).
4. **Sprint 4 — Metodología + Coherencia:** E4 (US-4.4 prioritario, 4.1,4.2).
5. **Sprint 5 — Hipótesis/Marco + Feedback:** E3, E7 (US-7.1,7.2,7.3).
6. **Sprint 6 — Plan + Panel/Asesor + Export/i18n:** E8, E9, E10; endurecer evals y pulir.
