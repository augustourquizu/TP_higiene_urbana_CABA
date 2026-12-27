# Higiene urbana en CABA

Análisis del Índice de Calidad de Limpieza (ICL) de la Ciudad de Buenos Aires con Python y scikit-learn.

## Preguntas
1. ¿Qué niveles de cumplimiento se observan en cada criterio de limpieza?
2. ¿El índice de limpieza tiene una tendencia en el tiempo?
3. ¿Se puede predecir el criterio a partir del porcentaje de cumplimiento y la zona?

## Datos
Portal de datos abiertos del GCBA, Observatorio de Higiene Urbana:
- [Cumplimiento por medición y nivel](https://cdn.buenosaires.gob.ar/datosabiertos/datasets/observatorio-higiene-urbana-caba/indice-calidad-limpieza-icl/cumplimiento-por-medicion-y-nivel.xlsx)
- [Medición ICL por nivel](https://cdn.buenosaires.gob.ar/datosabiertos/datasets/observatorio-higiene-urbana-caba/indice-calidad-limpieza-icl/medicion-icl-por-nivel.xlsx)

El notebook los descarga automáticamente.

Los resultados corresponden a 17 períodos (febrero-marzo 2018 a febrero-marzo 2026) y 4 criterios: disposición de residuos, limpieza de veredas y calles, mobiliario de higiene urbana y otros.

## Métodos
- K-means, con selección de k por método del codo y silueta.
- Regresión lineal y polinomial, evaluadas con leave-one-out contra un baseline.
- Regresión logística con búsqueda de hiperparámetros y validación cruzada.
- Random Forest con permutation importance.

## Resultados
- **Niveles de cumplimiento:** la mayor silueta (0,64) se obtiene con 2 grupos.
- **Tendencia temporal** (17 períodos, leave-one-out): el MAE fue 4,55 con el baseline, 4,56 con el modelo lineal y 4,41 con el polinomio de grado 2. La mejora es mínima, por lo que no se detecta una tendencia útil para predecir.
- **Clasificación del criterio** (4 clases): regresión logística con 59% de accuracy en test y 63% en validación cruzada, frente a un baseline de 25%.
- **Variable más importante:** porcentaje de cumplimiento.

## Cómo ejecutarlo
En Google Colab: abrir `TP_higiene_urbana_CABA.ipynb` y elegir "Ejecutar todas".

En forma local:

    pip install pandas numpy matplotlib seaborn scikit-learn openpyxl requests notebook
    jupyter notebook TP_higiene_urbana_CABA.ipynb

## Limitaciones
- Hay pocos períodos medidos, insuficientes para afirmar o descartar una tendencia temporal.
- El agrupamiento usa una sola variable, por lo que equivale a definir rangos de cumplimiento.
- La clasificación usa solo dos variables.
- Las filas de "Ciudad" agregan información de las zonas, por lo que las observaciones no son del todo independientes.
