# Curvas ROC y AUC

← [[Busqueda de Hiperparametros]] · Siguiente: [[Importancia de Variables]]

## ¿Por qué ROC?

Las métricas anteriores (accuracy, F1) dependen de un único umbral de decisión (0,5). La **curva ROC** muestra el desempeño del modelo en *todos* los umbrales posibles:

- **Eje X – FPR** (tasa de falsos positivos): sanos clasificados como enfermos.
- **Eje Y – TPR** (tasa de verdaderos positivos): enfermos detectados correctamente.

Una curva pegada a la esquina superior izquierda es un buen modelo. La diagonal punteada equivale a adivinar al azar.

El **AUC** (área bajo la curva) resume todo en un número: 0.5 = azar, 1.0 = perfecto.

## Cálculo

Se necesitan las **probabilidades** de la clase 1, no solo la etiqueta:

```python
yhat_roc_adabc = adabc_model.predict_proba(X_test)[:, 1]
yhat_roc_best  = best_model.predict_proba(X_test)[:, 1]   # Gradient Boosting con búsqueda
yhat_roc_xgb   = xgb_model.predict_proba(X_test)[:, 1]

fpr, tpr, thresholds = roc_curve(y_test, yhat_roc_xgb)
auc = roc_auc_score(y_test, yhat_roc_xgb)
```

## Resultado

![Curvas ROC](images/curvas-roc.png)

| Modelo | AUC |
|---|---|
| AdaBoost | 0.878 |
| XGBoost | 0.898 |
| **Gradient Boosting + búsqueda** | **0.912** |

## Interpretación

- **Gradient Boosting optimizado** tiene el AUC más alto y supera el 0.9, lo que indica un muy buen desempeño.
- **XGBoost** (0.898) y **AdaBoost** (0.878) también están cerca de 0.9, así que los tres modelos son buenos.
- Las diferencias son pequeñas: las curvas se cruzan en varias zonas.

## Recomendación

Aunque el Gradient Boosting con búsqueda tiene el mejor AUC, **no se distancia mucho de los demás**. Por facilidad de uso y menor costo computacional, una opción razonable es **XGBoost con parámetros por defecto**, que logra un AUC cercano a 0.9 y buenas métricas sin necesidad de una grilla costosa.

Si en cambio se prioriza el máximo desempeño, la elección es Gradient Boosting con la búsqueda de hiperparámetros.

Siguiente paso: entender qué variables usa el modelo → [[Importancia de Variables]].
