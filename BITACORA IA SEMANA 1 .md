# Bitácora de uso de IA — Proyecto Final Cálculo Diferencial

## Semana 1: La pregunta y los datos

| Qué le pedí | Qué me respondió | Cómo comprobé que era correcto |
| :--- | :--- | :--- |
| Cómo afinar nuestra pregunta inicial (*¿en qué fecha entre 2018 y 2025 el café alcanza su precio máximo?*) para que tuviera unidades y variables claras. | Que debía especificar que se trata del precio interno diario base en Colombia medido en `COP por carga de 125 kg` y definir la variable de tiempo `t_dias` desde `2018-01-01`. | Revisé la pestaña `1. Precio Interno Diario` del archivo original de la Federación Nacional de Cafeteros para confirmar las unidades exactas y el rango de fechas. |
| El código en Python con `pandas` para cargar `datos_congelados_2.csv` (separado por `;`), verificar que no hubiera nulos ni precios $\le 0$, y hallar el máximo observado. | Que usara `pd.read_csv(..., sep=";", encoding="utf-8-sig", parse_dates=["Fecha"])`, contara nulos con `.isna().sum()` y ubicara el pico con `.idxmax()`. | Ejecuté el código en Colab, verifiqué `0` nulos y contrasté manualmente tres registros (`t_dias = 0`, `2600` y `3259`) contra el Excel original descargado. |
| Cómo estructurar y generar automáticamente el archivo `datos/FUENTES.md` desde el cuaderno con la documentación de limpieza. | Que creara la carpeta con `os.makedirs("datos", exist_ok=True)` y escribiera el texto Markdown con `open("datos/FUENTES.md", "w", encoding="utf-8")`. | Abrí el archivo generado en el panel de archivos de Colab y comprobé que otra persona pudiera reproducir los 3,257 registros siguiendo las reglas escritas. |
