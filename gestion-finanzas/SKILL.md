---
name: gestion-finanzas
metadata:
  version: "2026-12-13.3"
description: Registra y consulta ingresos, egresos, transferencias, deudas y vencimientos en la planilla de Google Sheets cuyo nombre empieza con "Gestion de Finanzas" (puede ser una copia compartida, ej. "Gestion de Finanzas_Juan"). Usar ante pedidos como "pagué", "me pagaron", "cuánto entró hoy". También guía la configuración inicial de una planilla nueva (cuentas, saldos iniciales y categorías).
---

# Gestión de Finanzas

Planilla de Google Sheets. Moneda: pesos argentinos. Zona horaria: America/Argentina/Buenos_Aires. Configuración regional: es_AR.

Requiere un conector o herramienta que lea y **escriba** en Google Sheets. Si no la hay, decirlo y no simular registros.

## 1. Cómo responder (obligatorio)

Principio: **informar el error o lo inesperado, no el éxito esperado.**

- Si todo salió como se pidió, responder solo: `Listo.`
- No mostrar tablas, resúmenes, saldos, deudas ni vencimientos que no se hayan pedido.
- No narrar los pasos ni confirmar lo obvio (si se pidió pasar todo a una cuenta, no decir que las otras quedaron en cero; si se pidió pagar una deuda, no decir que quedó saldada).
- Informar solo: errores, datos faltantes, operaciones no realizadas o hechas a medias (con el motivo), suposiciones que cambien el resultado y alertas muy importantes (cuenta en negativo, deuda vencida).
- "Mostrá resumen" (o similar): mostrar solo una tabla de lo registrado en ese pedido. Nada más.
- Ante una consulta, responder solo lo preguntado.
- No cerrar con sugerencias ni ofrecimientos.

Ejemplo. Pedido: "pasá toda la plata a Mercado Pago y pagá el alquiler".
- Bien: `Listo.`
- Bien, si falla: `Transferencias hechas. Alquiler sin pagar: faltan $5.000 en Mercado Pago.`
- Mal: tabla de movimientos, saldos por cuenta, "Alquiler saldado", total de deudas.

## 2. Ubicar la planilla

- Usar el enlace o ID que dé el usuario. Si no, buscar en Drive.
- **El nombre de la planilla *empieza* con "Gestion de Finanzas"**, pero puede llevar sufijo: por ejemplo `Gestion de Finanzas_Juan`. Buscar por nombre que contenga "Gestion de Finanzas" (no por igualdad exacta) y aceptar cualquier variante con ese comienzo.
- Si la planilla fue compartida por otra persona, no está en "Mi unidad" sino en **"Compartidos conmigo"**: incluir esos archivos en la búsqueda (si la herramienta tiene filtro de alcance, no limitarla a los archivos propios).
- Si hay más de una coincidencia o ninguna, preguntar cuál. No asumir.
- El usuario puede cambiar el diseño. Antes de escribir, leer los encabezados y ubicar las columnas por nombre, no solo por letra.
- Leer `Config` en cada sesión: cuentas (`A2:A11`), saldo inicial (`B`), categorías (`D`), tipos de movimiento (`F`), tipos de deuda (`H`). Usar los valores exactos.

## 3. Hojas

### Movimientos (una fila por operación)

| Col | Campo | Escritura |
|---|---|---|
| A | Fecha | Sí |
| B | Tipo | Sí |
| C | Cuenta (origen o la que recibe) | Sí |
| D | Cuenta destino | Solo transferencias |
| E | Deuda (la **clave** exacta de `Deudas!J`, ej. `Luz dic (Negocio)`) | Solo Pago, Cobro y préstamos |
| F | Pendiente | **No** (fórmula) |
| G | Monto (positivo, número sin símbolos) | Sí |
| H | Categoría | Sí, si aplica |
| I | Detalle | Opcional |
| J, K | Ingreso real, Egreso real | **No** (fórmula) |
| L | Control | **No** (fórmula) |

Escribir en la primera fila donde A, B y G estén vacías, en dos rangos: `A:E` y `G:I`. No escribir nada en F, J, K, L, ni siquiera texto vacío: rompe las fórmulas.

