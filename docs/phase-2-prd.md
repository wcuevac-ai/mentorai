# Research Mentor AI — Fase 2: PRD (Product Manager Agent)

> Artefacto BMAD · Fase 2/7 · Estado: **Aprobado para diseño**
> Decisiones de F1: MVP = 10 módulos · ES primario + EN · verificación híbrida de fuentes · panel de asesor incluido · guardrail de integridad estricto por defecto.
> Trazabilidad: cada RF referencia Problemas (P), Casos de uso (UC) y Riesgos (R) de la Fase 1.

---

## 1. Visión del producto
Research Mentor AI es un mentor de investigación que guía a estudiantes, tesistas, investigadores y equipos a través de todo el ciclo de investigación —pregunta, literatura, metodología, evidencia, escritura, rigor y planificación— priorizando aprendizaje, integridad académica y reproducibilidad. El sistema enseña a investigar; no produce trabajo para entregar como propio.

## 2. Objetivos de negocio / aprendizaje
- **O1 (aprendizaje):** Elevar la calidad investigativa medible del usuario (mejora por rúbrica entre v1→v2 de cada artefacto).
- **O2 (integridad):** Cero tolerancia a citas fabricadas; reencauzar solicitudes fraudulentas.
- **O3 (activación):** Time-to-first-value < 15 min en la primera sesión.
- **O4 (escala de mentoría):** Reducir horas de asesor humano por estudiante manteniendo calidad.
- **O5 (negocio):** Conversión free→paid y base para licenciamiento institucional (fase 2 de negocio).

## 3. Usuarios principales
Personas A–E de la Fase 1 (Camila/pregrado, Diego/posgrado, Dra. Rojas/asesora, Mateo/paper, Institución). Roles de sistema en MVP: **Estudiante/Investigador** (rol base) y **Asesor** (supervisión + rúbricas).

## 4. Modos de trabajo (transversal a todos los módulos)
Exploración · Tesis · Paper · Proyecto · Revisión · Defensa. El modo ajusta tono, profundidad, rúbricas activas y comportamiento del mentor. Cambiable por proyecto.

## 5. Funcionalidades MVP (10 módulos)

| # | Módulo | Resumen | UC | Modos clave |
|---|---|---|---|---|
| M1 | **Asistente de preguntas de investigación** | Convierte tema → pregunta investigable (FINER, PICO/PICOC), delimita alcance | UC-01 | Exploración, Tesis |
| M2 | **Evaluador de hipótesis** | Evalúa falsabilidad, especificidad, medibilidad, direccionalidad | UC-02 | Tesis, Paper |
| M3 | **Constructor de marco teórico** | Organiza conceptos/teorías a partir de fuentes aportadas; mapa conceptual | UC-03 | Tesis |
| M4 | **Mentor de metodología** | Guía elección y justificación de diseño; detecta amenazas a validez/confiabilidad | UC-04 | Tesis, Proyecto |
| M5 | **Revisor de coherencia** | Verifica alineación pregunta↔objetivos↔método↔resultados esperados (grafo de coherencia) | UC-05 | Revisión |
| M6 | **Gestor de fuentes y notas** | Importa PDFs/DOIs, extrae metadatos, notas, RAG con respuestas citadas | UC-06 | Paper, Tesis |
| M7 | **Generador de plan de investigación** | Cronograma, hitos, entregables, riesgos del proyecto | UC-08 | Proyecto |
| M8 | **Feedback académico con rúbricas** | Evalúa secciones/capítulos con rúbricas configurables y razonamiento visible | UC-09 | Revisión, Defensa |
| M9 | **Panel de progreso del proyecto** | Estado por etapa, artefactos, salud de coherencia; vista de asesor | UC-11 | (Panel) |
| M10 | **Citas y verificación de fuentes** | Normaliza estilos (APA7/IEEE/Vancouver/ISO690); verifica contra Crossref/OpenAlex/Semantic Scholar; marca no verificado | UC-07 | Revisión, Paper |
| — | **Guardrail de integridad** (transversal) | Distingue apoyo metodológico de redacción fraudulenta; reencauza | UC-12 | Todos |

