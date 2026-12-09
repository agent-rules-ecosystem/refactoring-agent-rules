# Flujo Operativo de Refactorización en 9 Fases (`refactoring_workflow.md`)

> Procedimiento integral para auditar, planificar, ejecutar y verificar refactorizaciones en repositorios existentes.
> *Nota evolutiva*: Este flujo vive integrado en `refactoring-agent-rules` mientras se valida en proyectos reales; podrá extraerse a `refactoring-agent-skill` si su complejidad operativa crece.

---

## Fases del Workflow

| Fase | Responsabilidad | Artefacto / Salida |
|---|---|---|
| **01. Reconnaissance** | Identificar estructura, módulos, convenciones, tests existentes y rama base (`origin` / `upstream`). | `overview/architecture.md` |
| **02. Change Detection** | Ejecutar Fases A–B de `$refactor`: verificar frescura/desfase base y auditar PRs abiertas, commits recientes, issues y hotspots (`pr_collision_protocol.md`). | `overview/pr_map.md` |
| **03. Dependency Mapping** | Mapear qué módulos/archivos importan o dependen del objetivo y sus fronteras públicas. | `overview/architecture/modules/` |
| **04. Impact Analysis** | Cruzar `Impacto × Acoplamiento × Zona PR` para evaluar riesgo de interferencia (`tech_debt_triage.md`). | `overview/work/deuda_tecnica.md` |
| **05. Refactoring Plan** | Diseñar etapas pequeñas (*Bottom-Up / Leaf-First*, un objetivo estructural por lote/PR, `One topic per PR`). | `$refactor plan` / `tasks.md` |
| **06. Incremental Execution** | Verificar *pre-claim* si hay alta concurrencia; extraer/modularizar sin cambiar comportamiento. Si se pospone un lote validado, respaldar en `overview/stash/<ID>/`. | Código refactorizado |
| **07. Integration** | Sincronizar con la rama base (Fase A de `$refactor`: árbol limpio, detección de colisiones y confirmación explícita). | Rama limpia sin conflictos |
| **08. Verification** | Aplicar **gate de recursos** (RAM/swap/disco); ejecutar tests/linters (serializados con caché compartida en `$refactor batch`), checks de arquitectura/deuda indexados por ruta (actualizando rutas movidas sin perder métricas) y delegar suite global a CI si hay riesgo OOM. | Estado `verificado` |
| **09. Reporting** | Mover ítem resuelto a `Completados`, actualizar `architecture.md`, `session.md` y reportar cambios y riesgos. | `overview/` sincronizado |

---

## Principios Permanentes de Ejecución

1. **Nunca trabajar directo sobre `main`**: Toda refactorización ocurre en rama dedicada.
2. **Comprender antes de mover**: No eliminar ni reescribir código sin verificar sus dependencias reales.
3. **Separar estructura de comportamiento**: Un lote que mueve o divide archivos no altera lógica de negocio.
4. **Trazabilidad total**: Cada lote deja claro qué se movió, por qué, qué se verificó y qué quedó pendiente.
5. **Paralelismo asimétrico**: En ejecuciones múltiples (`$refactor batch` / subagentes) sobre ramas/worktrees aislados, paralelizar edición, serializar build/validación compartiendo caché y limitar a 2–8 candidatos `🟢 libre` disjuntos (sujeto a capacidad de recursos y revisión).
