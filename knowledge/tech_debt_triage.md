# Triaje de Deuda Técnica (`tech_debt_triage.md`)

> Criterio de priorización para decidir qué ítem de `overview/work/deuda_tecnica.md` atacar primero en un repositorio activo.

## 1. Fórmula de Priorización Segura

Un ítem de deuda técnica solo es elegible para ejecución inmediata cuando combina **valor estructural** con **seguridad colaborativa**:

```text
Elegibilidad = Impacto × Bajo Acoplamiento × Disponibilidad PR (🟢 libre)
```

Un ítem de **Prioridad Alta** que está en zona `🔴 bloqueado (PR #N)` **NO** se ejecuta; cede el turno al siguiente ítem de mayor impacto en zona `🟢 libre`.

---

## 2. Criterios por Nivel de Prioridad

| Prioridad | Cuándo asignar | Ejemplo agnóstico |
|---|---|---|
| `🔴 Alta` | Bloquea escalabilidad, causa bugs recurrentes, acopla capas críticas o supera ampliamente el umbral de complejidad/tamaño con alto tráfico. | Orquestador monolítico (>500L) con lógica de negocio mezclada con acceso a datos. |
| `🟡 Media` | Dificulta mantenibilidad o pruebas, duplicación moderada, archivos >250L en módulos secundarios. | Helpers duplicados entre dos módulos independientes. |
| `🟢 Baja` | Limpieza cosmética, nombrado inconsistente, código muerto aislado sin impacto en flujo crítico. | Imports sin usar o funciones privadas obsoletas. |

---

## 3. Regla de Vida del Backlog

- Todo hallazgo nuevo entra con `Confianza` (`alta | media | baja | no_verificada`) y `Zona PR` actualizada.
- No acumular propuestas vagas: cada fila debe señalar **Ubicación / Componente** exacta y un **objetivo verificable** (ej. "extraer parser a módulo independiente sin cambiar API pública").
- Al completar un ítem, mover su fila físicamente a `## ✅ Completados (Historial)` en `deuda_tecnica.md` con estado `superseded`.