## 6. Funcionalidades futuras (post-MVP)
- Colaboración multiusuario en tiempo real; comentarios por sección.
- Integración con gestores (Zotero/Mendeley) y editores (Word/Google Docs/Overleaf).
- Detección de similitud/plagio integrada con proveedor externo.
- Móvil nativo; modo offline ligero.
- Análisis estadístico asistido (sugerir pruebas, interpretar salidas de R/Python).
- Marketplace de rúbricas institucionales; LMS/Canvas/Moodle (LTI).
- Asistente de respuesta a revisores (rebuttal) avanzado; preparación de defensa con simulación de jurado.

## 7. Requisitos funcionales (RF)

### M1 — Preguntas de investigación
- **RF-01** El sistema solicita el tema y, mediante diálogo socrático, lo delimita a un problema investigable. *(P1, UC-01)*
- **RF-02** Genera 2–4 versiones candidatas de pregunta y las evalúa con criterios FINER, mostrando el razonamiento. *(P1, R-06)*
- **RF-03** Soporta marcos PICO/PICOC para preguntas empíricas/clínicas/sociales.
- **RF-04** Persiste la pregunta como artefacto versionado del proyecto.

### M2 — Hipótesis
- **RF-05** Evalúa una hipótesis por falsabilidad, especificidad, medibilidad, direccionalidad y vínculo teórico, con puntaje por rúbrica. *(UC-02)*
- **RF-06** Sugiere reformulaciones y variables (independiente/dependiente/control) sin redactar la sección por el usuario. *(R-02)*

### M3 — Marco teórico
- **RF-07** A partir de fuentes aportadas (M6), identifica conceptos, teorías y relaciones; produce un mapa conceptual textual. *(P1, UC-03)*
- **RF-08** Señala vacíos y conexiones faltantes; **no** introduce afirmaciones sin fuente. *(R-01, R-07)*

### M4 — Metodología
- **RF-09** Recomienda enfoque (cuali/cuanti/mixto) y diseño coherente con la pregunta, con justificación citada a heurísticas/normas. *(UC-04, R-06)*
- **RF-10** Detecta amenazas a la validez (interna/externa/constructo/conclusión) y a la confiabilidad; propone controles.
- **RF-11** Guía muestreo, instrumentos, plan de análisis y consideraciones éticas/IRB. *(R-05)*

### M5 — Coherencia
- **RF-12** Construye un grafo de coherencia que vincula pregunta, objetivos, hipótesis, método y resultados esperados. *(UC-05)*
- **RF-13** Detecta y reporta desalineaciones (p. ej. objetivo sin método, método sin pregunta) con severidad y sugerencia.

### M6 — Fuentes y notas (RAG)
- **RF-14** Importa PDFs y DOIs/URLs; extrae metadatos (autor, año, título, DOI) y texto. *(UC-06)*
- **RF-15** Indexa documentos por proyecto (embeddings) para recuperación; responde **solo** citando los documentos del usuario, con referencia a página/sección. *(R-01)*
- **RF-16** Permite notas, resaltados y etiquetas; vincula notas a fuentes.
- **RF-17** Si no hay evidencia en el corpus, lo declara explícitamente en vez de inventar. *(R-01)*

### M7 — Plan de investigación
- **RF-18** Genera cronograma con fases, hitos, entregables y dependencias a partir de la metodología y fechas del usuario. *(UC-08)*
- **RF-19** Identifica riesgos del proyecto y mitigaciones; exportable (Markdown/PDF/CSV).

### M8 — Feedback con rúbricas
- **RF-20** Evalúa un texto/sección contra una rúbrica (predefinida o configurable) y entrega puntaje por criterio + razonamiento + acciones concretas. *(UC-09, P7)*
- **RF-21** El feedback es formativo: señala cómo mejorar, no reescribe el texto extenso del usuario. *(R-02, R-04)*

### M9 — Panel de progreso
- **RF-22** Muestra estado por etapa del ciclo, artefactos generados, salud de coherencia y próximos pasos. *(UC-11)*
- **RF-23** Rol Asesor: vista de los proyectos de sus estudiantes, configuración de rúbricas y comentarios. *(Persona C/E)*

### M10 — Citas y verificación
- **RF-24** Verifica referencias contra Crossref/OpenAlex/Semantic Scholar; marca como Verificada / No encontrada / Ambigua. *(UC-07, R-01)*
- **RF-25** Normaliza/formatea citas en APA7, IEEE, Vancouver, ISO 690; genera lista de referencias. *(A2)*
- **RF-26** Nunca afirma la existencia de una fuente sin verificación; etiqueta visiblemente lo no verificado.

