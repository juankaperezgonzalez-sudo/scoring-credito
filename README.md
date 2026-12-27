**[Probar la demo](https://juankaperezgonzalez-sudo.github.io/scoring-credito/)**

# Scoring de crédito: del modelo a la scorecard

Proyecto en Python que estima el riesgo de impago de un préstamo y lo convierte en una tabla de puntos fácil de explicar.

**Pregunta:** ¿compensa usar un modelo complejo, o basta con una scorecard que se pueda explicar al cliente?

## Resultados

| Modelo | AUC en validación cruzada | AUC en test |
|---|---|---|
| Regresión logística | 0,767 | 0,801 |
| Random Forest | **0,786** | 0,784 |
| Gradient Boosting | 0,768 | 0,774 |
| **Scorecard (10 variables)** | 0,771 | 0,787 |

El AUC mide si el modelo ordena bien a los clientes por riesgo: 0,5 es azar y 1 es perfecto.

La scorecard separa con claridad a los 250 clientes del test:

| Grupo según puntuación | Impago |
|---|---|
| 1 (peor) | 63,5 % |
| 2 | 32,3 % |
| 3 | 17,7 % |
| 4 (mejor) | 6,3 % |

## Conclusión

Elegiría la scorecard. Random Forest obtiene un AUC algo mayor en validación cruzada, pero la diferencia es pequeña y no compensa perder claridad: con la tabla de puntos se puede explicar cada decisión.

## Notebooks

1. [`scoring_credito_01.ipynb`](scoring_credito_01.ipynb): exploración de los datos, regresión logística, métricas (AUC, Gini, KS) y elección del punto de corte según costes.
2. [`scoring_credito_02.ipynb`](scoring_credito_02.ipynb): comparación con árboles, WoE e IV, y construcción de la scorecard.

## Cómo ejecutarlo

Abre los notebooks en Google Colab y ejecuta todas las celdas. En tu ordenador:

```bash
pip install pandas scikit-learn matplotlib jupyter
jupyter notebook
```

Los datos se descargan solos, así que hace falta conexión a internet.

## Datos

[German Credit](https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data), un conjunto público con 1.000 préstamos. Se lee desde [esta copia en CSV](https://github.com/selva86/datasets/blob/master/GermanCredit.csv).

## Limitaciones

- Los datos son antiguos y su tasa de impago, del 30 %, es artificialmente alta.
- Algunas etiquetas parecen erróneas, sobre todo las del historial de crédito.
- Solo incluye préstamos concedidos, por lo que no se sabe qué habría ocurrido con los rechazados.
- Se excluyeron sexo, edad y condición de trabajador extranjero. Otras variables podrían reflejarlas de forma indirecta, y eso no se ha analizado.

Es un proyecto de aprendizaje. No debe usarse para decidir créditos reales.