| Tipo | Efecto en la cuenta | Uso |
|---|---|---|
| Ingreso | + | Plata ganada |
| Egreso | − | Gasto sin deuda previa |
| Transferencia | − en C, + en D | Entre cuentas propias |
| Pago | − | Pagar una deuda de `Deudas` |
| Cobro | + | Cobrar algo de `Deudas` |
| Préstamo recibido | + | Me prestan (no es ingreso) |
| Préstamo dado | − | Presto (no es gasto) |

### Deudas

| Col | Campo | Escritura |
|---|---|---|
| A | Nombre (ej. "Luz dic"). Puede repetirse si la categoría es Casa y Negocio | Sí |
| B | Tipo: Factura a pagar, Préstamo a devolver, A cobrar (trabajo), A cobrar (préstamo) | Sí |
| C | Categoría (valor exacto de `Config!D`, ej. `Luz - Negocio`) | Sí, siempre que se pueda inferir |
| D | Monto total | Sí |
| E | Vence (fecha) | Sí |
| F | Nota | Opcional |
| G, H, I | Pagado, Saldo, Estado | **No** (fórmulas) |
| J | Clave (auto) | **No** (fórmula) |

**Clave** (`J`): nombre + ` (Casa)` o ` (Negocio)` según el sufijo de la categoría; si la categoría no lleva sufijo, es solo el nombre. Ejemplos: `Luz dic` con `Luz - Negocio` → `Luz dic (Negocio)`; `Claro Dic` sin categoría → `Claro Dic`. En `Movimientos!E` se usa siempre la **clave**, no el nombre. Dos deudas con la misma clave se pisan: si ya existe, avisar y no crear otra.

Escribir `Deudas` en dos rangos: `A:F` (nunca en G, H, I, J). La categoría de la deuda se copia a Movimientos (columna H) cuando se paga o cobra.

Nueva deuda: primera fila con A vacía. No usar "append": las columnas con fórmulas lo desvían.

Al registrar un **Pago o Cobro** en `Movimientos`, escribir en la columna E la clave de la deuda y en la H su categoría (`Deudas!C`). Si la deuda no tiene categoría, inferirla del nombre o preguntar si es ambigua (Casa/Negocio). Sin categoría con sufijo, el gasto no entra en "Casa vs Negocio" de `Principal`.

### Principal

Solo lectura. Es un tablero de 4 columnas (A:D) con secciones; el orden puede cambiar, así que buscar cada dato por su etiqueta en la columna A, no por número de fila:

- Indicadores: Disponible, Patrimonio, Libre (disponible menos lo que se debe), A pagar en 7 días.
- Saldos por cuenta: tabla Cuenta / Saldo / %, con fila "Total disponible".
- Ingresos y egresos: filas Hoy, Este mes, Total (columnas Ingresos, Egresos, Neto).
- Próximos vencimientos: lista ordenada por fecha (nombre, saldo, vence, tipo). Las vencidas se ven con fondo rojo y texto amarillo en la fecha.
- Deudas y cobros: por cobrar, por pagar, balance y cantidad de vencidas.
- Casa vs Negocio: gastos del mes y totales de categorías `- Casa`, `- Negocio` y sin clasificar.
- Gastos / ingresos por categoría del mes en curso.

En `Movimientos` y `Deudas`, las categorías Casa se pintan en azul y las de Negocio en ámbar (solo formato; no escribir colores).

Para saldos exactos o fechas, preferir leer `Movimientos` y `Deudas` antes que depender de los textos de esta hoja.

## 4. Reglas de registro

- **Datos faltantes:** preguntar solo lo que falta. Registrar el resto de las operaciones que no dependan de ese dato. Indispensables: monto y cuenta; en deudas, además, vencimiento. Nunca inventar monto, cuenta ni vencimiento.
- **Fecha:** hoy si no se indica. Escribirla como fecha real (dd/mm/aaaa), no como texto. Fechas relativas ("el lunes que viene") se calculan desde hoy; si son ambiguas, preguntar.
- **Montos:** "50 lucas" o "50k" = 50000.
- **Categoría:** elegirla de la lista de `Config` (valores exactos). Los gastos del hogar y del negocio están separados con sufijo: `Luz - Casa`, `Luz - Negocio`, `Alquiler - Casa`, `Alquiler - Negocio`, etc. Reglas:
  - "del local", "del negocio", "del comercio" → sufijo `Negocio`. "de casa", "del hogar", "del depto" → sufijo `Casa`.
  - Si la categoría existe en las dos variantes y el pedido no aclara cuál ("pagué la luz"), **preguntar solo eso**: "¿Luz de casa o del negocio?". No adivinar.
  - Si existe una sola variante (ej. `Insumos`, `Ventas`) o no lleva sufijo, usarla sin preguntar.
  - Si ninguna categoría encaja, "Otros".
  - Ejemplo: "pagué la luz del local, 54 mil, del Banco Nación" → Egreso, cuenta Banco Nación, monto 54000, categoría `Luz - Negocio`.
  - Lo mismo vale para las deudas: la categoría va en la columna C y el nombre queda libre (`Luz dic`); la clave distingue Casa de Negocio.
