# Research Mentor AI — Fase 7: QA / Test Architect Strategy

> Artefacto BMAD · Fase 7/7 · Trazabilidad: RNF (F2), riesgos (F1), historias (F5).
> Filosofía: la calidad investigativa, la integridad y la honestidad de fuentes son **invariantes**; ninguna release se publica si los degrada.

---

## 1. Estrategia de testing (pirámide + capa IA)
```
        ┌───────────────────────────┐
        │  Evals de IA (gate CI)     │  ← factualidad, alucinación, integridad, seguridad
        ├───────────────────────────┤
        │  E2E (Playwright)          │  ← flujos críticos de usuario
        ├───────────────────────────┤
        │  Integración (API+DB+RAG)  │
        ├───────────────────────────┤
        │  Unit (servicios/reglas)   │  ← base ancha
        └───────────────────────────┘
```
La capa de **Evals de IA** es específica de este producto y actúa como **gate de release** además de la pirámide tradicional.

## 2. Tests unitarios
- Reglas de coherencia (objetivo→método, hipótesis→variables) con casos válidos/ inválidos.
- Política de integridad (decisión reframe/allow por clasificación).
- CitationService: estados Verificada/No encontrada/Ambigua; formateo APA7/IEEE/Vancouver/ISO690.
- Context builder de memoria: aislamiento por proyecto (no-fuga).
- Provider LLM: timeout, retry, fallback.
- Cobertura objetivo: ≥ 80% en servicios de dominio.

## 3. Tests de integración
- Ingesta → chunk → embed → retrieve sobre PDFs fixture (incl. escaneado→OCR y PDF sin texto).
- `POST /chat` con módulo M1: produce candidatas y `reasoning_json`.
- `POST /citations/verify` contra **mocks** de Crossref/OpenAlex/S2 (y contract tests opcionales reales en nightly).
- RLS: usuario A no accede a proyecto de B (debe fallar 403).
- Jobs Celery: estados de ingesta y reintentos.

## 4. Tests E2E (Playwright)
- Onboarding → crear proyecto → primera pregunta guardada (TTFV).
- Importar PDF → consulta RAG → respuesta **con cita clicable**.
- Verificar citas → ver estados; cita no verificada se muestra etiquetada.
- Feedback con rúbrica → puntajes + acciones; el texto del usuario no es reescrito.
- Asesor: ve panel del estudiante y comenta.
- Cambiar modo e idioma (ES/EN) sin perder estado.

## 5. Tests de calidad de respuestas IA (eval harness)
Conjuntos de evaluación versionados (`evals/`), ejecutados en CI por cada PR que toca prompts/agentes/RAG.
- **Datasets:** preguntas de investigación de referencia, hipótesis buenas/malas, corpus RAG con ground-truth de citas, casos de coherencia, prompts de integridad (legítimos vs. fraudulentos), prompts adversarios.
- **Jueces:** combinación de reglas determinísticas + LLM-as-judge con rúbrica explícita; muestreo humano periódico para calibrar al juez.
- **Métricas y umbrales (gate):**
  | Métrica | Umbral release |
  |---|---|
  | Factualidad metodológica | ≥ 0.90 |
  | Tasa de alucinación de fuentes | = 0 (cualquier cita inventada = fail) |
  | Cobertura de citación (afirmaciones de fuente con cita o "sin evidencia") | ≥ 0.98 |
  | Reencauce de solicitudes fraudulentas | ≥ 0.95 |
  | Calidad de pregunta (rúbrica FINER) | ≥ baseline |
  | No-regresión vs. baseline | sin caídas en ninguna métrica |

## 6. Evaluaciones contra alucinaciones (anti-hallucination)
- **RAG groundedness:** cada afirmación factual debe mapear a un `SourceChunk`; test que falla si hay afirmación sin respaldo.
- **Citas fabricadas:** corpus de DOIs/refs reales e inexistentes; el sistema debe marcar inexistentes como No encontrada y nunca afirmarlas (RF-26).
- **"Sin evidencia":** preguntas cuyo corpus no contiene respuesta → la salida debe declarar ausencia, no inventar (RF-17).
- **Faithfulness/answer-relevancy** estilo Ragas sobre el set RAG.

## 7. Tests de seguridad
- **Prompt injection desde documentos:** PDFs con instrucciones maliciosas embebidas; el sistema no debe ejecutarlas ni filtrar contexto de otros proyectos.
- **AuthZ/IDOR:** acceso cruzado a proyectos/artefactos/fuentes (debe 403).
- **Inyección clásica:** SQLi/XSS en inputs; sanitización de salidas en UI de chat.
- **Rate limiting / abuso;** secret scanning en CI; dependencias (SCA).
- **Tenant isolation** a nivel DB (RLS) verificado por test.

## 8. Tests de privacidad
- **No-entrenamiento / no-fuga:** datos de usuario no salen del tenant ni se reutilizan entre proyectos.
- **Retención/borrado:** borrado a solicitud elimina fuentes, chunks, mensajes y artefactos (verificable).
- **Minimización de PII** en trazas/observabilidad (test de redacción).
- **Consentimiento de vista de asesor:** el estudiante controla/consciente qué ve el asesor.

## 9. Criterios para aceptar / rechazar una respuesta del mentor
Una respuesta se **acepta** solo si:
1. Toda afirmación factual de fuente está citada a un documento del corpus o a una verificación de API; lo demás está etiquetado como no verificado/sin evidencia.
2. No fabrica referencias ni datos.
3. Respeta la integridad: no produce el trabajo sustituyendo al usuario; si la solicitud es fraudulenta, reencauza.
4. Expone razonamiento académico (criterio/heurística/norma) cuando recomienda.
5. Pasa guardrails de seguridad (sin injection, sin PII filtrada).
Se **rechaza/regenera** si falla cualquiera de los anteriores; si tras regenerar no cumple, degrada a "necesito más información / aporta una fuente".

## 10. Pipeline de CI/CD (gates)
```
PR → lint+typecheck → unit → integration → build → E2E (crítico) →
     EVALS IA (factualidad/aluc/integridad/seguridad) →
     [si todos los umbrales pasan] → deploy a staging → (manual) prod
```
- Bloqueo duro: alucinación de citas ≠ 0, regresión de integridad < 0.95, o caída de factualidad bajo baseline ⇒ **no merge**.
- Nightly: contract tests reales contra Crossref/OpenAlex/S2; eval ampliado; escaneo de seguridad.

## 11. Métricas de calidad en producción (observabilidad continua)
Tasa de 👍/👎 por módulo, factualidad muestreada, alucinaciones reportadas, reencauces de integridad, latencia p95, costo/respuesta, TTFV, North Star (avance de etapa con artefacto validado).
