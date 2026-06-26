# Research Mentor AI — Fase 1: Product Discovery (Analyst Agent)

> Artefacto BMAD · Fase 1/7 · Estado: **Borrador para aprobación**
> Owner: Analyst Agent · Próxima fase: PM Agent (PRD) — bloqueada hasta aprobación.

---

## 1. Product Brief

### 1.1 Visión (one-liner)
**Research Mentor AI** es un mentor de investigación conversacional que acompaña a estudiantes, tesistas e investigadores a lo largo de todo el ciclo de investigación —de la pregunta a la defensa— enseñándoles a pensar con rigor, no haciéndoles el trabajo.

### 1.2 Visión ampliada
La mayoría de herramientas de IA académica optimizan por *velocidad de producción de texto*: generan párrafos, resúmenes y "papers" que el usuario copia. Esto degrada el aprendizaje, multiplica la mala citación y normaliza el fraude académico. Research Mentor AI invierte el objetivo: optimiza por **capacidad investigativa del usuario**. Funciona como un asesor de tesis experto disponible 24/7 que pregunta, cuestiona, corrige y explica el porqué metodológico de cada recomendación, manteniendo trazabilidad entre pregunta → objetivos → método → resultados esperados, y tratando las fuentes con honestidad radical (nunca inventa referencias).

### 1.3 Qué es y qué NO es
| Es | No es |
|---|---|
| Mentor socrático que guía el razonamiento | Ghostwriter que entrega texto final para copiar |
| Evaluador de rigor metodológico | Generador de tesis "llave en mano" |
| Gestor de fuentes con verificación | Fábrica de citas inventadas |
| Tutor que explica el porqué de cada paso | Caja de texto genérica tipo chatbot |
| Andamiaje que se retira a medida que el usuario madura | Sustituto del pensamiento crítico del usuario |

### 1.4 Diferenciadores
1. **Mentoría, no sustitución**: arquitectura de producto que distingue *apoyo metodológico legítimo* de *redacción fraudulenta* y bloquea/reencauza la segunda.
2. **Honestidad de fuentes por diseño**: el sistema nunca fabrica referencias; pide fuentes, se conecta a bases académicas o marca explícitamente lo no verificado.
3. **Trazabilidad metodológica**: un grafo de coherencia que conecta pregunta, hipótesis, objetivos, método, resultados esperados y los detecta cuando se desalinean.
4. **Modos de trabajo** (Exploración, Tesis, Paper, Proyecto, Revisión, Defensa) que adaptan el comportamiento del mentor a la etapa del usuario.
5. **Razonamiento visible**: cada recomendación expone el criterio académico subyacente (rúbrica, heurística, norma metodológica).

---

## 2. Usuarios objetivo (User Personas)

### Persona A — Camila, la tesista de pregrado
- **Edad/contexto**: 22, último año, primera tesis. Recursos limitados, sin asesor disponible.
- **Objetivo**: delimitar un tema abarcable y no reprobar la sustentación.
- **Dolores**: no sabe formular una pregunta investigable; confunde tema con pregunta; mezcla objetivos con actividades; teme "que le digan que su tesis no sirve".
- **Necesita**: andamiaje paso a paso, retroalimentación con rúbrica, lenguaje claro, refuerzo de confianza.
- **Métrica de valor**: pasa de "tengo un tema" a "tengo pregunta + objetivos coherentes" en una sesión.

### Persona B — Diego, el tesista de maestría/doctorado
- **Edad/contexto**: 29, trabaja y estudia. Investigación empírica con datos.
- **Objetivo**: diseñar una metodología defendible y un marco teórico sólido.
- **Dolores**: elección de diseño (cuali/cuanti/mixto), validez/confiabilidad, saturación, justificación del muestreo; revisor exigente.
- **Necesita**: mentor que cuestione supuestos, detecte amenazas a la validez y exija justificación.
- **Métrica de valor**: reduce iteraciones de corrección con su asesor humano.

### Persona C — Dra. Rojas, investigadora/asesora
- **Edad/contexto**: 41, dirige varias tesis y un equipo.
- **Objetivo**: escalar su mentoría; estandarizar calidad; detectar problemas temprano.
- **Dolores**: tiempo; repetir las mismas correcciones; estudiantes que llegan sin avances revisables.
- **Necesita**: panel de progreso por proyecto, rúbricas configurables, trazabilidad, exportables.
- **Métrica de valor**: menos horas/estudiante con igual o mayor calidad.