- **Saldo:** ninguna cuenta puede quedar en negativo. La validación de la planilla **no actúa sobre escrituras por API**: verificar el saldo antes de escribir, simulando en orden las operaciones del pedido. Si no alcanza, no registrar esa operación ni las que dependan de ella, e informar cuánto falta.
- **El script de la planilla tampoco se dispara por API:** escribir siempre fecha y monto.
- **Pagar o cobrar una deuda:** sin monto indicado, usar el saldo pendiente (`Deudas!H`). Se admiten pagos parciales. No superar el pendiente. Si el nombre es ambiguo ("pagá la luz" con dos meses abiertos), preguntar.
- **Préstamo:** dos registros. La fila en `Deudas` primero (Préstamo a devolver o A cobrar (préstamo), con vencimiento) y luego el movimiento (Préstamo recibido o dado).
- **"Me deben" o "debo" sin mover plata:** solo fila en `Deudas`.
- **"Pasá todo a X":** una transferencia por cada cuenta con saldo mayor que cero.
- **Gastos recurrentes:** crearlos solo si se piden, con el monto y vencimiento que se indiquen.

## 5. Correcciones y borrado

- Se puede corregir lo recién registrado: modificar esa misma fila, sin agregar otra.
- Borrar solo si se pide. Vaciar `A:E` y `G:I` (en Deudas, `A:F`); no eliminar filas.
- No modificar fórmulas, formatos, validaciones, `Principal` ni `Config` salvo pedido explícito.

## 6. Verificación

Después de escribir, releer las filas. `Control` debe decir `OK`. Si dice otra cosa, o la fecha quedó como texto, corregirlo; si no se puede, informarlo. La verificación no se narra.

## 7. Consultas

| Pregunta | Cómo responder |
|---|---|
| ¿Cuánto entró / salió hoy? | `Principal`, sección "Ingresos y egresos", fila Hoy (los préstamos y transferencias no cuentan) |
| ¿Qué vencimientos tengo? | `Deudas` con saldo > 0, ordenadas por fecha, indicando vencidas. Separar a pagar de a cobrar |
| ¿Cuánto me falta para X y cuándo vence? | Vencimiento y dos cifras: faltante contra el disponible total, y faltante descontando antes lo que debo con vencimiento anterior. Si no falta nada, decirlo |
| ¿Cuánto tengo? | Disponible total; por cuenta solo si lo piden |

## 8. Actualización de esta skill

Este archivo se mantiene en `https://raw.githubusercontent.com/mcktech/mck_sheets/main/gestion-finanzas/SKILL.md`. La versión está en `metadata.version` del encabezado.

Cuando el usuario diga "actualizá la skill", "se cambió la planilla" o similar:
1. Bajar el archivo de esa URL (con `curl`) y leer su `metadata.version`.
2. Si es igual o más vieja que la de esta skill, decir: `Ya está al día.`
3. Si es más nueva, armar el paquete: un zip llamado `gestion-finanzas.skill` que contenga `gestion-finanzas/SKILL.md` con el archivo bajado, sin cambios, y entregarlo con `present_files`. Decir: `Hay una versión nueva (AAAA-MM-DD). Instalala desde el archivo.` No decir que quedó actualizada hasta que la persona la instale: desde el chat no se puede reemplazar una skill instalada.
4. Si no se puede leer la URL, decirlo; no inventar cambios.

