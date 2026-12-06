# Martín Klimbovsky · Prácticas de análisis de datos

Trabajos de la **Tecnicatura Superior en Ciencia de Datos e Inteligencia Artificial** (IFTS N.° 11, Buenos Aires).

## Contenido

| Proyecto | Qué muestra | Herramientas |
|---|---|---|
| [Titanic: ejercicios 7 a 17](titanic_ejercicios_7_17.ipynb) | Filtros, valores faltantes, outliers, agrupamientos, funciones, NumPy, gráficos y una clase en Python | pandas, NumPy, matplotlib |

El notebook se puede leer directo en GitHub, con los resultados y los gráficos. El documento original de la entrega está en [`ejercicios_titanic_7_17.docx`](ejercicios_titanic_7_17.docx).

## Algunos hallazgos del Titanic

- Sobrevivió el **38 %** de los pasajeros: **63 %** en primera clase y **24 %** en tercera.
- La tarifa media (32,20) casi duplica a la mediana (14,45) por unas pocas tarifas muy altas.
- La edad falta en 177 pasajeros (20 %) y la cubierta en el 77 %: hay que tratarlas antes de analizar.

## Cómo correrlo

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook titanic_ejercicios_7_17.ipynb
```

El dataset se descarga solo desde el repositorio público de Seaborn.
