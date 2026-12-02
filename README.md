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
- **En qué partes se usó:** generación de la estructura base del repositorio, configuración de `.gitignore`, plantillas iniciales de documentación/scripts e instrucciones para cumplir los pasos solicitados en las libretas.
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

## Modelado e ingeniería de atributos (`03-modelos.ipynb`)
- **Ingeniería de atributos sin fuga:** Se construyeron 15 atributos por pozo respetando el orden secuencial y la información disponible en inferencia (`MD`, `X`, `Y`, `Z`, `GR`, `tvt_last_known`, `dz_from_last_known`, `dx_from_last_known`, `dy_from_last_known`, `dr_xy_from_last_known`, `dmd_from_ps`, `tvt_slope_pre_ps`, `gr_roll_mean_25`, `gr_roll_std_25` y `gr_diff_prev`).
- **Comparativa de modelos (`GroupKFold(n_splits=5)` en `is_post_ps`):**
  - `03_ridge_fe15_gkf5` (`Ridge(alpha=1.0)` con 15 atributos): `OOF RMSE = 14.9081` | `OOF MAE = 10.5779` (promedio por *fold*: `RMSE = 14.8491 ± 1.4613`, `MAE = 10.5773 ± 0.7268`).
  - `03_hgb_fe15_gkf5` (`HistGradientBoostingRegressor` directo sobre `TVT`): `OOF RMSE = 25.5090` | `OOF MAE = 14.1588` (promedio por *fold*: `RMSE = 24.7372 ± 6.9702`, `MAE = 14.1593 ± 1.5167`), evidenciando la limitación de los árboles para extrapolar niveles absolutos en pozos no vistos.
  - `03_ridge100_fe15_gkf5` (`Ridge(alpha=100.0)` con 15 atributos): `OOF RMSE = 14.8878` | `OOF MAE = 10.5834` (promedio por *fold*: `RMSE = 14.8317 ± 1.4256`, `MAE = 10.5828 ± 0.7196`).
- **Mejor modelo (`03_ridge100_hgb_res_gkf5`):** Enfoque híbrido donde `Ridge(alpha=100.0)` estima la tendencia global y un `HistGradientBoostingRegressor` (`max_depth=4`, `l2_regularization=10.0`) corrige los residuos no lineales, alcanzando `OOF RMSE = 14.5747` | `OOF MAE = 10.3207` (promedio por *fold*: `RMSE = 14.5358 ± 1.1758`, `MAE = 10.3204 ± 0.5878`).
- **Bitácora y entrega:** Todos los experimentos quedaron registrados en `experimentos.csv` y se generó la predicción validada en `submission_03_ridge100_hgb_res.csv` (14,151 filas alineadas por `id` en columnas `id,tvt` sin valores nulos ni infinitos).

## Pipeline y envío final (`04-envio-final.ipynb`)
- **Reproducibilidad y flujo limpio:** Ejecución de extremo a extremo con `SEED = 42`, carga segura de datos sin columnas prohibidas (`ANCC`, `ASTNU`, `ASTNL`, `EGFDU`, `EGFDL`, `BUDA`) y cálculo de los 15 atributos sin fuga de información.
- **Modelo final validado:** Arquitectura híbrida `Ridge(alpha=100.0)` (tendencia global) + `HistGradientBoostingRegressor` sobre residuos (`max_depth=4`, `learning_rate=0.03`, `min_samples_leaf=200`, `l2_regularization=10.0`) bajo `GroupKFold(n_splits=5)` por `well_id` evaluado en `is_post_ps`.
- **Resultados fuera de muestra:** `OOF RMSE = 14.5750` | `OOF MAE = 10.3050` (promedio por *fold*: `RMSE = 14.5350 ± 1.1933`, `MAE = 10.3047 ± 0.6115`).
- **Archivo de envío (`submission.csv`):** Generado promediando los 5 *folds* en la zona post-PS de prueba y alineado por clave `id` (`<well_id>_<row_idx>`) con `sample_submission.csv` (14,151 filas, columnas `id,tvt`, sin valores nulos ni infinitos).
