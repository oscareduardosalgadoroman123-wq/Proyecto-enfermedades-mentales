
# Panel Internacional: Salud Mental, Nutrición y Clima (2010–2023)

Análisis exploratorio y visualización interactiva de un panel internacional (**2010–2023**) que integra datos de salud mental (**IHME GBD**), nutrición y dietas (**FAOSTAT**) y temperatura media anual (**WB CCKP**), mediante limpieza, validación de llaves, **PCA** y tableros interactivos en **Bokeh**.

## Dataset y estructura
* **Fuentes:** IHME GBD (salud mental), FAOSTAT (nutrición y dietas) y WB CCKP (temperatura media anual).
* **Panel consolidado (`df_maestro.parquet`):** 2,422 registros, 32 columnas y 179 países/territorios estandarizados con códigos **ISO-3** y catálogo alfabético en español, con llave primaria `['iso3', 'year']` sin duplicados.
* **Valores faltantes:** 16 registros nulos concentrados en variables de bebidas alcohólicas (como en `SAU` y `ARE`), conservados sin imputar por coherencia contextual.

## Metodología y hallazgos
* **PCA:** Estandarización con `StandardScaler` sobre 27 variables numéricas sin nulos, evidenciando una estructura multifactorial (`PC1`: 33.29%, `PC2`: 13.76%, acumulando 47.05% y llegando a 91.91% hasta `PC10`).
* **Visualización interactiva (Bokeh):** Gráficas temporales (`2010–2023`) y diagramas de dispersión bivariados con selectores `"ISO: País"` (incluyendo `"ALL: Todos los países (promedio)"`) y actualización dinámica mediante `CustomJS`.

## Alcance y trabajo futuro
* Estudio descriptivo y observacional a nivel agregado anual (sin inferencia causal ni controles socioeconómicos o de cobertura sanitaria).
* Líneas futuras: profundizar en variables anuales como azúcares y bebidas alcohólicas, analizar agrupamientos o perfiles de PCA por regiones y evaluar periodos específicos.