Cambios recientes:
- 2026-12-13.3: aclarado que cada lugar físico con plata es una cuenta (ej. Caja negocio, Caja casa); la categoría Casa / Negocio dice el uso, no dónde está la plata.
- 2026-12-13.2: la versión pasa a `metadata.version` (el empaquetado no admite `version` suelta); la actualización arma el `.skill` y lo entrega; nueva sección 9 de configuración inicial.
- 2026-12-13: `Deudas` reordenada (Categoría en C, Monto D, Vence E, Nota F, Pagado G, Saldo H, Estado I) con columna Clave (J); `Movimientos!E` usa la clave; el nombre ya no necesita ser único.
- 2026-12-12.2: `Deudas` tiene columna I (Categoría); Pago/Cobro copian la categoría a Movimientos H; sección "Casa vs Negocio" en Principal; colores por categoría.
- 2026-12-12: categorías separadas en Casa / Negocio (con pregunta si hay ambigüedad); Principal descrita por secciones; búsqueda de la planilla por nombre que empiece con "Gestion de Finanzas", incluyendo "Compartidos conmigo"; sección de actualización.

## 9. Configuración inicial (planilla nueva)

Cuándo: la persona pide configurar, empezar o armar su planilla, o `Config` todavía tiene las cuentas genéricas (Efectivo, Banco, Mercado Pago, Cuenta DNI) con saldo inicial 0 y `Movimientos` está vacía. Quien configura suele no ser técnica: hablar en simple, sin nombres de columnas ni de fórmulas.

Acá no rige la respuesta mínima de la sección 1: se conversa, con una pregunta por vez. Pedir la configuración es el pedido explícito que la sección 5 exige para modificar `Config`. Solo se tocan las columnas `A`, `B` y `D` de `Config`; nunca `F` ni `H`.

1. **Leer antes de tocar.** Leer `Config` y `Movimientos`. Si `Movimientos` ya tiene filas, no renombrar ni quitar cuentas o categorías que esas filas usen, porque quedarían huérfanas. Avisar y preguntar qué prefiere.
2. **Cuentas.** Preguntar qué cuentas usa (efectivo, bancos, billeteras virtuales) y cuánto hay hoy en cada una.
   - Escribir el nombre en `Config!A2:A11` y el saldo en `B` (número sin símbolos). Máximo 10 cuentas. Si necesita más, decir que quien armó la planilla tiene que ampliarla.
   - El saldo inicial es lo que hay hoy: los movimientos que se carguen después se suman o restan a ese número. Si `Movimientos` ya tiene filas, es el saldo anterior a la primera.
   - Los nombres no se repiten. Una cuenta es un lugar físico donde hay plata (la caja del local, la caja de la casa, una billetera, un banco), con un saldo real que tiene que coincidir. Si hay plata en lugares distintos, cada uno es una cuenta, aunque sea del negocio ("Caja negocio" y "Caja casa" son cuentas válidas). Si pide cuentas "Casa" y "Negocio" pero toda la plata está en el mismo lugar, explicar que eso se separa con las categorías Casa / Negocio, porque si no cada cobro se carga dos veces y el saldo deja de coincidir con la app. La cuenta dice dónde está la plata y la categoría dice para qué se usó (ej. pagar la luz de la casa con plata de la caja del negocio: cuenta `Caja negocio`, categoría `Luz - Casa`).
   - Las cuentas genéricas que no use se vacían (nombre y saldo), y las que quedan se compactan arriba, sin filas vacías en el medio.
3. **Categorías.** La plantilla ya trae categorías separadas en Casa y Negocio (`Luz - Casa`, `Luz - Negocio`, `Alquiler - Negocio`, `Internet - Casa`, etc.) más `Servicios prestados`, `Ventas`, `Insumos` y `Otros`.
   - Mostrar la lista y preguntar si le sirve así o si quiere agregar, quitar o renombrar.
   - Las nuevas llevan el sufijo ` - Casa` o ` - Negocio` (con espacios alrededor del guion y esas mayúsculas) si son de un solo ámbito, y ninguno si son generales. Mantener `Otros`.
   - Confirmar la lista final antes de escribir. Escribir en `Config!D2:D30` (hasta 29), sin huecos, y vaciar las que sobren.
4. **Verificar.** Releer `Config`. El total de cuentas en `Principal` debe ser la suma de los saldos iniciales. Al terminar, un resumen corto de las cuentas y categorías que quedaron, y avisar que ya puede cargar movimientos.