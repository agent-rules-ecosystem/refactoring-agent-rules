# Estrategia de Modularización Incremental (`modularization_strategy.md`)

> Cómo descomponer y limpiar un repositorio avanzado y con alto volumen de código sin detener el desarrollo continuo del equipo.

## 1. Enfoque Incremental (Strangler / Seam-First)

En repositorios maduros, las reescrituras totales ("big bang") generan colisiones constantes y regresiones difíciles de aislar. Toda modularización debe seguir este orden:

1. **Estabilizar fronteras antes de mover**: Identificar entradas y salidas del módulo objetivo en `overview/architecture.md`.
2. **Extraer de las hojas hacia el centro (*Leaf-First*)**: Comenzar por utilidades puras, validadores, modelos o subcomponentes sin estado compartido (`🟢 libre`, menor *fan-in*) y bandas de tamaño ascendente (`300–900L` divisible en 2–4 módulos `<250L` antes de `900–2500L` y monolitos `>2500L`), antes de tocar orquestadores centrales.
3. **Preservar contratos existentes**: Al extraer lógica de un archivo >250 líneas, mantener temporalmente re-exportaciones o adaptadores en el punto original si múltiples consumidores aún dependen de él, y migrar consumidores en lotes separados.

---

## 2. Señales de Deuda Estructural

Candidatos prioritarios para registrar en `overview/work/deuda_tecnica.md`:

- **Archivos monolíticos (>250 líneas)** que mezclan múltiples responsabilidades (E/S, lógica de dominio, presentación o configuración).
- **Dependencias circulares o saltos de capa** que violan `overview/architecture/core/import_rules.md`.
- **Lógica duplicada** en 3 o más puntos que diverge al recibir parches.
- **Módulos huérfanos o código muerto** sin referencias activas ni cobertura.

---

## 3. Regla de Separación Estricto: Estructura vs. Comportamiento

- **Refactor estructural puro**: Mover, extraer, renombrar, dividir archivos o eliminar código muerto **sin alterar** entradas, salidas ni reglas de negocio.
- **Cambio funcional / Bugfix**: Modificar comportamiento esperado o corregir defectos.
- **Prohibición (`One topic per PR`)**: Nunca mezclar ambos en el mismo lote de `$refactor-safe` ni en el mismo PR. Al atender issues abiertos simples sin colisión, enviar el fix mínimo con su test en un PR y, si el archivo requiere modularización, ejecutar `$refactor-safe` en un PR separado. Si durante un refactor aparece un bug latente, registrarlo en `overview/work/tasks.md` / `deuda_tecnica.md` y resolverlo en un ciclo separado.
