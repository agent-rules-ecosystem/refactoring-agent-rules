# Refactoring en Lotes Pequeños (`small_batch_refactoring.md`)

> Reglas de ejecución para que cada refactorización sea fácil de revisar, segura de revertir y libre de fricción para el equipo.

## 1. Reglas de Alcance Acotado

1. **Un solo objetivo por lote (`One topic per PR`)**: Cada ejecución de `$refactor-safe` ataca un único ítem de `deuda_tecnica.md` o un único módulo acotado. Nunca mezclar un fix funcional de un issue abierto con modularización estructural en el mismo PR (enviar fix mínimo + test en un PR y `$refactor-safe` en PR separado).
2. **Rama dedicada, base fresca y pre-claim**: Verificar árbol limpio y frescura respecto a la rama base (`$sync-base` si hay desfase) antes de editar. En refactors medianos/grandes o módulos con tráfico activo, verificar reserva formal (issue + `/claim` o draft PR temprano).
3. **Respaldo de lotes pospuestos**: Si un refactor ya validado se pospone para priorizar un lote más pequeño, resguardar los archivos generados en `overview/stash/<ID>/` antes de revertir el árbol de trabajo.
4. **Paralelismo asimétrico en lotes múltiples (`$refactor-batch` / subagentes)**: Al ejecutar varios refactors en ramas/worktrees aislados, paralelizar la edición pero **serializar compilación y validación** compartiendo la caché de build (evitando OOM) y limitar a **2–8 candidatos `🟢 libre` disjuntos** (sujeto a capacidad de recursos y revisión).
5. **Tamaño revisable**: Si una modularización requiere tocar decenas de archivos consumidores, dividirla en dos pasos:
   - *Lote A*: Crear el nuevo módulo/estructura y mantener compatibilidad en la interfaz anterior.
   - *Lote B*: Migrar consumidores (verificando nuevamente PRs abiertas) y retirar la compatibilidad temporal.

---

## 2. Checklist de Verificación Obligatoria (Pre y Post)

Antes de dar por cerrado un refactor:

- [ ] **PR Collision Gate y Frescura**: Confirmado `🟢 libre` (o `🟡 adyacente` sin cambio de firma pública) y rama sincronizada respecto a la base (`$sync-base` si había desfase).
- [ ] **Gate de Recursos (monorepos grandes)**: Auditada RAM/swap/disco; si hubo riesgo de OOM, validaciones acotadas al módulo + checks rápidos ejecutados y suite global delegada a CI.
- [ ] **Baseline verde**: Los tests y análisis estático relevantes pasan *antes* de editar (o se documenta el estado base).
- [ ] **Sin cambio de comportamiento**: Tests existentes pasan sin relajar aserciones ni omitir casos.
- [ ] **Sin artefactos residuales**: No quedan imports muertos, archivos temporales ni código comentado.
- [ ] **Registros indexados por ruta**: Checks de arquitectura/deuda que rastrean funciones o métricas por ruta ejecutados; rutas movidas actualizadas conservando sus métricas/baselines.
- [ ] **Rastreadores sincronizados**: `deuda_tecnica.md`, `tasks.md`, `architecture.md` y `session.md` actualizados.
