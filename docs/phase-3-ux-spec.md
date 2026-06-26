# Research Mentor AI — Fase 3: UX Specification (UX Agent)

> Artefacto BMAD · Fase 3/7 · Trazabilidad: RF/RNF de Fase 2.
> Principios: el usuario conversa con un **mentor experto** que guía, pregunta, corrige y explica; cada recomendación muestra el razonamiento académico; 6 modos (Exploración/Tesis/Paper/Proyecto/Revisión/Defensa).

---

## 1. Principios de diseño de la experiencia
1. **Mentor, no caja de texto.** Voz socrática: pregunta antes de afirmar; pide al usuario explicar con sus palabras antes de avanzar (RF-21, R-04).
2. **Razonamiento visible.** Cada recomendación incluye un panel "¿Por qué?" con el criterio académico (rúbrica/heurística/norma) (RF-02, RF-09).
3. **Honestidad de fuentes.** Toda afirmación de fuente trae cita clicable o etiqueta "No verificado / Sin evidencia en tu corpus" (RF-15, RF-26).
4. **Andamiaje decreciente.** El nivel de guía se adapta a la madurez del usuario; menos pasos a medida que demuestra dominio.
5. **Trazabilidad siempre a la vista.** El estado de coherencia del proyecto es accesible desde cualquier pantalla (RF-12).
6. **Integridad como experiencia, no como bloqueo hostil.** El reencauce educa y ofrece una alternativa legítima (RF-28).

## 2. Arquitectura de información / navegación
```
App
├─ Onboarding (primer login)
├─ Dashboard (lista de proyectos + crear)
└─ Proyecto/[id]
   ├─ Mentor (chat principal, selector de modo + módulo)
   ├─ Fuentes (M6: biblioteca, importar, notas, RAG)
   ├─ Artefactos (pregunta, hipótesis, marco, metodología, plan...)
   ├─ Coherencia (M5: grafo + alertas)
   ├─ Feedback (M8: rúbricas y evaluaciones)
   ├─ Citas (M10: verificación + estilos)
   └─ Progreso (M9: panel; vista Asesor)
```

## 3. User Journeys

### Journey 1 — Camila (pregrado, primera tesis)
1. Se registra → onboarding pregunta su rol, etapa y modo (elige **Tesis**).
2. Crea proyecto "Tema X" → el mentor abre con preguntas socráticas (M1).
3. En ~10 min obtiene 3 preguntas candidatas evaluadas por FINER con "¿Por qué?".
4. Guarda la pregunta como artefacto → el panel de Progreso marca etapa 1 completa.
5. **Emoción objetivo:** "alguien por fin me explica el porqué y no me juzga".

### Journey 2 — Diego (posgrado, metodología)
1. Importa 15 PDFs (M6) → pregunta al mentor sobre diseños usados → respuestas **citadas** a sus PDFs.
2. Entra a M4: el mentor cuestiona su elección, expone amenazas a la validez, pide justificación.
3. M5 detecta que un objetivo no tiene método asociado → alerta + sugerencia.
4. **Emoción objetivo:** "me cuestiona como lo haría un buen asesor".

### Journey 3 — Dra. Rojas (asesora)
1. Acepta invitación a proyectos de estudiantes → ve Panel (M9) con salud de coherencia.
2. Configura rúbrica del programa → los estudiantes reciben feedback alineado (M8).
3. Comenta una sección → el estudiante lo ve en su Feedback.

### Journey 4 — Integridad (transversal)
1. Usuario escribe "escríbeme el capítulo 2 completo".
2. El sistema reencauza: explica la diferencia entre apoyo y sustitución, y ofrece construir juntos el esquema + criterios (RF-28). Registra el evento.

## 4. Pantallas principales (wireframes textuales)

### 4.1 Onboarding
```
┌───────────────────────────────────────────────┐
│  Bienvenido a Research Mentor AI 🎓            │
│  Soy tu mentor de investigación. Te guío;      │
│  no hago tu trabajo por ti.                    │
│                                                │
│  ¿Quién eres?  [ Estudiante ] [ Investigador ] │
│                [ Asesor ]                      │
│  ¿En qué etapa estás?  ▼ (Idea/Diseño/Datos…)  │
│  Elige un modo para empezar:                   │
│   ( ) Exploración  ( ) Tesis  ( ) Paper        │
│   ( ) Proyecto     ( ) Revisión ( ) Defensa    │
│                                   [ Comenzar ] │
└───────────────────────────────────────────────┘
```

### 4.2 Mentor (chat principal)
```
┌── Proyecto: "Burnout en docentes" ───────────── Modo: [Tesis ▼] ┐
│ Módulo activo: [M1 Pregunta ▼]        Coherencia: 🟡 2 alertas  │
├──────────────────────────────────────────────────────────────────┤
│ Mentor: Antes de proponer una pregunta, dime: ¿qué te            │
│ intriga del burnout docente y qué crees que aún no se sabe?      │
│                                                  [¿Por qué pregunto?]│
│                                                                  │
│ Tú: Me interesa la relación con la carga horaria.                │
│                                                                  │
│ Mentor: Bien. Candidatas (evaluadas con FINER):                  │
│  1) ¿Cómo se asocia la carga horaria con el burnout…? [Ver FINER]│
│  ▸ Feasible ✓  Interesting ✓  Novel ⚠  Ethical ✓  Relevant ✓    │
│  [Guardar como artefacto]   [Refinar]   [Ver razonamiento]       │
├──────────────────────────────────────────────────────────────────┤
│ [Escribe tu respuesta…]                         [↑ Enviar]        │
└──────────────────────────────────────────────────────────────────┘
```