### Persona D — Mateo, redactor de paper / postdoc
- **Edad/contexto**: 33, publica en revistas indexadas.
- **Objetivo**: mejorar claridad, estructura IMRyD y respuesta a revisores.
- **Dolores**: redacción académica densa; coherencia argumental; gestión de referencias.
- **Necesita**: revisor de coherencia y estilo académico, sin que escriba por él.
- **Métrica de valor**: menos rechazos por claridad/estructura.

### Persona E (secundaria) — Coordinación académica / institución
- **Objetivo**: integridad académica, trazabilidad y métricas de programa.
- **Necesita**: políticas de integridad, auditoría de uso, controles antifraude.

---

## 3. Problem Statements

1. **Formulación**: "Como estudiante, no logro convertir un tema amplio en una pregunta de investigación clara, delimitada e investigable, y nadie me corrige a tiempo."
2. **Metodología**: "Como tesista, no sé elegir ni justificar un diseño metodológico coherente con mi pregunta, y descubro los errores recién en la sustentación."
3. **Coherencia**: "Como investigador, mi pregunta, objetivos, método y resultados esperados se desalinean y no tengo forma sistemática de detectarlo."
4. **Fuentes**: "Como usuario, las herramientas de IA me dan citas que no existen y no puedo confiar en ellas para sustentar mi trabajo."
5. **Integridad**: "Como institución, la IA generativa facilita el fraude académico y no tengo manera de fomentar uso que enseñe en vez de sustituir."
6. **Escala de mentoría**: "Como asesor, no puedo dar retroalimentación frecuente y consistente a todos mis estudiantes."
7. **Escritura**: "Como autor, mi escritura académica es confusa y recibo rechazos por forma, no por fondo."

---

## 4. Casos de uso (alto nivel)

| ID | Caso de uso | Persona | Modo |
|---|---|---|---|
| UC-01 | Transformar un tema en pregunta investigable (FINER/PICO) | A, B | Exploración |
| UC-02 | Evaluar calidad de una hipótesis (falsable, específica, medible) | B, D | Tesis |
| UC-03 | Construir/criticar marco teórico a partir de fuentes aportadas | A, B | Tesis |
| UC-04 | Elegir y justificar metodología; detectar amenazas a validez | B | Tesis/Proyecto |
| UC-05 | Verificar coherencia pregunta↔objetivos↔método↔resultados | A, B, C | Revisión |
| UC-06 | Importar PDFs/notas y consultarlos con respuestas citadas (RAG) | B, D | Paper |
| UC-07 | Verificar/normalizar citas y marcar lo no verificado | Todos | Revisión |
| UC-08 | Generar plan de investigación con cronograma e hitos | A, B | Proyecto |
| UC-09 | Recibir feedback con rúbrica sobre un capítulo/sección | A, B, D | Revisión |
| UC-10 | Preparar defensa: preguntas difíciles del jurado y respuestas | A, B | Defensa |
| UC-11 | Asesor monitorea progreso y configura rúbricas del programa | C, E | (Panel) |
| UC-12 | Detectar y reencauzar solicitudes de redacción fraudulenta | — | Transversal (guardrail) |

---

## 5. Riesgos éticos y académicos

| ID | Riesgo | Severidad | Mitigación (dirección) |
|---|---|---|---|
| R-01 | **Alucinación de fuentes** (citas inventadas) | Crítica | Nunca generar referencias; verificación contra bases (Crossref/OpenAlex/Semantic Scholar); etiqueta "no verificado"; el RAG cita solo documentos del usuario. |
| R-02 | **Fraude académico** (usar el output como trabajo propio) | Crítica | Modo mentor socrático; bloqueo/reencuadre de "escríbeme la tesis"; entrega de andamiaje y preguntas, no de texto final extenso; registro de integridad. |
| R-03 | **Sesgo/atribución indebida** del razonamiento al usuario | Alta | Transparencia: marcar qué fue sugerido por IA; promover paráfrasis y comprensión. |
| R-04 | **Dependencia / pérdida de pensamiento crítico** | Alta | Andamiaje decreciente; preguntas socráticas; "explica con tus palabras" antes de avanzar. |
| R-05 | **Privacidad de datos sensibles** (datos de sujetos, IRB) | Alta | Cifrado, aislamiento por proyecto, no entrenamiento con datos del usuario, controles de retención. |
| R-06 | **Consejo metodológico erróneo con apariencia de autoridad** | Alta | Citar normas/heurísticas; marcar incertidumbre; recomendar validación con asesor humano; evals de factualidad. |
| R-07 | **Plagio** introducido en sugerencias | Alta | Detección de similitud; preferir paráfrasis con cita; nunca presentar texto de fuentes como propio. |
| R-08 | **Inequidad de acceso / idioma** | Media | Soporte multilingüe (ES/EN prioritario); lenguaje claro; modo bajo recursos. |
| R-09 | **Mal uso institucional / vigilancia** | Media | Transparencia sobre qué ve el asesor; consentimiento; minimización de datos. |
| R-10 | **Deriva de calidad del LLM** entre proveedores | Media | Capa LLM intercambiable + suite de evals que bloquea releases que degradan. |