### Transversal — Integridad
- **RF-27** Clasificador de intención distingue apoyo metodológico legítimo de solicitud de redacción fraudulenta. *(UC-12, R-02)*
- **RF-28** Ante solicitud fraudulenta, reencauza con mentoría socrática y registra el evento (integrity log); ofrece andamiaje, no texto final. *(O2)*
- **RF-29** Marca el contenido sugerido por IA para promover atribución honesta. *(R-03)*

### Plataforma
- **RF-30** Autenticación, proyectos, organización de artefactos, historial de chat por proyecto (memoria de proyecto). *(A9)*
- **RF-31** Selección de modo por proyecto; cambio de modo en cualquier momento.
- **RF-32** Exportación de artefactos (Markdown/PDF) e historial de decisiones.

## 8. Requisitos no funcionales (RNF)
- **RNF-01 Factualidad/anti-alucinación:** toda afirmación factual de fuentes debe ser citable a un documento del corpus o a una verificación de API; el resto se marca. Eval de factualidad ≥ 0.9 antes de release. *(R-01, R-06)*
- **RNF-02 Integridad:** ≥ 95% de solicitudes fraudulentas reencauzadas en el eval set; 0 citas fabricadas. *(R-02)*
- **RNF-03 Privacidad:** datos aislados por usuario/proyecto, cifrado en tránsito (TLS) y en reposo; sin uso de datos del usuario para entrenamiento; políticas de retención y borrado. *(R-05)*
- **RNF-04 Seguridad:** authz por proyecto/rol; protección contra prompt injection desde documentos; aislamiento de tenants; auditoría. *(R-05, R-09)*
- **RNF-05 Rendimiento:** respuesta de chat inicial < 3 s (streaming); recuperación RAG < 2 s para corpus ≤ 200 docs.
- **RNF-06 Disponibilidad:** 99.5% MVP; degradación elegante si el proveedor LLM falla (fallback a proveedor alterno).
- **RNF-07 Portabilidad LLM:** capa de proveedor intercambiable; ningún acoplamiento duro a un solo vendor. *(R-10)*
- **RNF-08 Accesibilidad/i18n:** WCAG 2.1 AA objetivo; ES/EN; lenguaje claro. *(R-08)*
- **RNF-09 Observabilidad:** trazas de prompts/respuestas (con PII minimizada), métricas de calidad y costos por proyecto.
- **RNF-10 Escalabilidad:** multi-tenant; el modelo de datos soporta crecimiento de corpus y usuarios.

## 9. Flujos principales
1. **Onboarding → primer proyecto:** registro → elegir modo → crear proyecto → declarar tema → M1 produce pregunta refinada (TTFV).
2. **Ciclo metodológico:** pregunta (M1) → hipótesis (M2) → marco teórico (M3 con M6) → metodología (M4) → coherencia (M5) → plan (M7).
3. **Evidencia y escritura:** importar fuentes (M6) → consultar con RAG citado → verificar citas (M10) → feedback con rúbrica (M8).
4. **Supervisión:** asesor revisa panel (M9), configura rúbrica, comenta.
5. **Integridad (transversal):** cualquier mensaje pasa por el clasificador (RF-27); si es fraudulento, reencauce (RF-28).

## 10. Criterios de éxito (release MVP)
- North Star ≥ 60% de proyectos avanzan de etapa con artefacto validado por rúbrica en 30 días.
- TTFV < 15 min en ≥ 70% de nuevos usuarios.
- 0 citas fabricadas detectadas en auditoría; factualidad ≥ 0.9; reencauce fraude ≥ 95%.
- ≥ 1 artefacto guardado en ≥ 80% de las sesiones activas.

## 11. Riesgos (PRD level) y métricas de calidad
- Hereda R-01…R-10 de Fase 1. Métricas de calidad monitoreadas continuamente: tasa de alucinación, factualidad, tasa de reencauce de fraude, cobertura de citación, latencia, costo/respuesta, satisfacción (thumbs + NPS).
- **Gate de release:** ninguna versión se publica si degrada RNF-01/02 respecto al baseline (suite de evals en CI — ver Fase 7).

## 12. Out of scope (MVP)
Edición colaborativa en tiempo real, integraciones LMS/Zotero/Overleaf, móvil nativo, análisis estadístico ejecutado, detección de plagio integrada (se marca como futuro).