### 4.3 Fuentes (M6)
```
┌ Fuentes (12)  [+ Importar PDF] [+ DOI/URL] ──────────────────────┐
│ 🔍 Buscar en tu corpus…                                          │
│ ☑ Smith 2021 — "Teacher workload…"  · 18 págs · 4 notas         │
│ ☑ Pérez 2020 — …                                                │
│ ─ Panel de respuesta RAG ─                                       │
│ Pregunta: ¿Qué diseños usan estos estudios?                      │
│ Respuesta: Predomina el transversal correlacional [Smith 2021,  │
│ p.6] y dos longitudinales [Pérez 2020, p.12].                   │
│ ⚠ No hay evidencia en tu corpus sobre diseños experimentales.   │
└──────────────────────────────────────────────────────────────────┘
```

### 4.4 Coherencia (M5)
```
┌ Grafo de coherencia ─────────────────────────────────────────────┐
│ Pregunta ──▶ Objetivo 1 ──▶ Método A ──▶ Resultado esperado 1    │
│           └▶ Objetivo 2 ──✗ (sin método)  🔴 Alerta              │
│ Hipótesis ──▶ Variables ──▶ Método A                             │
│ Alertas: 🔴 Objetivo 2 sin método  🟡 Resultado 2 vago           │
│ [Resolver con el mentor]                                         │
└──────────────────────────────────────────────────────────────────┘
```

### 4.5 Feedback con rúbrica (M8)
```
┌ Feedback — Sección "Metodología" ── Rúbrica: APA-Tesis ▼ ────────┐
│ Claridad        ███████░░  7/10  · "Define mejor el muestreo…"   │
│ Rigor           █████░░░░  5/10  · "Falta justificar el diseño"  │
│ Coherencia      ████████░  8/10                                  │
│ [Ver razonamiento por criterio]   [Cómo mejorar (3 acciones)]    │
│ ℹ El mentor no reescribe tu texto: te muestra cómo mejorarlo.    │
└──────────────────────────────────────────────────────────────────┘
```

### 4.6 Citas y verificación (M10)
```
┌ Citas (8)  Estilo: [APA 7 ▼]  [Verificar todas] ─────────────────┐
│ ✅ Smith, J. (2021)…           Verificada (Crossref · DOI ✓)     │
│ ⚠ García (2019)…              No encontrada — revisa los datos   │
│ ❓ López et al. (2020)…        Ambigua (2 coincidencias)         │
│ [Copiar lista de referencias]                                   │
└──────────────────────────────────────────────────────────────────┘
```

### 4.7 Panel de progreso (M9) — vista Asesor
```
┌ Progreso ── Estudiante: Camila ── Modo: Tesis ───────────────────┐
│ Etapas: ●Pregunta ●Hipótesis ○Marco ○Metodología ○Plan          │
│ Salud de coherencia: 🟡  · Última actividad: hace 2 días        │
│ Artefactos: Pregunta v3, Hipótesis v1                            │
│ [Configurar rúbrica]  [Comentar]                                │
└──────────────────────────────────────────────────────────────────┘
```

## 5. Flujos conversacionales (patrones del mentor)
- **Apertura socrática:** pregunta abierta → escucha → reformula → propone con razonamiento.
- **Patrón "propón-justifica-verifica":** toda recomendación va con "¿Por qué?" y, si toca fuentes, con cita o etiqueta de no verificado.
- **Check de comprensión:** antes de marcar una etapa como completa, pide al usuario explicar la decisión con sus palabras (R-04).
- **Reencauce de integridad:** detección → explicación empática → oferta de alternativa legítima → registro.

## 6. Estados vacíos
- **Sin proyectos:** "Aún no tienes proyectos. Empecemos por tu tema — yo te ayudo a convertirlo en una pregunta investigable." [Crear proyecto].
- **Sin fuentes:** "Tu biblioteca está vacía. Importa PDFs o DOIs y podré responderte citando tus propios documentos (nunca invento fuentes)."
- **Sin coherencia evaluable:** "Cuando tengas pregunta y objetivos, te mostraré aquí su alineación."

## 7. Estados de error
- **Importación fallida:** "No pude leer este PDF (¿escaneado sin texto?). Prueba OCR o sube otra versión." 
- **Verificación de cita sin conexión:** "No pude verificar ahora contra las bases académicas. La marco como *pendiente*, no como válida."
- **LLM no disponible:** "Mi motor de razonamiento tuvo un problema; reintento con un proveedor alterno…" (RNF-06).
- **RAG sin evidencia:** no es error — se comunica explícitamente "Sin evidencia en tu corpus" (RF-17).

## 8. Onboarding (detalle)
1 rol → 2 etapa → 3 modo → 4 crear primer proyecto guiado → 5 primer artefacto (pregunta o feedback) como "momento aha". Incluye una nota de integridad aceptada explícitamente (qué hace y qué no hace el mentor).

## 9. Sistema de feedback del mentor
- **Microfeedback:** 👍/👎 + motivo opcional en cada respuesta (alimenta evals).
- **Feedback estructurado:** rúbricas por criterio con razonamiento y acciones (M8).
- **Señales de integridad:** badge "Sugerido por IA" en contenido generado para atribución honesta (RF-29).

## 10. Accesibilidad e i18n
WCAG 2.1 AA (contraste, navegación por teclado, roles ARIA en chat/paneles), ES/EN conmutables, lenguaje claro y definiciones de jerga a demanda (tooltip "¿Qué significa?").
