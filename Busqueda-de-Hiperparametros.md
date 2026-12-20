# Búsqueda de Hiperparámetros

← [[Modelos de Boosting]] · Siguiente: [[Curvas ROC y AUC]]

Se optimiza el mejor modelo del paso anterior, **Gradient Boosting**, usando **F1** como métrica de selección.

## Grilla de búsqueda

| Hiperparámetro | Rango | Valores |
|---|---|---|
| `n_estimators` | 20 a 200 | 15 |
| `learning_rate` | 0.004 a 1.0 | 40 |
| `subsample` | 0.1 a 1.0 | 18 |

```python
param_grid = {
    'n_estimators': np.linspace(20, 200, 15, dtype=int),
    'learning_rate': np.linspace(0.004, 1.0, 40),
    'subsample': np.linspace(0.1, 1.0, 18)
}

grid_search = GridSearchCV(estimator=GradientBoostingClassifier(random_state=42),
                           param_grid=param_grid, cv=5, scoring='f1', n_jobs=-1, verbose=1)
grid_search.fit(X_train, y_train)
```

- **15 × 40 × 18 = 10 800 combinaciones**, cada una evaluada con validación cruzada de **5 pliegues** → 54 000 entrenamientos.
- `n_jobs=-1` usa todos los núcleos del procesador.
- La búsqueda se hace **solo con el conjunto de entrenamiento**; el test queda intacto para la evaluación final.

## Qué controla cada hiperparámetro

- **`n_estimators`**: cantidad de árboles. Más árboles = más capacidad, pero más riesgo de sobreajuste.
- **`learning_rate`**: cuánto aporta cada árbol. Valores bajos aprenden lento y exigen más árboles.
- **`subsample`**: fracción de datos usada por cada árbol. Menos de 1.0 añade aleatoriedad y reduce el sobreajuste.

## Mejores valores encontrados

```
{'learning_rate': 0.0806, 'n_estimators': 122, 'subsample': 0.947}
```

## Resultados en test

Accuracy **0.8361** · F1 **0.8340**

| | Pred. 0 | Pred. 1 |
|---|---|---|
| **Real 0** | 101 | 21 |
| **Real 1** | 18 | 98 |

## ¿Valió la pena?

| | Accuracy | F1 |
|---|---|---|
| Gradient Boosting por defecto | 0.8319 | 0.8305 |
| Gradient Boosting con búsqueda | 0.8361 | 0.8340 |
| **Mejora** | +0.0042 | +0.0035 |

La mejora es **mínima**: en la matriz de confusión solo cambia 1 paciente (un falso positivo menos). Para este problema, el costo computacional de la grilla (54 000 entrenamientos) no se justifica por un avance tan pequeño; el modelo por defecto ya era muy competitivo.

Aun así, el modelo optimizado se usa en las siguientes etapas: → [[Curvas ROC y AUC]].
