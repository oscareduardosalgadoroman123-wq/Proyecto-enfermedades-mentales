## Investigación del modelo y sus resultados

# Introducción

Este proyecto nace de la curiosidad por explorar, de forma descriptiva y a nivel país, posibles asociaciones entre los indicadores de salud mental en población adulta (ansiedad y depresión), la disponibilidad alimentaria y la temperatura media anual. Diversas investigaciones sugieren que un mayor consumo de azúcares y alimentos ultraprocesados se asocia con alteraciones en dinámicas neuroquímicas y hormonales vinculadas con el estado de ánimo (véase artículo de NIH/T&F), mientras que el clima aporta un contexto comparado adicional.

## 1. Planteamiento y adquisición de datos

El marco temporal corresponde al periodo **2010–2023** y se acota a un análisis observacional y descriptivo: los agregados nacionales no establecen causalidad ni permiten inferir relaciones a nivel individual.

Para la adquisición se integraron tres fuentes internacionales sobre una clave común de país (`ISO-3`) y año:
- **IHME GBD:** estimaciones modeladas de trastornos de salud mental.
- **FAOSTAT:** disponibilidad alimentaria por producto o grupo (incluyendo azúcares/edulcorantes, frutas, verduras, animales acuáticos y aceites; no equivale a consumo real ni a clasificación NOVA).
- **WB CCKP:** temperatura media anual (`tas`).

**Enfoque que se dará a los datos crudos y su mejor tratamiento:** en el código del proyecto se centraliza la lectura de las fuentes crudas y se homologan identificadores territoriales y temporales antes del cruce. Así se evitan uniones ambiguas por nombres de países y queda separada la ingesta de la limpieza posterior.

## 2. Manipulación y limpieza

El panel maestro consolidado (`df_maestro.parquet`) reúne **2,422 registros limpios** para **179 países** (código `ISO-3`) en el periodo 2010–2023, frente a las 2,506 combinaciones teóricas (`179 × 14`); la diferencia de 84 registros responde a la intersección efectiva de cobertura y depuración entre IHME GBD, FAOSTAT y WB CCKP.

Se aplicaron criterios conservadores para no introducir sesgos artificiales:
- **Bebidas alcohólicas:** se conservaron los **16 registros nulos** (por ejemplo, en `SAU` y `ARE`) sin imputar, por coherencia normativa y cultural.
- **Nuevos huecos en categorías alimentarias:** los casos puntuales detectados al ampliar el análisis (como nueces en Haití o filas nulas en aceites) se mantienen trazables sin rellenos arbitrarios.

**Qué hace el código y por qué:** en `proyecto.ipynb` se homologan las llaves (`ISO-3` y año) para cruzar todos los registros sin ambigüedad, se eliminan duplicados y se evitan imputaciones automáticas (ceros o medias) sobre ausencias estructurales. Los subpaneles (`df_maestro.parquet`, `df_maestro_gbd_fao.parquet` y `faostat_diet_panel.parquet`) se guardan en formato `parquet` para conservar tipos de datos (numéricos, categorías y fechas) y acelerar lecturas/escrituras frente a CSV en iteraciones repetidas de limpieza, PCA y tablero.

## 3. Exploración y análisis

Se calculan los rankings de mayor y menor valor/conteo por enfermedad, frutas, verduras y animales acuáticos para aterrizar el panel de 179 países a casos concretos antes de interpretar patrones, detectando extremos y comprobando si los contrastes tienen sentido en el dominio; las exclusiones de `NaN` ocurren en la agregación puntual sin alterar el archivo base.

En paralelo, se estandariza y aplica **PCA** para poner las variables en la misma escala (evitando que unidades distintas dominen por magnitud) y resumir la colinealidad del panel en ejes interpretables (**PC1–PC5** y **10 componentes** que acumulan el **91.91 %** de la varianza).

## 4. Visualización y normalización de metadatos

En **Bokeh**, se centraliza el selector de país (`sel_iso_global`) mediante `CustomJS` para evitar controles duplicados o desincronizados y permitir explorar trayectorias país-año frente al promedio general (`ALL`) sin depender de un servidor activo.

Por último, se normalizan los metadatos con **NLP** protegiendo tokens técnicos (`tas`, `kcal`, `iso3`, `gbd`, `faostat`, `wb`, `cckp`) para unificar etiquetas bilingües sin destruir siglas ni códigos que identifican cada métrica.

## 5. Exploración, análisis y cierre

