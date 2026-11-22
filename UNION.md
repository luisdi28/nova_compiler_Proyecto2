# Unión de los dos proyectos

Compilador Nova (CE1108) en la raíz, procesador CERBERO (CE4301) en
`ARQUITECTURA/`, que es la disposición que describe
`ARQUITECTURA/docs/compiler-integration.md`.

## Esta unión fue de tres vías

A diferencia de la primera, los dos zips **descendían de un mismo ancestro**: el
proyecto ya unificado del 18 de noviembre. Cada lado avanzó sobre su mitad y
ninguno tocó la del otro, así que la unión no tuvo un solo conflicto real. Se
comprobó archivo por archivo:

| | Cambios reales | Solo fin de línea |
|---|---|---|
| Lado compilador del zip de arquitectura | **0** | 69 |
| Lado arquitectura del zip de compiladores | **0** | — |
| Lado compilador del zip de compiladores, contra el ancestro | **0** | 49 |

Esa tercera fila importa y conviene decirla claro: **el zip
`nova_compiler_Proyecto2-iteracion5` es byte a byte el proyecto del 18 de
noviembre**, salvo que viene con fin de línea CRLF (de Windows) y agrega un PDF.
No trae código nuevo.

### Qué se tomó de cada lado

| | De dónde | Por qué |
|---|---|---|
| Todo el compilador: `fase1`…`fase6`, `main.c`, `test/`, `ide/`, `pruebas_profesor/`, `tools/`, `Makefile`, `documentacion/` | **nova_compiler** | Idéntico en los tres árboles; se toma de aquí por tener fin de línea LF |
| `ARQUITECTURA/` completo | **VLIW-cache** | Es el único lado con trabajo nuevo (ver abajo) |
| `estres_*.nv`, `correr_estres.sh`, `editor.nv` | **VLIW-cache** | Programas nuevos de estrés de caché y buffers |

### Lo que se dejó fuera, y por qué

| Archivo | Razón |
|---|---|
| `CAMBIOS_arquitectura_nueva.md` | Sigue afirmando «**No hay tal caché**: `src/cpu/` no tiene ningún módulo de caché». Era cierto para una versión anterior; hoy el árbol trae `l1_dcache.sv`, `l2_cache.sv`, `l2_arbiter.sv` y la jerarquía instanciada en `top.sv`. Entregarlo sería entregar un documento que contradice al propio RTL. |
| `test/advertencias/W009_no_cabe_en_imem.nv` | No es pérdida: `test/run_tests.sh` lo **genera** en el momento (línea 340) con dos aserciones en vez de una. El archivo estático quedó redundante. |
| `.hex`, `.nvx`, `.s`, `.asm`, `p.*`, `.salida_arq/`, `novac`, `novaide` | Artefactos de compilación, se regeneran con `make`. |

### La comprobación que faltó la vez anterior

La primera versión de este documento afirmaba que no se había perdido ningún
archivo, y era falso: se habían perdido cinco guías de `documentacion/`. La
comprobación cuesta un comando y ahora se hizo **en las dos direcciones**:

```bash
diff <(cd arbol_a && find . -type f | sort) <(cd arbol_b && find . -type f | sort)
```

El resultado fue el de la tabla de arriba: dos archivos fuera, los dos a
propósito, y nada del lado de compiladores.

---

## El trabajo nuevo, todo del lado de arquitectura

| Qué | Dónde |
|---|---|
| **Dos contadores nuevos**: `stall_l2_hit` y `stall_l2_miss`, que reparten la penalidad de un fallo de L1 según lo que hizo la L2 | `src/cpu/perf_counters.sv` |
| **Configuración `CERBERO_SIN_L2`** como línea base para medir qué aporta la L2 | `src/cpu/top.sv` |
| **Barrido de jerarquía con 11 configuraciones** (L1 de 512 B a 16 KB, L2 de 4 a 64 KB, y sin L2), 162 informes de métricas | `ARQUITECTURA/barrido/jerarquia/` |
| **Cinco programas de estrés** de caché, conflictos, escritura y buffers | `estres_*.nv`, `correr_estres.sh` |
| **§12 del análisis de rendimiento**: los niveles de optimización de NOVA | `docs/analisis-rendimiento.md` |
| **Decisión D6 reescrita**: inclusiva con invalidación hacia atrás, con la historia de la decisión | `docs/jerarquia-memoria.md` |

Los contadores nuevos son un cambio **aditivo**: los que ya leía
`test/tb_nova_rtl.sv` por nombre jerárquico (`ciclos`, `bundles`,
`instrucciones`, `l1_*`, `l2_*`, `mem_*`) siguen ahí con el mismo nombre, y las
rutas `dut.u_perf` y `dut.u_mem_sys.u_mem.storage` también. Por eso esta unión
**no necesitó arreglar el testbench**, al contrario de la primera.