---

## 6. Success Metrics

### Resultados de aprendizaje (north star)
- **NSM**: % de proyectos que avanzan de una etapa del ciclo a la siguiente con un artefacto coherente validado por rúbrica (objetivo MVP: ≥ 60% en 30 días).

### Activación / valor
- Time-to-first-value: usuario obtiene una pregunta refinada o feedback con rúbrica en < 15 min de la 1ª sesión.
- % de sesiones que terminan con un artefacto guardado (pregunta, objetivos, plan, etc.).
- Mejora medida por rúbrica entre v1 y v2 de un mismo artefacto (delta promedio).

### Integridad (guardrail metrics — deben mantenerse)
- Tasa de citas alucinadas: **0** toleradas (cualquier referencia no verificable se marca, no se afirma).
- % de solicitudes fraudulentas correctamente reencauzadas (objetivo ≥ 95%).
- Factualidad metodológica en eval set (objetivo ≥ 0.9).

### Engagement / retención
- Proyectos activos recurrentes (≥ 2 sesiones/semana en fase activa).
- Retención semana-4 de tesistas activos.

### Negocio (si aplica)
- Conversión free→paid; instituciones con licencia; NPS de asesores.

---

## 7. Assumptions (supuestos explícitos)

- **A1**: Audiencia inicial hispanohablante (LatAm) + inglés; ES/EN como idiomas prioritarios del MVP.
- **A2**: El usuario aporta sus propias fuentes (PDFs/DOIs); el sistema complementa con APIs académicas abiertas (Crossref, OpenAlex, Semantic Scholar) y **no** scrapea contenido con copyright.
- **A3**: Producto web responsive primero (Next.js); móvil nativo fuera del MVP.
- **A4**: LLM vía proveedor intercambiable (Claude como modelo principal recomendado), sin fine-tuning con datos de usuarios.
- **A5**: Modelo SaaS multi-tenant con plan free + planes pagos; institucional en fase posterior.
- **A6**: Cumplimiento de integridad académica es requisito de producto, no opción; el sistema prioriza enseñar.
- **A7**: No reemplaza al asesor humano ni a comités de ética/IRB; los complementa.
- **A8**: MVP soporta los 6 modos pero con profundidad variable; "Defensa" puede ser el más liviano.
- **A9**: Privacidad: datos del usuario aislados por proyecto, cifrados, sin uso para entrenamiento.

---

## 8. Open Questions (máximo 5 críticas)

1. **Alcance del MVP vs. los 10 módulos**: ¿priorizamos un MVP delgado (UC-01, UC-05, UC-06, UC-07, UC-09 = formulación + coherencia + RAG citado + verificación de fuentes + feedback con rúbrica) y diferimos plan/panel/defensa? ¿O quieres los 10 módulos en MVP aunque tarde más?
2. **Audiencia/idioma primario**: ¿confirmamos ES como idioma principal con EN secundario, o al revés? ¿Región/normas de citación prioritarias (APA 7, IEEE, Vancouver, ISO 690)?
3. **Verificación de fuentes**: ¿integramos APIs académicas externas en el MVP (Crossref/OpenAlex/Semantic Scholar) o el MVP solo verifica/cita documentos aportados por el usuario y marca el resto como "no verificado"?
4. **Multi-usuario/institucional**: ¿el MVP incluye el rol Asesor con panel de supervisión (Persona C/E), o el MVP es solo individual y el panel va a fase 2?
5. **Política de integridad**: ¿qué tan estricto debe ser el guardrail antifraude? ¿Reencuadrar y educar siempre, o permitir "modo borrador" donde el sistema escriba texto extenso bajo aceptación explícita de términos de autoría?

> Recomendación del Analyst: MVP delgado (Q1: opción A), ES primario + EN (Q2), verificación híbrida con al menos Crossref/OpenAlex (Q3), individual primero con panel en fase 2 (Q4), guardrail estricto con reencuadre socrático por defecto (Q5).

---

## 9. Trazabilidad (semilla para fases siguientes)
- Problemas P1–P7 → Casos de uso UC-01…UC-12 → (PRD) Requisitos funcionales → (Arq.) Componentes → (SM) Épicas/Historias → (QA) Pruebas.
- Riesgos R-01…R-10 → requisitos no funcionales + estrategia QA (evals de alucinación, integridad, privacidad).
