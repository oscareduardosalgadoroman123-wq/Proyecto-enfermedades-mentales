##Investigación del modelo y sus resultados

#Introducción

Este proyecto nace de la curiosidad por explorar cómo se relacionan los indicadores de salud mental en la población adulta, en particular los de ansiedad y depresión, con factores dietéticos y climáticos a nivel internacional. Diversas investigaciones sugieren que un mayor consumo de azúcares y alimentos ultraprocesados se asocia con alteraciones en dinámicas neuroquímicas y hormonales vinculadas con el estado de ánimo(vease articulo de NIH/T&F). El entorno climático, por su parte, aporta un contexto adicional que vale la pena observar en perspectiva comparada.

El objetivo es explorar, de forma descriptiva, posibles asociaciones entre la ansiedad y la depresión, la disponibilidad de alimentos y la temperatura media anual a nivel país.

#Metodología y resultados

El proyecto reúne y limpia un panel de datos país-año para el periodo 2010–2023, construido con fuentes internacionales (IHME GBD, FAOSTAT y WB CCKP). Además, combina el análisis de componentes principales (PCA) con la visualización interactiva (Bokeh) para examinar patrones generales y trayectorias nacionales.

Se obtuvo un archivo maestro con 2422 registros limpios y estandarizados de 179 países.  Un panel balanceado completo de 179 países durante 14 años (2010–2023) contendría 2,506 combinaciones país-año (179x14 = 2,506); la diferencia de 84 registros obedece a la intersección efectiva de países y años disponibles tras homologar entidades territoriales y depurar observaciones incompletas o fuera de cobertura común entre las tres fuentes. En cuanto a los factores dietéticos mencionados en la motivación, el panel incorpora variables de disponibilidad alimentaria de FAOSTAT —incluyendo la correspondiente a azúcares/edulcorantes [sugar_sweeteners food/fat/protein], mientras que ninguna variable mide directamente el grado de procesamiento industrial o alimentos ultraprocesados (dado que FAOSTAT Food Balance Sheets reporta disponibilidad por grupo o producto alimentario, no clasificación NOVA).

En la exploración inicial se observaron datos faltantes únicamente en las variables de bebidas alcohólicas, en países como Arabia Saudita (SAU) y Emiratos Árabes Unidos (ARE), con un total de 16 registros nulos. Dado que esta ausencia resulta coherente con las restricciones normativas y culturales de esos contextos, se decidió no imputar los valores.

Tras estandarizar las 27 variables numéricas sin nulos, se realizó un PCA para sintetizar la variabilidad conjunta del panel. El primer componente (PC1), dominado por la disponibilidad de grasas, proteínas y productos cárnicos, explica el 33.29 % de la varianza. El segundo (PC2), que contrasta los productos de origen marino con los cereales y lácteos, explica el 13.76 %, para un acumulado de 47.05 %. Se requieren 10 componentes para acumular el 91.91 %, lo que refleja una estructura multifactorial.

Las visualizaciones interactivas con códigos ISO-3 permiten contrastar los promedios generales con las trayectorias de cada país en trastornos mentales, variables nutrimentales y temperatura. También se agregaron gráficas que relacionan la temperatura y las variables nutrimentales con los trastornos mentales, como primera aproximación. Hasta ahora no se aprecia una relación visible.

#Limitaciones y alcance

Este trabajo es observacional, descriptivo y exploratorio, por lo que no establece relaciones causales ni incorpora controles socioeconómicos, demográficos o de acceso a servicios de salud. Los datos por país no permiten inferir relaciones a nivel individual. Además, FAOSTAT reporta disponibilidad de alimentos y no consumo real, y las cifras de IHME GBD son estimaciones modeladas. No se observaron asociaciones evidentes en las gráficas bivariadas ni en los componentes principales; esto no permite afirmar ni descartar una relación, por lo que se requieren análisis estadísticos adicionales.

#Conclusiones y trabajo futuro

La integración y auditoría del panel df_maestro.parquet, junto con el PCA y las visualizaciones en Bokeh, ofrece un marco reproducible para examinar la salud mental, los patrones dietéticos y la temperatura a escala internacional. Como trabajo futuro, se plantea profundizar en variables como azúcares y bebidas alcohólicas, explorar perfiles regionales a partir de los componentes principales, evaluar periodos concretos y ampliar la interactividad de los tableros, por ejemplo, con un selector único de categoría alimenticia.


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