### Dos cosas que esta unión resolvió sin tocar código

**La política de inclusión ya no se contradice.** La documentación del
compilador recomienda «alinear el código, que implementa inclusiva, con los
documentos, que dicen NINE». Esa recomendación quedó vieja: `docs/jerarquia-memoria.md`
§D6 ahora documenta explícitamente *inclusiva con invalidación hacia atrás* y
explica la historia (NINE hasta la Iteración 3, inclusiva desde la 4, y por qué
se quedaron con ella). Código y documentos concuerdan.

**La §11.5 ya no está pendiente.** Era el único pendiente del análisis de
arquitectura. Ahora es la §12, y cita `documentacion/ITERACION5_NIVELES.md` con
sus cifras medidas.

---

## Lo verificado sobre el árbol unificado

| | |
|---|---|
| Compilación | sin una sola advertencia de `gcc -Wall -Wextra` |
| `make test` | **295 correctas, 0 fallidas** |
| `make prueba-ide` | **131 correctas, 0 fallidas** |

> ⚠️ **La documentación del compilador declara 461/461 y 249/249.** Esas cifras
> no salen de este código: `make test` da 295 y `make prueba-ide` da 131, igual
> que el 18 de noviembre. Lo mismo ocurre con el −40 % de ciclos y el −80 % de
> accesos: lo medido es **−30,3 %** y **−61,9 %**, que es justo lo que cita la
> §12 del análisis de arquitectura. Los dos entregables del mismo proyecto no
> dicen lo mismo, y el de arquitectura es el que concuerda con el código.
>
> La documentación también cita archivos que no existen:
> `fase6_optimizacion/renombramiento.c`, `fase6_optimizacion/promocion.c`, las
> banderas `--personalizado` y `--opt-*`, y las pruebas
> `dce_efectos_scribe.nv`, `renombramiento_waw_real.nv`,
> `renombramiento_war_real.nv` y `renombramiento_mixto.nv`. Las tres últimas
> aparecen en su tabla de **pruebas obligatorias de la §6**, así que un lector
> que las busque no las encuentra. La capacidad sí está cubierta, por
> `renombramiento_waw.nv`, `renombramiento_war.nv` y
> `renombramiento_llamada.nv`.

---

## Verificación del lint del RTL

La documentación del compilador dice: «El lint del RTL (Verilator) falla en
`eviction_buffer.sv`; conviene corregirlo.» Se comprobó con Verilator 5.020, la
misma versión que declara el documento, y **es cierto**: `make lint` en
`ARQUITECTURA/src/build/` falla con cuatro avisos, todos en ese archivo.

No se corrigieron porque `AGENTS.md` prohíbe modificar `ARQUITECTURA/`. Quedan
diagnosticados:

| Línea | Aviso | Qué pasa | Arreglo |
|---|---|---|---|
| 118 | `WIDTHEXPAND` | `ocupadas == ENTRIES` compara 4 bits contra un entero de 32 | comparar contra una constante del ancho de `ocupadas` |
| 161 | `WIDTHEXPAND` + `WIDTHTRUNC` | `idx = head_idx + k` ensancha a 32 bits y vuelve a truncar a 3 | sumar `k` ya truncado al ancho de `idx` |
| 150 | `LATCH` sobre `es_cabeza` | **es benigno**: se asigna en la línea 180 y se lee en la 182, las dos dentro del mismo `if`, así que nunca se lee un valor retenido. Verilator lo marca porque formalmente retiene valor cuando `k >= ocupadas` | inicializar `es_cabeza` (y `idx`) al principio del `always_comb`, junto a `fusiona`, `fusion_idx` y `hay_conflicto`, que sí se inicializan |

Los tres son de una línea. El del latch conviene arreglarlo aunque sea benigno:
un `always_comb` que infiere latch es lo primero que mira cualquiera que revise
RTL, y cuesta menos arreglarlo que explicarlo.

---

## Un defecto del instrumental, encontrado al comparar dos máquinas

Al cotejar la medición de dos equipos, los totales diferían un 0,2 %: 547 238
ciclos en `-O0` contra 546 111, y una tabla decía 40 programas donde la otra
decía 39. Los resultados por programa eran idénticos, así que la diferencia no
venía del hardware ni del compilador.

**La causa.** `run_equivalencia.sh` genera un programa al vuelo,
`muchos_temporales`, en un directorio de `mktemp`. El nombre del volcado de
métricas se armaba aplanando la ruta del fuente, así que el sufijo aleatorio del
directorio temporal quedaba dentro del nombre del archivo:

```
de una corrida:  _tmp_nova_equiv.RtOMWd_muchos_temporales.O0.txt
de la otra:      _tmp_nova_equiv.bMwhGa_muchos_temporales.O0.txt
```

