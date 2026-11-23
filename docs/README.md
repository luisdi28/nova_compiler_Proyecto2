# Documentación de diseño

Las tres secciones que pide la especificación (§9.1.2) viven en
[`ARQUITECTURA/docs/`](../ARQUITECTURA/docs/), porque el procesador CERBERO está
en ese subdirectorio del proyecto unificado. Este índice está en la raíz para
que se encuentren desde donde se las busca.

## Las tres secciones evaluadas

| Sección de la especificación | Documento |
|---|---|
| **1. Arquitectura de jerarquía de memoria** — políticas de escritura, reemplazo e inclusión con justificación, parámetros de los write buffers obligatorios, diagramas L1/L2 y su integración con el pipeline | [`jerarquia-memoria.md`](../ARQUITECTURA/docs/jerarquia-memoria.md), con el detalle de las cachés en [`cache.md`](../ARQUITECTURA/docs/cache.md) |
| **2. Organización / Microarquitectura** — diagramas de bloques del pipeline, cachés, write y eviction buffers, controladores y contadores de métricas, con el flujo de datos e instrucciones | [`organizacion.md`](../ARQUITECTURA/docs/organizacion.md) y [`microarchitecture.md`](../ARQUITECTURA/docs/microarchitecture.md) |
| **3. Análisis de rendimiento y validación** — metodología de medición, contadores de rendimiento, benchmarks, comparación entre configuraciones y justificación de decisiones | [`analisis-rendimiento.md`](../ARQUITECTURA/docs/analisis-rendimiento.md), con los contadores en [`metricas.md`](../ARQUITECTURA/docs/metricas.md) |

## El resto de la documentación de arquitectura

| Documento | Para qué |
|---|---|
| [`isa.md`](../ARQUITECTURA/docs/isa.md) | El contrato del ISA: bundle de 5 ranuras, latencias, delay slot, registros |
| [`decisiones.md`](../ARQUITECTURA/docs/decisiones.md) | Cada decisión de diseño con su justificación, numeradas D1…D6 |
| [`compiler-integration.md`](../ARQUITECTURA/docs/compiler-integration.md) | Cómo se acopla el compilador Nova al procesador |
| [`memoria.md`](../ARQUITECTURA/docs/memoria.md) | Mapa de memoria y el controlador |
| [`simulation.md`](../ARQUITECTURA/docs/simulation.md) | Cómo correr las simulaciones |
| [`del_fuente_al_binario.md`](../ARQUITECTURA/docs/del_fuente_al_binario.md) | El recorrido completo de un programa |
| [`escribir_programas.md`](../ARQUITECTURA/docs/escribir_programas.md) | Escribir ensamblador de CERBERO a mano |
| [`respuesta_a_la_revision.md`](../ARQUITECTURA/docs/respuesta_a_la_revision.md) | Qué se corrigió tras la revisión del Proyecto I |

## Del lado del compilador

La documentación de CE1108 está en [`../documentacion/`](../documentacion/) y el
informe técnico en
[`../documentacion_proyecto2/`](../documentacion_proyecto2/). Dos que importan
para la integración entre los dos cursos:

- [`ITERACION5_NIVELES.md`](../documentacion/ITERACION5_NIVELES.md) — qué le
  hace cada nivel de optimización a la jerarquía de memoria. Es la medición que
  cita la §12 de `analisis-rendimiento.md`.
- [`EVIDENCIA_OPTIMIZACION.md`](../documentacion/EVIDENCIA_OPTIMIZACION.md) —
  qué gana cada nivel, medido sobre el RTL.
