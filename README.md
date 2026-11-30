# ROGII - Wellbore Geology Prediction (Kaggle)

## Integrantes y cuentas de Kaggle
- **Pablo Andres Gonzalez Argüelles** — GitHub: `@PabloAnd100` — Kaggle: `pabloand02`

## Reglas de Kaggle y descarga de datos
Este proyecto respeta las reglas oficiales de la competencia ROGII: Wellbore Geology Prediction. Los archivos de datos no se redistribuyen en este repositorio; para descargarlos localmente mediante la API oficial de Kaggle:

python datos/descargar.py

## Estructura del repositorio
- `datos/descargar.py`: descarga y descomprime los datos de la competencia usando la API de Kaggle.
- `libretas/`: flujo de trabajo del proyecto (`01-exploracion.ipynb`, `02-validacion-y-linea-base.ipynb`, `03-modelos.ipynb`, `04-envio-final.ipynb`).
- `src/`: funciones reutilizables de ingeniería de atributos, validación y modelos.
- `experimentos.csv`: bitácora con un renglón por experimento y su métrica local/pública.
- `leaderboard/`: capturas de pantalla de los envíos y de la tabla de posiciones.

## Citas y referencias externas
- *(Agregar enlaces a libretas públicas, discusiones o artículos consultados y describir qué idea o fragmento se adaptó).*

## Declaración de uso de IA
- **Herramientas utilizadas:** Gemini.
- **En qué partes se usó:** generación de la estructura base del repositorio, configuración de `.gitignore` y plantillas iniciales de documentación/scripts.
- **Validación:** todo el código, los experimentos de modelado y los envíos fueron revisados, ejecutados y validados por el autor.

## Licencia
Este proyecto se distribuye bajo licencia MIT. Consulta el archivo `LICENSE`.


## Datos y hallazgos iniciales (`01-exploracion.ipynb`)
- **Volumen total:** 1,553 archivos CSV (`sample_submission.csv` más 776 pares de `__horizontal_well.csv` y `__typewell.csv`).
- **Entrenamiento (`train/`):** 773 pozos con 5,092,255 filas y 13 columnas (`TVT` objetivo sin valores nulos), abarcando tramos antes y después del punto **PS** (*Prediction Start*, donde `TVT_input` pasa a `NaN`).
- **Prueba (`test/`):** 3 pozos (`000d7d20`, `00bbac68`, `00e12e8b`) con 6 columnas de entrada (`MD`, `X`, `Y`, `Z`, `GR`, `TVT_input`). `sample_submission.csv` evalúa **14,151 filas** (`3,836 + 6,014 + 4,301`), correspondientes al tramo posterior al punto **PS**.
- **Prevención de fuga de datos:** Se excluyen de todas las etapas las 6 columnas exclusivas de `train/` (`ANCC`, `ASTNU`, `ASTNL`, `EGFDU`, `EGFDL`, `BUDA`).

## Validación y línea base (`02-validacion-y-linea-base.ipynb`)
- **Esquema de validación:** `GroupKFold(n_splits=5)` agrupado por identificador de pozo (`well_id`), garantizando cero solapamiento de pozos entre entrenamiento y validación.
- **Alcance de evaluación:** Métricas `RMSE` y `MAE` calculadas sobre las filas posteriores al punto **PS** (`is_post_ps == True`, 3,783,989 filas totales en entrenamiento), replicando el régimen de `sample_submission.csv`.
- **Modelo base (*baseline*):** `SimpleImputer(median) + StandardScaler + Ridge(alpha=1.0)` utilizando las variables de entrada seguras (`MD`, `X`, `Y`, `Z`, `GR`) junto con el último `TVT_input` conocido por pozo (`tvt_last_known`) y el desplazamiento vertical acumulado (`dz_from_last_known`).
- **Resultados fuera de muestra:** `OOF RMSE = 15.7069` | `OOF MAE = 11.2433` (promedio por *fold*: `RMSE = 15.6636 ± 1.2851`, `MAE = 11.2427 ± 0.6802`), registrados en `experimentos.csv` bajo `02_baseline_ridge_gkf5`.
