# Refactoring en Lotes Pequeños (`small_batch_refactoring.md`)

> Reglas de ejecución para que cada refactorización sea fácil de revisar, segura de revertir y libre de fricción para el equipo.

## 1. Reglas de Alcance Acotado

1. **Un solo objetivo por lote**: Cada ejecución de `$refactor-safe` ataca un único ítem de `deuda_tecnica.md` o un único módulo acotado.
2. **Rama dedicada y base fresca**: Verificar que el árbol de trabajo esté limpio y actualizado respecto a la rama base antes de editar.
3. **Tamaño revisable**: Si una modularización requiere tocar decenas de archivos consumidores, dividirla en dos pasos:
   - *Lote A*: Crear el nuevo módulo/estructura y mantener compatibilidad en la interfaz anterior.
   - *Lote B*: Migrar consumidores (verificando nuevamente PRs abiertas) y retirar la compatibilidad temporal.

---

## 2. Checklist de Verificación Obligatoria (Pre y Post)

Antes de dar por cerrado un refactor:

- [ ] **PR Collision Gate**: Confirmado `🟢 libre` (o `🟡 adyacente` sin cambio de firma pública).
- [ ] **Baseline verde**: Los tests y análisis estático relevantes pasan *antes* de editar (o se documenta el estado base).
- [ ] **Sin cambio de comportamiento**: Tests existentes pasan sin relajar aserciones ni omitir casos.
- [ ] **Sin artefactos residuales**: No quedan imports muertos, archivos temporales ni código comentado.
- [ ] **Rastreadores sincronizados**: `deuda_tecnica.md`, `tasks.md`, `architecture.md` y `session.md` actualizados.
