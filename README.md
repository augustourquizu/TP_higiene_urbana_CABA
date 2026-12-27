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

## Métodos
- K-means, con selección de k por método del codo y silueta.
- Regresión lineal y polinomial, evaluadas con leave-one-out contra un baseline.
- Regresión logística con búsqueda de hiperparámetros y validación cruzada.
- Random Forest con permutation importance.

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