El flujo analítico combina tres frentes para examinar el panel sin repetir decisiones ya asentadas en la limpieza:
- **Rankings de extremos:** Cálculo de valores/conteos máximos y mínimos por país (`ISO-3`) para trastornos de salud mental, frutas, verduras y animales acuáticos, con exclusión puntual de `NaN` sin alterar el archivo base.
- **Reducción de dimensionalidad (PCA):** Estandarización previa de variables numéricas y extracción de **10 componentes** (**91.91 %** de varianza acumulada). En las cargas y lecturas agrupadas (**PC1–PC5**), **PC1 (33.29 %)** concentra el eje de grasas, proteínas y cárnicos, mientras que **PC2 (13.76 %)** refleja el contraste entre productos de origen acuático/marino y cereales o lácteos.
- **Lectura en heatmaps, boxplots y gráficas:**
  - *Heatmaps* de proporciones equilibradas (PC1–PC5): permiten ubicar de un vistazo qué bloques alimentarios o climáticos dominan cada eje sin saturar la lectura con cargas aisladas. 

  Disponibilidad alimentaria: grand_total (~2,900 kcal) y cereals_excluding_beer (~1,080 kcal) dominan la escala, mientras que los demás grupos tienen medianas bajas y colas derechas con outliers —esto exige estandarizar antes del PCA.

    Salud mental (2010–2023): anxiety_disorders y depressive_disorders se mantienen estables hasta 2019 y dan un salto estructural en 2020–2023 (en ansiedad también crece la dispersión entre países).

    Azúcares vs. salud mental: sugar_sweeteners_food_supply_kcal_capita_day permanece constante (~290–310 kcal, sin outliers extremos), por lo que no hay una tendencia temporal compartida simple que justifique asumir causalidad.

  - *Boxplots* categóricos estandarizados: Boxplots:

    Disponibilidad alimentaria: grand_total (~2,900 kcal) y cereals_excluding_beer (~1,080 kcal) dominan la escala; los demás grupos tienen medianas bajas y colas derechas con outliers, lo que exige estandarizar antes del PCA. 
    Series anuales (2010–2023): anxiety_disorders y depressive_disorders permanecen estables hasta 2019 y dan un salto estructural en 2020–2023 (con mayor dispersión en ansiedad). En contraste, sugar_sweeteners_food_supply_kcal_capita_day se mantiene constante (~290–310 kcal, sin outliers marcados), sin mostrar una tendencia temporal compartida simple.   

  - Gráficas bivariadas y trayectorias en **Bokeh**: al contrastar salud mental (ansiedad/depresión) frente a disponibilidad alimentaria y temperatura (`tas`) —y al comparar un país (`sel_iso_global` vía `CustomJS`) contra el promedio general (`ALL`)—, no se aprecian tendencias lineales ni agrupamientos contundentes.
   Al contrastar salud mental frente a disponibilidad alimentaria y temperatura (tas) —y al comparar un país (sel_iso_global vía CustomJS) contra el promedio general (ALL)— no se observan tendencias lineales ni agrupamientos contundentes.
   Sin embargo se observaron asociaciones descriptivas preliminares —no causales— entre la composición de la dieta y los niveles por país: mayor disponibilidad de productos de origen animal/carnes rojas coincidió con registros más altos, frente a valores más bajos en países con mayor peso de carnes blancas, frutas y verduras. De forma paralela, en los contextos más cálidos sobresalieron ansiedad, esquizofrenia y trastornos bipolares, mientras que en climas más fríos se observaron mayores niveles de depresión.
    - **Metadatos con NLP:** Normalización con protección de tokens técnicos (`tas`, `kcal`, `iso3`, `gbd`, `faostat`, `wb`, `cckp`) para unificar etiquetas bilingües sin destruir siglas que identifican cada métrica.


### 6 Limitaciones y alcance

Este trabajo es observacional, descriptivo y exploratorio, por lo que no incorpora controles socioeconómicos, demográficos ni de acceso a servicios de salud, y las cifras de IHME GBD corresponden a estimaciones modeladas. La ausencia de asociaciones evidentes en las gráficas bivariadas, *boxplots* y componentes principales no permite afirmar ni descartar vínculos; se requieren análisis estadísticos adicionales.

### 7 Conclusiones y trabajo futuro

La trazabilidad del panel y su lectura multidimensional sientan una base reproducible para futuros contrastes. Como siguientes pasos, conviene profundizar en azúcares y alcohol, evaluar perfiles regionales o subperiodos, añadir un selector único de categoría alimenticia en Bokeh y refinar el NLP si se incorpora un corpus textual extensivo.

#Referencias


https://www.healthdata.org/news-events/insights-blog/acting-data/top-mental-health-issues-watch-according-ihme-experts
https://ghdx.healthdata.org/record/ihme-data/gbd-2023-ckd-1990-2023
https://data360.worldbank.org/en/indicator/WB_CCKP_TAS?view=map&recentYear=false
https://www.fao.org/faostat/en/#data/FBS

#Estudios clínicos


NIH: https://pmc.ncbi.nlm.nih.gov/articles/PMC9268228/

Taylor & Francis: https://www.tandfonline.com/doi/abs/10.1080/1028415X.2022.2110188
https://spiral.imperial.ac.uk/entities/publication/634ec71c-d8fe-4739-ba9f-fd561be96bd3
https://pubmed.ncbi.nlm.nih.gov/37257626/
