# proyecto_final_calculo
# Análisis del Precio Interno del Café en Colombia (2018–2026) mediante Cálculo Diferencial

Proyecto final del laboratorio computacional de Cálculo Diferencial (2026-II) — Universidad Nacional de Colombia, Sede Manizales[cite: 3].

## Integrantes
* [DIANA MARCELA OCAMPO]
* [SAMUEL TERAN]
* [IVAN CARLOSAMA]

## Pregunta del proyecto
¿En qué fecha (y a los cuántos días $t$ desde el 1 de enero de 2018) el precio interno diario base del café en Colombia (en COP por carga de 125 kg) alcanza su valor máximo entre 2018 y 2026?

## Resumen de resultados
A partir de los 3,257 registros oficiales de la Federación Nacional de Cafeteros (`datos_congelados_2.csv`), ajustamos un **polinomio de grado 3** $P(t) = a_3 t^3 + a_2 t^2 + a_1 t + a_0$ y lo comparamos contra una **campana gaussiana con base**[cite: 10, 11].

| Fuente / Modelo | $t_{\max}$ (días desde 2018-01-01) | Fecha estimada | Precio máximo [COP / carga 125 kg] |
| :--- | :---: | :---: | :---: |
| **Datos reales observados** | $2600.00$ | `2025-02-13` | $\$3{,}380{,}000.00$ |
| **Polinomio Grado 3 (Modelo elegido)** | $2968.45$ | `2026-02-16` | $\$2{,}393{,}222.00$ |
| **Campana Gaussiana (Descartada)** | $3088.68$ | `2026-06-17` | $\$2{,}403{,}442.97$ |

## Estructura del repositorio
* `datos/FUENTES.md`: Documentación de la fuente primaria, variables, unidades y reglas de limpieza[cite: 4].
* `datos_congelados_2.csv`: Dataset limpio y congelado utilizado por el cuaderno[cite: 4, 10].
* `predicciones/`: Bocetos realizados a mano en la Semana 1 antes de observar los datos[cite: 4].
* `Precio_del_Cafe.ipynb`: Cuaderno completo en Google Colab ejecutable de principio a fin (`Reiniciar y ejecutar todo`)[cite: 8, 10].
* `equipo/`: Bitácoras individuales de uso de IA[cite: 1, 4].