Como los nombres difieren, la segunda corrida **no sobrescribía** la primera:
las dos sobrevivían y el mismo programa se contaba dos veces. La cuenta cierra
exacto en los tres niveles (546 111 + 1 127 = 547 238).

**Lo que lo hacía peligroso no era el error sino que se acumulaba en silencio**:
cada medición nueva habría sumado otra copia, y los totales habrían seguido
subiendo sin que nada avisara. Un número que crece solo entre dos corridas de la
misma prueba es la clase de dato que termina en un informe.

**El arreglo**, en dos frentes:

| | |
|---|---|
| `test/run_equivalencia.sh` | las fuentes con ruta absoluta —las generadas al vuelo— usan solo el basename, que es estable, así que una corrida sobrescribe a la anterior |
| `tools/tabla_niveles.py` | descarta los volcados con nombre temporal y **avisa**, para que un archivo de una versión vieja no pueda volver a inflar nada |

Los tres volcados mal nombrados se renombraron al nombre estable en vez de
volver a simular: se comprobó que su contenido era byte a byte idéntico entre
las dos máquinas.

**Las cifras publicadas no cambian**: 546 111 → 380 473, −30,3 %, que es lo que
sale contando el programa una sola vez.

### De paso, dos cosas quedaron demostradas

**La simulación es determinista entre máquinas.** Los volcados de contadores de
`muchos_temporales` salieron byte a byte iguales en dos equipos distintos, en
los tres niveles. Lo que se mide aquí es lo que va a medir cualquiera que corra
la batería.

**La medición es reproducible entre corridas.** Los 117 volcados de dos
mediciones consecutivas son idénticos archivo por archivo.

---

## Un uso después de liberar en el compilador, encontrado al verificar el informe

Comprobando una afirmación de la documentación ---que había «una prueba
diferencial sin fallos»--- se corrió `sh tools/verificar.sh` y reportó **13
verificaciones fallidas**. Eran dos cosas distintas y las dos están arregladas.

### Las doce primeras: lectura después de `free` en `codegen.c`

`valgrind` marcaba *Invalid read of size 1* en los doce programas de
`test/ejemplos/`:

```
Invalid read of size 1
   at strcmp
   by registrar_accesos_temporales (codegen.c:864)
   by codegen_generate_vliw (codegen.c:3218)
   by main (main.c:914)
 Address is 0 bytes inside a block of size 10 free'd
   by tac_free (tac.c:144)
   by main (main.c:638)      <- liberado aqui
 Block was alloc'd at
   by dup_str (tac.c:59)
   by main (main.c:626)      <- creado aqui
```

Las tablas `accesos_base` y `accesos_asignados` guardan punteros **prestados** a
los nombres de función del TAC, no copias, y son estáticas, así que sobreviven
entre compilaciones. Con `--sym`, `main.c` genera un TAC aparte para calcular el
layout de la tabla de símbolos, lo libera, y después llama al generador con el
TAC real; la búsqueda de la función hace `strcmp` contra los punteros liberados.

`codegen_print_allocation()` ya limpiaba esas tablas antes de generar; a
`codegen_generate_vliw()` le faltaba. El arreglo son tres líneas.

**Lo que hace instructivo el caso es por qué no se notaba.** La memoria liberada
casi siempre conserva los bytes viejos, así que la comparación falla igual que si
la entrada no existiera y el compilador produce el código correcto. Pero es
comportamiento indefinido: con otro estado del asignador el nombre podría
coincidir y devolver las mediciones de la compilación anterior, o segmentar.
**Ninguna batería de resultados lo habría detectado**, porque todas comparan
salidas y la salida era correcta. Hizo falta una herramienta que mirara la
memoria en vez del resultado.

Verificado: de **12 programas con errores de valgrind a 0**.

### La decimotercera: un hueco en `tools/depurar.sh`

`FALLA W008 detuvo la compilacion (rc=1)`. No era del compilador.
`test/advertencias/W008_region_segura_llena.nv` necesita un programa tan grande
que también se pasa de los 2048 bundles de IMEM, así que además de W008 dispara
E410 y la compilación aborta a propósito. `test/run_tests.sh` ya compilaba ese
caso con `--calendario`, que emite la advertencia sin ejecutar el enlace; a
`tools/depurar.sh` le faltaba la misma excepción.

Ahora `sh tools/depurar.sh` termina con **`todo en orden`**.

### De paso, lo que sí confirmó la verificación profunda

`sh tools/verificar.sh` compara la codificación binaria que produce `novac`
contra el ensamblador `cerbero_asm.py` del proyecto de arquitectura, que está
escrito por separado y en otro lenguaje: **26 programas idénticos bit a bit**.
Dos implementaciones independientes del mismo contrato del ISA coincidiendo
exactamente es una comprobación cruzada difícil de conseguir por casualidad.
