# Fuentes de datos — Precio interno diario del café en Colombia

- **Archivo original (sin modificar):** Precios-area-y-produccion-de-cafe-Diciembre-2026

- **Fuente primaria:** https://federaciondecafeteros.org/
- **Fecha de descarga / consulta:** Viernes 20 de noviembre de 2026
- **Pestaña utilizada:** `1. Precio Interno Diario`
- **Total de registros congelados:** 3,257 filas

## Variables y unidades
- `Fecha`: fecha del registro diario (`AAAA-MM-DD`), desde `2018-01-01` hasta `2026-12-04`.
- `Precio_COP`: precio interno diario base del café en pesos colombianos (COP) por carga de 125 kg (rango en el conjunto congelado: $653,000 a $3,380,000 COP).
- `t_dias`: días transcurridos desde la fecha inicial (`2018-01-01`, donde `t_dias = 0` hasta `t_dias = 3259`).

## Regla de limpieza y reproducción
1. Leer el archivo original sin modificar y tomar la pestaña `1. Precio Interno Diario` desde la fila de inicio de datos, extrayendo las columnas de fecha y precio interno por carga de 125 kg.
2. Convertir `Fecha` a tipo fecha y `Precio_COP` a numérico, filtrando registros con `Fecha >= 2018-01-01`.
3. Eliminar filas con valores nulos en `Fecha` o `Precio_COP`, descartar valores `Precio_COP <= 0`, eliminar fechas duplicadas conservando la primera aparición, ordenar cronológicamente por `Fecha` y reiniciar el índice.
4. Calcular `t_dias = (Fecha - Fecha_min).dt.days` (con `2018-01-01` como `0`).
5. Exportar el resultado limpio a `datos_congelados.csv`.

## Verificación cruzada
- **Verificado por:** Iván Fernando Carlosama
- **Cifras contrastadas con el archivo original:**
  - `2018-01-01` (`t_dias = 0`): `$776,000` COP
  - `2025-02-13` (`t_dias = 2600`): `$3,380,000` COP
  - `2026-12-04` (`t_dias = 3259`): `$2,130,000` COP
